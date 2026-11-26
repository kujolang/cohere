# Cohere provider hardening, 2026-11-26

Reviewed baseline `97f6e9008c532bb3d2c98866a589ebe3bd49f3c9` across native
chat, embeddings and rerank, SDK hooks, public exports, package metadata, and
release evidence. The protocol mapping follows Cohere's
[chat](https://docs.cohere.com/reference/chat),
[streaming](https://docs.cohere.com/v2/reference/chat-stream),
[embed](https://docs.cohere.com/reference/embed), and
[rerank](https://docs.cohere.com/reference/rerank) references.

- Native requests validate the canonical HTTPS origin and API key before
  transport, disable redirects, redact nested error fields, and reject malformed
  operation responses. Chat extracts assistant text while preserving native data.
  Rerank keeps its native payload and result.
- The SDK driver now has every hook required by its declared capabilities.
  Authenticated chat preserves native tool and citation inputs, normalizes
  output and usage, and retains the raw response. Float embeddings carry
  the input purpose and output dimension.
- Streaming assembles tool arguments by index, preserves native events, and
  requires a terminal message and completed tool calls. The parser handles
  CRLF, multiline data, segmented chunks, and body-only input.

Six regressions failed on baseline. All ten native and SDK tests passed with
pinned AI SDK v1.1.0 using released Kujo 1.5.0 and the local 1.10.0 build.
The same suite passed with SDK `d69c472` on 1.10.0. The pinned SDK raw-chat
fixture failed on Kujo 1.2.0 and 1.4.0, so the current package minimum is 1.5.0.
Module checks and a fresh real v0.1.1 Kennel tag install, reinstall, validation,
and installed smoke passed. The candidate archive exercised the public module
from an empty consumer directory. The 1.10.0 VM and interpreter returned the
same successful chat content as the published 1.5.0 interpreter. The published
1.5.0 VM's custom-transport result limitation also reproduces on baseline.
All tests used fixture inputs and credentials.
