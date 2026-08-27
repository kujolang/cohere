# Cohere Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.1.0-black)](https://github.com/kujolang/cohere/releases/tag/v0.1.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native Cohere client for chat, embeddings, and reranking in Kujo.

## Install

```bash
kujo kennel add github:kujolang/cohere@v0.1.0
kujo kennel install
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
print(result["output_text"])
```

## Native Provider API

Chat, embeddings, and reranking retain Cohere-native request and response data.

```kujo
from cohere import create_client, embed, rerank

client := create_client({"token": env("COHERE_API_KEY")})
embedding := embed(client, {"model": "embed-v4.0", "texts": ["Kujo is AI-native."]})
ranking := rerank(client, {
    "model": "rerank-v3.5",
    "query": "AI-native runtime",
    "documents": ["Kujo runtime", "A cookbook"],
})
```

## AI SDK integration

The provider factory exposes Cohere chat and embeddings through the public AI
SDK driver boundary; reranking remains native-only.

```kujo
from cohere import cohere_provider
from ai_sdk import generate_text

provider := cohere_provider({"model": "command-a-03-2025"})
result := generate_text(provider, {
    "messages": [{"role": "user", "content": "Say hello."}],
})
print(result["text"])
```

## Authentication and security

Set `COHERE_API_KEY`. Requests use `https://api.cohere.com`, reject embedded
credentials and remote HTTP, and redact credentials from errors.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for implementation and conformance evidence.
