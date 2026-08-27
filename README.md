# Kujo Cerebras Provider

[![Version](https://img.shields.io/badge/version-0.1.1-black)](https://github.com/kujolang/cerebras/releases/tag/v0.1.1)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

High-throughput Cerebras inference for Kujo through its compatible API.

## Install

```bash
kujo run /path/to/kennel/kennel.kujo \
  --interpreter \
  -- add github:kujolang/cerebras@v0.1.1 \
  --alias cerebras
kujo run /path/to/kennel/kennel.kujo --interpreter -- install
export CEREBRAS_API_KEY=your-key
```

## 30-second quick start

```kujo
from cerebras import create_client, client_chat

client := create_client({})
request := {
    "model": "gpt-oss-120b",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native layer preserves Cerebras responses, model listing, tools, reasoning controls, streaming, inference metadata, and usage.

## AI SDK integration

`cerebras_provider({"model": "gpt-oss-120b"})` supplies normalized chat and streaming semantics through the compatible driver.

## Authentication and security

Set `CEREBRAS_API_KEY`. Remote endpoints require HTTPS; credentials are redacted and protected headers cannot be overridden.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
