# Cohere Provider Package Contract v1 Conformance

Contract version: `1.0.1`.

| Requirement | Result | Evidence |
|---|---|---|
| README/license/source/tests | PASS | Required artifacts and onboarding. |
| Native client/fidelity | PASS | Chat, embed, and rerank native methods. |
| AI SDK driver | PASS | Public pure driver hooks in `src/provider.kujo`. |
| Honest capabilities | PASS | Rerank remains native-only. |
| Authentication/security | PASS | Host, HTTPS, credential, and redaction checks. |
| Deterministic tests | PASS | Five offline tests. |
| Kennel manifest/dependencies/exports | PASS | Immutable dependency and explicit exports. |
| Clean-room distribution | PENDING | Complete after remote tag. |
| Release metadata | PENDING | Complete after remote tag. |
| Documentation/agent guidance | PASS | README, report, conformance, example, AGENTS. |

No provider-specific AI SDK core change is required.
