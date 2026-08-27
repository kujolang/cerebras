# Cerebras Implementation Report

## Executive Summary

Initial Kujo Cerebras package for the documented Cerebras OpenAI-compatible HTTP API, with a provider-qualified native client and pure AI SDK driver.

## Official API Evidence / Evidence Date

Cerebras's official SDK documents `CEREBRAS_API_KEY`, clients, chat completions, model listing, tool calls, and streaming. The API uses `https://api.cerebras.ai/v1`, bearer authentication, and chat-completions-compatible requests. Evidence date: 2026-08-27. Source: official [Cerebras Cloud SDK](https://github.com/Cerebras/cerebras-cloud-sdk-python).

## Protocol Classification

OPENAI-COMPATIBLE WITH PROVIDER EXTENSIONS. Cerebras provides chat-completions-compatible wire semantics with Cerebras model and inference metadata.

## Architecture / Native API Coverage

Native client: `src/cerebras.kujo`; AI SDK adapter: `src/provider.kujo`; root exports: `cerebras.kujo`. Chat, model listing, SSE parsing, tools, reasoning options, and usage are covered.

## Public Exports

`create_client`, `chat`, `client_chat`, `client_models`, `parse_stream`, `cerebras_provider`, `cerebras_driver`.

## Kujo Requirement / AI SDK Dependency

Kujo >= 1.0.2; `github:kujolang/ai-sdk@v1.1.0`.

## Authentication / Native Semantics / Streaming

Bearer `CEREBRAS_API_KEY`, HTTPS enforcement, URL credential rejection, redaction, protected headers, and OpenAI-compatible SSE parsing. Native response fields remain in raw provider data.

## Tools / Structured Output / Reasoning / Multimodal / Embeddings

Tools, response format, reasoning, and provider-supported content fields remain provider-owned. Embeddings and multimodal model tasks are not claimed.

## Usage / Finish Reasons / Errors

Prompt/completion/total usage maps where supplied. Native error payloads and provider codes are retained subject to redaction.

## AI SDK Driver / Security / Tests

Pure descriptor/decoder hooks with no network I/O or policy bypass. Two deterministic offline files plus installed consumer smoke are included.

## Clean-Room Install / Installed Consumer Smoke

Passed with Kujo v1.0.2, including immutable Kennel add/install/reinstall/validate and installed consumer smoke with `KUJO_MODULE_PATH` unset.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes / Kujo Changes / Kennel Changes

None. Embeddings are exposed natively; the normalized AI SDK driver claims chat capabilities only because paired embedding hooks are not implemented.

## Contract Conformance / Limitations

See `CEREBRAS_PROVIDER_PACKAGE_CONFORMANCE.md`. Native gRPC SDK semantics, image/video generation endpoints, files, batch jobs, and realtime features are outside this initial HTTP package.
