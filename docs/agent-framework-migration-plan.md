# Migration Plan: OpenAI SDK → Microsoft Agent Framework

## Overview

This document describes a plan to migrate all LLM interactions in this application from the `openai` Python library (v2.6.1) to the **Microsoft Agent Framework (MAF)** (`agent-framework-openai` package, v1.6.0+).

**Repository**: https://github.com/microsoft/agent-framework

## Motivation

The Microsoft Agent Framework provides:
- A higher-level, provider-agnostic abstraction over LLM APIs
- Built-in support for Azure OpenAI, OpenAI, Microsoft Foundry, and other providers
- Simplified authentication via `credential=` parameter (no manual token provider setup)
- Built-in telemetry middleware (`ChatTelemetryLayer`)
- Automatic tool-call loop handling (optional)
- Structured output support via Pydantic models
- Consistent streaming API across providers

## Current State

The app currently uses `openai==2.6.1` with `AsyncOpenAI` exclusively (async throughout). It uses the **Responses API** (`client.responses.create`) for chat and the standard embeddings API (`client.embeddings.create`).

| Component | Current Usage |
|-----------|--------------|
| `app/backend/approaches/approach.py` | `AsyncOpenAI.responses.create()` for chat + `embeddings.create()` |
| `app/backend/approaches/chatreadretrieveread.py` | Streaming/non-streaming chat via inherited `create_response()` |
| `app/backend/approaches/promptmanager.py` | Uses `EasyInputMessageParam`, `FunctionToolParam` types |
| `app/backend/prepdocslib/embeddings.py` | `AsyncOpenAI.embeddings.create()` for document ingestion |
| `app/backend/prepdocslib/mediadescriber.py` | `AsyncOpenAI.responses.create()` for image descriptions |
| `app/backend/prepdocslib/servicesetup.py` | Factory creating `AsyncOpenAI` clients |
| `app/backend/app.py` | Wires up OpenAI client + OpenTelemetry instrumentation |
| `app/backend/error.py` | Catches `openai.APIError` |
| `app/backend/prepdocs.py` | Creates OpenAI client for ingestion scripts |
| `app/backend/setup_cloud_ingestion.py` | Creates OpenAI client for cloud ingestion setup |

## Proposed Approach

Use MAF's **ChatClient-level API** (not the full Agent abstraction) because:
- The app has its own orchestration logic (RAG pipeline, query rewriting)
- The app manages its own conversation history
- The app has custom streaming logic for SSE responses
- A ChatClient-level migration preserves the existing architecture while adopting MAF

### Key API Mappings

| Current (openai) | Target (agent-framework) |
|------------------|--------------------------|
| `AsyncOpenAI` | `OpenAIChatClient` (Responses API) |
| `client.responses.create(input=..., model=..., stream=...)` | `client.get_response([Message(...)], stream=..., options={...})` |
| `client.embeddings.create(model=..., input=...)` | `OpenAIEmbeddingClient.get_embeddings([...], options={...})` |
| `EasyInputMessageParam` | `Message` from agent_framework |
| `FunctionToolParam` | `@tool` decorator or tool definitions |
| `ResponseStreamEvent` / `ResponseTextDeltaEvent` | `ChatResponseUpdate` |
| `Response` | `ChatResponse` |
| `response.output_text` | `response.text` |
| `get_bearer_token_provider(cred, scope)` | `credential=cred` on client constructor |

### Authentication Mapping

| Mode | Current | Target |
|------|---------|--------|
| Azure (Entra ID) | `get_bearer_token_provider(credential, "https://cognitiveservices.azure.com/.default")` passed as `api_key` | `credential=DefaultAzureCredential()` on constructor |
| Azure (API Key) | `api_key="..."` on `AsyncOpenAI` | `api_key="..."` on `OpenAIChatClient` |
| Local | `AsyncOpenAI(base_url=..., api_key="no-key-required")` | `OpenAIChatClient(base_url=..., api_key="no-key-required")` |
| Public OpenAI | `AsyncOpenAI(api_key=..., organization=...)` | `OpenAIChatClient(api_key=..., organization=...)` |

## Implementation Steps

### Step 1: Update Dependencies

**File**: `app/backend/requirements.in`

```diff
- openai>=1.109.1
+ agent-framework-openai>=1.6.0
```

- Remove `opentelemetry-instrumentation-openai` if MAF's `ChatTelemetryLayer` provides equivalent coverage
- Run `uv pip compile requirements.in -o requirements.txt --python-version 3.10` to regenerate lockfile

### Step 2: Migrate Client Factory (`prepdocslib/servicesetup.py`)

Replace `setup_openai_client()` to return both `OpenAIChatClient` and `OpenAIEmbeddingClient`:

