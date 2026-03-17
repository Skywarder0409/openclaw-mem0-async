# openclaw-mem0-async

Async autoCapture fork of [`@mem0/openclaw-mem0`](https://github.com/mem0ai/mem0) for [OpenClaw](https://github.com/openclaw/openclaw) agents.

The original plugin uses **synchronous** autoCapture — every agent turn blocks until LLM fact extraction completes. This fork replaces it with a **file-based async queue**, so memory extraction runs in the background without blocking agent responses.

## What's different from upstream

### Async Capture Queue

The original plugin calls `Memory.add()` synchronously after each agent turn. On local/CPU-only LLMs this can add seconds of latency to every response.

This fork introduces a file-based capture queue (`~/.openclaw/state/openclaw-mem0/capture-queue/`) with:

- **Non-blocking enqueue** — messages are written to `pending/` and processed by a background worker
- **Automatic retry** — transient failures retry up to 5 times with backoff
- **Deduplication** — identical message batches are deduplicated by content hash
- **Status tracking** — `status.json` shows queue state, last error, success count
- **Graceful lifecycle** — worker starts/stops with the plugin, survives gateway restarts

### Message Cleaning

Local LLMs (especially smaller models) struggle with metadata noise in messages. Before fact extraction, the queue worker strips:

- **User message envelopes** — `Conversation info (untrusted metadata)` and `Sender (untrusted metadata)` JSON blocks
- **Injected memories** — `<relevant-memories>` tags from autoRecall
- **System reminders** — `<system-reminder>` tags

This significantly improves extraction quality on models like Qwen3.5 (9B and below).

### Local LLM Compatibility Fixes

- **Ollama URL handling** — `ConfigManager.mergeConfig()` drops the `url` field; this fork preserves both `url` and `baseURL`
- **ensureModelExists crash** — `ollama.pull()` throws on read-only Ollama data dirs; this fork catches the error and continues
- **modelProperties passthrough** — `OllamaLLM` constructor didn't store `config`, so `think: false` was silently dropped; this fork patches it post-instantiation
- **OpenAI-compatible endpoints** — Works with llama.cpp and other OpenAI-compatible servers by setting provider to `"openai"` with custom `baseURL`

## Setup

### Prerequisites

- [OpenClaw](https://github.com/openclaw/openclaw) gateway
- One of:
  - [Ollama](https://ollama.ai) for LLM and embeddings
  - [llama.cpp](https://github.com/ggerganov/llama.cpp) server (OpenAI-compatible)
  - Any OpenAI-compatible API
- [Qdrant](https://qdrant.tech/) (or other supported vector store)

### Installation

Copy this plugin to your OpenClaw extensions directory:

```bash
cp -r . ~/.openclaw/extensions/openclaw-mem0
cd ~/.openclaw/extensions/openclaw-mem0
npm install
```

### Configuration

Add to your `openclaw.json`:

```json
{
  "plugins": {
    "entries": {
      "openclaw-mem0": {
        "enabled": true,
        "config": {
          "mode": "open-source",
          "userId": "your-user-id",
          "autoRecall": true,
          "autoCapture": true,
          "oss": {
            "embedder": {
              "provider": "openai",
              "config": {
                "model": "bge-m3",
                "baseURL": "http://127.0.0.1:8081/v1",
                "apiKey": "local",
                "embeddingDims": 1024
              }
            },
            "vectorStore": {
              "provider": "qdrant",
              "config": {
                "host": "localhost",
                "port": 6333,
                "dimension": 1024,
                "collectionName": "memories"
              }
            },
            "llm": {
              "provider": "openai",
              "config": {
                "model": "your-model-name",
                "baseURL": "http://127.0.0.1:8082/v1",
                "apiKey": "local"
              }
            }
          }
        }
      }
    }
  }
}
```

**Using Ollama directly** — set provider to `"ollama"` and `baseURL` to your Ollama host (e.g. `http://localhost:11434`). No `apiKey` needed.

**Using llama.cpp / vLLM / other OpenAI-compatible servers** — set provider to `"openai"` with the server's `/v1` endpoint as `baseURL`.

## Capture Queue

### How it works

1. Agent turn completes → messages enqueued to `pending/`
2. Background worker picks up task → moves to `processing/`
3. Messages cleaned (envelopes stripped) → `Memory.add()` called
4. Success → moved to `done/` | Failure → retry or moved to `failed/`

### Monitoring

```bash
# Check queue status
cat ~/.openclaw/state/openclaw-mem0/capture-queue/status.json

# Count tasks by state
ls ~/.openclaw/state/openclaw-mem0/capture-queue/pending/  | wc -l
ls ~/.openclaw/state/openclaw-mem0/capture-queue/done/     | wc -l
ls ~/.openclaw/state/openclaw-mem0/capture-queue/failed/   | wc -l
```

### Queue status fields

| Field | Description |
|-------|-------------|
| `workerState` | `idle` or `running` |
| `queued` | Tasks waiting to be processed |
| `processing` | Currently running task |
| `done` | Successfully completed |
| `failed` | Failed after max retries |
| `lastSuccessAt` | Timestamp of last successful capture |
| `lastError` | Most recent error message |

## Per-agent Memory Isolation

Each agent gets its own memory namespace: `{userId}:agent:{agentId}`. Memories from one agent are invisible to others unless explicitly queried with the `agentId` parameter.

## Agent Tools

| Tool | Description |
|------|-------------|
| `memory_search` | Search memories by natural language |
| `memory_list` | List all stored memories |
| `memory_store` | Explicitly save a fact |
| `memory_get` | Retrieve a memory by ID |
| `memory_forget` | Delete by ID or by query |

All tools accept optional `agentId` to query across agent namespaces.

## Upstream

This is a fork of [`@mem0/openclaw-mem0@0.3.3`](https://www.npmjs.com/package/@mem0/openclaw-mem0) (Apache-2.0).

Key upstream bugs have been reported:
- [mem0ai/mem0#4371](https://github.com/mem0ai/mem0/pull/4371) — OllamaLLM modelProperties passthrough + pull failure handling

## License

Apache-2.0 — see [LICENSE](LICENSE).

Original work: Copyright 2024 Mem0.ai
Modifications: Copyright 2026 Skywarder0409
