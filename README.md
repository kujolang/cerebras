# Kujo Cerebras Provider

Native Cerebras OpenAI-compatible chat client with Cerebras reasoning, tools, vision, and an AI SDK adapter.

```bash
kujo package-add github:kujolang/cerebras@v0.1.0
export CEREBRAS_API_KEY=your-key
```

```kujo
from cerebras import create_client, client_chat
c := create_client({})
r := client_chat(c, {"model":"cerebras-large-latest","messages":[{"role":"user","content":"Hello"}],"reasoning_effort":"high"})
```

Native use preserves Cerebras response fields, reasoning controls, tools, and usage metadata. `cerebras_provider()` supplies normalized AI SDK chat and streaming semantics. Tests are offline and credential-free.