```python
from agent_framework.openai import OpenAIChatClient, OpenAIEmbeddingClient

def setup_openai_client(openai_host, azure_credential, ...) -> tuple[OpenAIChatClient, OpenAIEmbeddingClient]:
    if openai_host == "azure":
        chat_client = OpenAIChatClient(
            model=openai_chat_model,
            azure_endpoint=azure_openai_endpoint,
            credential=azure_credential,
            api_version=azure_openai_api_version,
        )
        embedding_client = OpenAIEmbeddingClient(
            model=openai_embed_model,
            azure_endpoint=azure_openai_endpoint,
            credential=azure_credential,
            api_version=azure_openai_api_version,
        )
    elif openai_host == "local":
        chat_client = OpenAIChatClient(
            model=openai_chat_model,
            base_url=os.environ["OPENAI_BASE_URL"],
            api_key="no-key-required",
        )
        # ...
    # ...
    return chat_client, embedding_client
```

### Step 3: Migrate Base Approach (`approaches/approach.py`)

- Change `self.openai_client: AsyncOpenAI` → `self.chat_client: OpenAIChatClient`
- Add `self.embedding_client: OpenAIEmbeddingClient`
- Rewrite `create_response()`:

```python
from agent_framework import Message
from agent_framework.openai import OpenAIChatClient

async def create_response(self, messages, ..., stream=False):
    return await self.chat_client.get_response(
        messages,  # list[Message]
        stream=stream,
        options={
            "max_tokens": max_output_tokens,
            "temperature": temperature,
            "tools": tools,
            "reasoning": {"effort": reasoning_effort} if reasoning_effort else None,
        }
    )
```

- Rewrite `compute_text_embedding()`:

```python
async def compute_text_embedding(self, query):
    result = await self.embedding_client.get_embeddings(
        [query],
        options={"dimensions": self.embedding_dimensions} if self.embedding_dimensions else {}
    )
    return result[0].vector
```

### Step 4: Migrate Chat Approach (`approaches/chatreadretrieveread.py`)

Update streaming logic:

```python
# Current:
async for event in chat_completion:
    if isinstance(event, ResponseTextDeltaEvent):
        yield event.delta

# New:
async for chunk in response_stream:
    if chunk.text:
        yield chunk.text
```

Update non-streaming:

```python
# Current: response.output_text
# New: response.text
```

### Step 5: Migrate Prompt Manager (`approaches/promptmanager.py`)

```python
# Current:
from openai.types.responses import EasyInputMessageParam, FunctionToolParam

# New:
from agent_framework import Message
# Tools defined via @tool decorator or dict format
```

### Step 6: Migrate Embeddings (`prepdocslib/embeddings.py`)

```python
from agent_framework.openai import OpenAIEmbeddingClient

class OpenAIEmbeddings:
    def __init__(self, client: OpenAIEmbeddingClient, ...):
        self.client = client

    async def create_embedding_batch(self, texts):
        result = await self.client.get_embeddings(texts, options={"dimensions": self.dimensions})
        return [e.vector for e in result]
```

### Step 7: Migrate Media Describer (`prepdocslib/mediadescriber.py`)

```python
from agent_framework import Message
from agent_framework.openai import OpenAIChatClient

class MultimodalModelDescriber:
    def __init__(self, client: OpenAIChatClient, ...):
        self.client = client

    async def describe_image(self, image_data):
        response = await self.client.get_response(
            [Message("user", [{"type": "image_url", "image_url": {...}}, "Describe this image"])],
            options={"max_tokens": 500}
        )
        return response.text
```

### Step 8: Update Application Wiring (`app.py`)

- Update `setup_clients()` to use new factory
- Replace `OpenAIInstrumentor` with MAF's telemetry middleware
- Store new client types in app config

### Step 9: Update Error Handling (`error.py`)

- Verify that `openai.APIError` still propagates through MAF (it wraps the openai SDK internally)
- If not, catch MAF-specific exceptions

### Step 10: Update Ingestion Scripts

- `prepdocs.py`: Update client creation
- `setup_cloud_ingestion.py`: Update client creation

### Step 11: Update Azure Functions

- Update `requirements.txt` in each function directory
- Run `python scripts/copy_prepdocslib.py` to sync library changes

### Step 12: Update Tests

- Update mocks in `tests/conftest.py` to mock MAF types
- Run full test suite: `pytest tests/`
- Run e2e tests to verify streaming still works

## Risks and Considerations

| Risk | Mitigation |
|------|-----------|
| Error types may not propagate through MAF | Test error handling explicitly; MAF wraps openai internally so errors likely bubble through |
| Streaming format differences | The backend SSE format is custom JSON; verify the chunk content extraction produces identical output |
| Tool calling differences | Using ChatClient (not Agent) preserves manual tool-loop control; verify tool definitions format |
| OpenTelemetry coverage | Compare trace spans between current instrumentation and MAF's `ChatTelemetryLayer` |
| `openai>=1.99.0` requirement | Current pin is `openai==2.6.1` which satisfies this; compiled lockfile will update |
| Test mocks tightly coupled to openai types | Budget time for updating all test fixtures and conftest.py |
| Azure Functions have bundled copies of prepdocslib | Must re-run copy script after all changes |

## Estimated Scope

- ~10 source files to modify in `app/backend/`
- ~5-10 test files to update mocks
- 3 Azure Function `requirements.txt` files
- No frontend changes (frontend only calls backend REST API)
