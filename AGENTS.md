# Agent Guidance

- Native entrypoint: `src/cohere.kujo`; AI SDK driver: `src/provider.kujo`.
- Keep reranking first-class and native-only; do not flatten it into chat.
- Preserve API-key redaction, HTTPS host policy, native response data, and fixture tests.
- Run `bash scripts/release_quality_gate.sh` before release.
