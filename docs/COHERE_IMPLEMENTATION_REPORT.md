# Cohere Implementation Report

## Executive Summary

Native Cohere v2 client for chat, embeddings, and reranking with a public AI
SDK driver for chat.

## Official API Evidence

- https://docs.cohere.com/reference/chat
- https://docs.cohere.com/reference/embed
- https://docs.cohere.com/reference/rerank

## Evidence Date

2026-08-27.

## Protocol Classification

DISTINCT NATIVE PROTOCOL with JSON REST operations.

## Native Center of Gravity

Chat plus retrieval primitives: embeddings and first-class reranking.

## Native API Coverage

`/v2/chat`, `/v2/embed`, and `/v2/rerank` with native payload/result preservation.

## AI SDK Applicability Matrix

| Operation | Classification |
|---|---|
| Chat | AI SDK CHAT MAPPABLE |
| Embeddings | AI SDK EMBEDDINGS MAPPABLE in future |
| Rerank | NATIVE ONLY |

## Public Exports

`create_client`, `chat`, `embed`, `rerank`, `cohere_provider`, `cohere_driver`.

## Kujo Requirement / Dependencies

Kujo `>= 1.0.2`; immutable `github:kujolang/ai-sdk@v1.1.0`.

## Authentication / Security

`COHERE_API_KEY` is sent as Bearer authentication to `api.cohere.com`. Host,
HTTPS, embedded-credential, and redaction checks are fixture-covered.

## Native Semantics

Rerank remains native-only. Chat text, finish data, tool calls, usage, and raw
provider data are preserved where supplied.

## Streaming / Tools / Structured Output / Multimodal

The first release bounds streaming and multimodal claims; chat request fields
for tools and response formats are preserved for documented provider use.

## AI SDK Driver

Pure public driver hooks encode `/v2/chat`, decode text/finish/usage, and map
provider errors. No transport, retry, budget, or redaction control is performed.

## Tests

Five deterministic tests cover native endpoints, auth, embeddings, reranking,
driver mapping, and host security. Release gate is offline.

## Clean-Room Install / Installed Consumer Smoke

Pending until the immutable remote tag is created.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes / Kujo Changes / Kennel Changes

None.

## Contract Conformance

See `COHERE_PROVIDER_PACKAGE_CONFORMANCE.md`.

## Limitations

Native rerank is intentionally not normalized into AI SDK chat. Additional
provider endpoints are outside the first release.
