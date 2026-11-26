# Cerebras hardening, 2026-11-26

Baseline `3b2fe9d`. Reviewed the native chat and model-discovery routes, endpoint policy, bearer credentials, SSE framing, SDK encoding and normalization, and package exports.

- `99b4726` shares endpoint and credential validation across both native routes, disables redirects, checks the JSON success envelope, and accepts body-only SSE with CRLF and multiline frames. Raw native event data preserves provider reasoning fields.
- `c9b96db` forwards the full resolved SDK chat request and Cerebras reasoning and completion controls. It uses the pinned SDK's normalization for tool calls, finish reasons, and usage. The installed-package fixture follows the current tagged dependency graph. [Cerebras reasoning and streams](https://inference-docs.cerebras.ai/resources/glm-47-migration)

Four new regressions failed on the baseline and passed afterward. The eight-test release gate passed on published Kujo 1.5.0 and local 1.10.0 with pinned AI SDK v1.1.0, and on 1.10.0 with current AI SDK `d69c472`. Kujo 1.2.0 passed the native cases but altered raw stream metadata through the pinned SDK, so the verified package floor is 1.5.0. Separate archived candidate exports and a clean Kennel v0.1.1 installation passed. Inference requests used injected fixture transports.
