# Kujo Cerebras Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/cerebras/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

High-throughput Cerebras inference for Kujo through its compatible API. The verified minimum runtime is Kujo 1.5.0.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The offline gate also passed with AI SDK v1.2.0.

The current package requires Kujo 1.6.0 or newer.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/cerebras@v0.2.0 \
  --alias cerebras
kujo run /path/to/kennel/kennel.kujo -- install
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

if result["ok"] {
    print(result["data"]["choices"][0]["message"]["content"])
} else {
    eprint(result["message"])
    exit(1)
}
```

## Native API

The native client exposes JSON chat replies, model discovery, and a parser for Cerebras SSE event data. Use the AI SDK stream entry point for streamed requests.

## AI SDK integration

`cerebras_provider({"model": "gpt-oss-120b"})` supplies normalized chat and streaming, including tool calls and token counts. The driver forwards `reasoning_effort`, `clear_thinking`, and related Cerebras options and keeps the returned reasoning metadata in raw events.

## Authentication and security

Set `CEREBRAS_API_KEY`. Native endpoints require HTTPS, use their configured host, and disable redirects. Credential values are redacted from native errors.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The release quality gate uses deterministic fixtures. Install the pinned Kennel dependency or set `AI_SDK_ROOT` before running it. See [docs/](docs/) for implementation and Contract v1 evidence.
