# Cohere Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/cohere/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native Cohere client for chat, embeddings, and reranking in Kujo. Current source requires Kujo 1.6.0 or newer.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The offline gate also passed with AI SDK v1.2.0.

```bash
kujo run --interpreter /path/to/kennel/kennel.kujo -- add github:kujolang/cohere@v0.2.0
kujo run --interpreter /path/to/kennel/kennel.kujo -- install
```

## 30-second quick start

```kujo
from cohere import create_client, chat

client := create_client({"model": "command-a-03-2025"})
result := chat(client, {
    "messages": [
        {"role": "user", "content": "Explain Kujo in one sentence."},
    ],
})
if result["ok"] { print(result["output_text"]) }
else { print(result["message"]) }
```

## Native Provider API

Chat, embeddings, and reranking retain Cohere-native request and response data.

```kujo
from cohere import create_client, embed, rerank

client := create_client({"token": env("COHERE_API_KEY")})
embedding := embed(client, {"model": "embed-v4.0", "input_type": "search_document", "texts": ["Kujo is AI-native."]})
ranking := rerank(client, {
    "model": "rerank-v3.5",
    "query": "AI-native runtime",
    "documents": ["Kujo runtime", "A cookbook"],
})
```

## AI SDK integration

The provider factory exposes Cohere chat and float embeddings through the AI SDK
driver. Reranking remains a native operation.

```kujo
from cohere import cohere_provider
from ai_sdk import create_client, create_message, chat_completion, embeddings

client := create_client(cohere_provider({"model": "command-a-03-2025"}), null)
reply := chat_completion(client, [create_message("user", "Say hello.")], {})
vectors := embeddings(client, ["query text"], {"model": "embed-v4.0", "input_type": "search_query"})
```

Use `chat_completion_stream` for streaming chat. The driver assembles indexed
tool calls and preserves raw Cohere events and citations. Pass an embedding
model explicitly. The driver defaults embedding `input_type` to
`search_document`, and query embeddings can select `search_query`.

## Authentication and security

Set `COHERE_API_KEY` or pass `api_key` to the native client. Native requests use
`https://api.cohere.com`, disable redirects, and redact the API key in transport
errors and structured failure data.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

The offline gate uses the pinned AI SDK through `kennel_packages/ai-sdk` or
`AI_SDK_ROOT`. See [`docs/`](docs/) for implementation and conformance evidence.

The Kujo 1.5.0 VM has a pre-existing limitation when a native fixture
transport returns a result. Use `kujo run --interpreter` on that runtime
when supplying a custom transport.
