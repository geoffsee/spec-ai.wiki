# Experiment: `v1.1.1` ACP Dogfood — Building `acpspy`

**Date:** 2026-12-12  
**Release Tested:** [`geoffsee/spec-ai` `v1.1.1`](https://github.com/geoffsee/spec-ai/releases/tag/v1.1.1) (Immutable GitHub Release, `aarch64-apple-darwin`)  
**Protocol Under Test:** Agent Client Protocol (ACP v1) over stdio JSON-RPC 2.0 (`spec-ai acp`)  
**Model Backend:** Groq (`openai/gpt-oss-120b` via OpenAI-compatible endpoint)  
**Observability Stack:** `spec-ai-otel-relay` + `spec-ai-monitor` (`v1.1.1` release binaries)

---

## 1. Objective

Dogfood the first official immutable `spec-ai` release (`v1.1.1`) end-to-end — using only the published release artifacts — by driving `spec-ai acp` over real JSON-RPC 2.0 to build a non-trivial Rust CLI + library (**`acpspy`**) from scratch, while capturing every bidirectional ACP frame and streaming live OpenTelemetry events into `spec-ai-monitor`.

As a closed-loop verification, `acpspy` was then executed on **`examples/self_build.acp.jsonl`** — the exact ACP wire transcript recorded while `spec-ai 1.1.1` built `acpspy` itself.

---

## 2. Environment & Setup

### Release Artifact Verification
1. Downloaded `spec-ai-v1.1.1-aarch64-apple-darwin.tar.gz` and `SHA256SUMS.txt` from [`v1.1.1`](https://github.com/geoffsee/spec-ai/releases/tag/v1.1.1).
2. Verified `shasum -a 256 -c` matched `SHA256SUMS.txt` (`OK`).
3. Unpacked `spec-ai`, `spec-ai-otel-relay`, and `spec-ai-monitor` into `~/.spec-ai/releases/v1.1.1/`.
4. Verified `./spec-ai --version` reported `spec-ai 1.1.1` and `otool -L` showed only Apple system libraries (zero Homebrew/local dylib dependencies).

### Telemetry Pipeline
- Started `spec-ai-otel-relay` (`tcp://127.0.0.1:47110` ingest → `tcp://127.0.0.1:47111` publish).
- Started `spec-ai-monitor` (`http://127.0.0.1:41537`) subscribed to the relay.

### Agent Profile (`~/.spec-ai/acpspy-groq.toml`)
```toml
default_agent = "default"

[database]
path = "~/.spec-ai/acpspy-sessions.duckdb"

[model]
provider = "openai"
model_name = "openai/gpt-oss-120b"
api_key_source = "env:GROQ_API_KEY"
temperature = 0.2

[approval]
mode = "ask"

[safety]
enabled = true
max_model_calls_per_run = 128
max_tool_calls_per_run = 256
max_tool_loop_iterations = 128
max_repeated_tool_calls = 12
max_total_tokens_per_run = 800000
max_output_tokens_per_call = 8192

[telemetry]
enabled = true
ingest_endpoint = "tcp://127.0.0.1:47110"
publish_endpoint = "tcp://127.0.0.1:47111"
metric_export_interval_ms = 5000
service_name = "spec-ai-acpspy"

[plugins]
enabled = false

[skills]
enabled = false
project_skills = false

[mcp]
enabled = false
trust_project_servers = false
```

---

## 3. ACP v1 Protocol Surface Exercised

A lightweight Python JSON-RPC 2.0 client spawned `spec-ai acp -c ~/.spec-ai/acpspy-groq.toml`, recorded every `client->agent` and `agent->client` frame with millisecond timestamps into `examples/self_build.acp.jsonl`, and exercised:

| ACP Method / Notification | Verified Behavior |
|---|---|
| `initialize` | Returned `protocolVersion: 1`, `agentInfo: { name: "spec-ai", version: "1.1.1" }`, and session/load/list/resume/close capabilities. |
| `session/new` | Created isolated DuckDB-persisted sessions in the target workspace. |
| `session/prompt` | Executed multi-step Rust implementation, compilation, test, and clippy loops. |
| `session/update` (`agent_message_chunk`) | Streamed 903 text chunks (`4,719` chars) incrementally over stdout. |
| `session/update` (`tool_call`, `tool_call_update`) | Emitted live tool lifecycle updates across `read`, `edit`, `execute`, and `search` tools (201 tool calls total). |
| `session/request_permission` | Bidirectional agent→client approval prompts under `approval.mode = "ask"`; verified both `allow_once` (1) and `allow_always` (36) session permission caching. |
| `session/resume` | Resumed persisted sessions across fresh `spec-ai acp` process restarts without losing context. |
| `session/list` | Returned persisted sessions with auto-derived titles and timestamps. |
| `session/load` | Replayed persisted DuckDB session transcripts back over `session/update`. |
| `session/close` | Gracefully closed active sessions. |

---

## 4. Artifact Produced (`acpspy`)

`spec-ai 1.1.1` authored a clean Rust crate (`acpspy`) with zero warnings and 100% passing unit tests:

| File | Lines | Purpose |
|---|---:|---|
| `Cargo.toml` | 10 | Crate manifest (`anyhow`, `clap`, `serde`, `serde_json`) |
| `README.md` | 29 | CLI & library usage documentation |
| `src/parser.rs` | 78 | JSONL parser supporting timestamped envelopes and raw JSON-RPC 2.0 streams |
| `src/analyzer.rs` | 479 | Request/response pairing, session tracking, prompt latency percentiles, permission outcome tallying, and `session/update` tool/chunk analysis |
| `src/diagram.rs` | 262 | ASCII and Mermaid `sequenceDiagram` renderers with stream-burst collapsing |
| `src/lib.rs` | 123 | Library exports and 7 unit tests |
| `src/main.rs` | 65 | `acpspy summary [--json]` and `acpspy diagram [--format ascii\|mermaid]` CLI |
| `examples/self_build.acp.jsonl` | 1,647 | Full live ACP v1 wire transcript of the build itself |

### Verification Commands
- `cargo test` → **7 passed, 0 failed** (`0.00s`)
- `cargo clippy --all-targets -- -D warnings` → **0 warnings**
- `spec-ai-monitor` `/health` → **`forwarded: 1,986`, `rejected: 0`, `dropped: 0`, `malformed: 0`**

---

## 5. Self-Analysis Output (`examples/self_build.acp.jsonl`)

### Summary Metrics (`acpspy summary examples/self_build.acp.jsonl --json`)
```json
{
  "agent_name": "spec-ai",
  "agent_version": "1.1.1",
  "protocol_version": "1",
  "sessions": [
    "01a2694f-4dc8-70d2-9439-88b14fe5f75b",
    "01a26958-14f9-77af-9d47-a2d6f5ded59c",
    "01a26960-fae8-759b-b1d4-7bd5b7ec1180"
  ],
  "rpc_totals": {
    "requests": 69,
    "responses": 69,
    "notifications": 1509,
    "errors": 3,
    "unanswered_requests": []
  },
  "prompt_turns": {
    "count": 11,
    "completed_stop_reasons": {
      "max_tokens": 4,
      "end_turn": 4
    },
    "latency_ms": {
      "min": 18806,
      "p50": 54189,
      "p95": 170212,
      "max": 170212
    },
    "total_agent_message_chunks": 903,
    "total_agent_message_chars": 4719,
    "total_agent_thought_chunks": 0,
    "total_agent_thought_chars": 0
  },
  "tool_calls": {
    "total": 201,
    "by_kind": {
      "execute": 56,
      "edit": 66,
      "read": 63,
      "search": 16
    },
    "by_status": {
      "completed": 154,
      "failed": 47
    },
    "min": 0,
    "max": 4601,
    "avg": 120.71
  },
  "permissions": {
    "total_requests": 37,
    "outcomes": {
      "allow_always": 36,
      "allow_once": 1
    }
  }
}
```

### Generated Mermaid Diagram (`acpspy diagram examples/self_build.acp.jsonl --format mermaid`)
```mermaid
sequenceDiagram
    participant Client
    participant Agent
    Client->>Agent: initialize (protocol v1)
    Agent-->>Client: spec-ai 1.1.1
    Note over Client,Agent: Active sessions (3)
    Client->>Agent: session/prompt x11
    Agent-->>Client: prompt replies (p50 54189ms, max 170212ms)
    Agent->>Client: session/request_permission x37
    Client-->>Agent: permission outcomes (allow_always=36, allow_once=1 )
    Agent->>Client: session/update tool_call x201 (edit=66, execute=56, read=63, search=16)
    Note over Agent: tool_call_update (completed=154, failed=47, min 0ms avg 120.7ms max 4601ms)
    Agent--xClient: JSON-RPC errors x3
    Note over Agent: [stream] agent_message_chunk x903 (4719 chars)
```

---

## 6. Baseline Token Profile (Unoptimized Tool Loop)

> **Context:** This run was an **unoptimized baseline stress-test** across **11 prompt turns and 201 tool calls** on Groq (`openai/gpt-oss-120b`) with tool-output pruning and automatic context compaction not yet implemented. Like any uncompacted tool loop, every tool-call round-trip re-sends the accumulated conversation context, so totals are overwhelmingly **re-sent input context (~96%)** rather than generated output (~4%). The `max_total_tokens_per_run` safety guard (`800,000`) operated as designed to cap long turns.

Per-turn totals (`prompt_tokens + completion_tokens` across all LLM round-trips in the turn) were directly observed for 5 of the 11 turns (4 via `max_total_tokens_per_run` guard messages and Turn 11 via `spec-ai-monitor`'s live OTel `llm.tokens` metrics):

| Turn | Session | Tool Calls | Stop Reason | Input | Output | Cached | Total |
|---:|---|---:|---|---:|---:|---:|---:|
| 1 | `01a2694f` | 43 | `max_tokens` (guard) | *not split* | *not split* | *not tracked* | `814,844` |
| 3 | `01a2694f` | 26 | `max_tokens` (guard) | *not split* | *not split* | *not tracked* | `836,839` |
| 4 | `01a2694f` | 29 | `max_tokens` (guard) | *not split* | *not split* | *not tracked* | `817,650` |
| 10 | `01a26958` | 16 | `max_tokens` (guard) | *not split* | *not split* | *not tracked* | `841,950` |
| 11 | `01a26960` | 6 | `end_turn` | `91,937` | `3,827` | *not tracked* | `95,764` |

- **Output vs. input:** On Turn 11 (a clean 6-tool-call edit + test + clippy turn where live OTel counters were captured), **Output** was only **`3,827` tokens (~4%)**, while **`91,937` tokens (~96%)** were **Input** (re-sent prompt/tool context across 7 model calls). **Cached** input tokens are not yet reported separately by `spec-ai` (tracked in [#16](https://github.com/geoffsee/spec-ai/issues/16)).
- **Measurement gap:** Turns 1, 3, 4, and 10 only logged the combined `max_total_tokens_per_run` guard total, and Turns 2, 5, 6, 7, 8, and 9 (81 tool calls) were not persisted across process restarts because `spec-ai-monitor` resets per-process OTel counters and ACP `session/prompt` responses do not yet emit `usage` metadata.
- **Takeaway:** This baseline establishes a clear, measurable target for token accounting and context optimization tracked in [#16](https://github.com/geoffsee/spec-ai/issues/16), [#17](https://github.com/geoffsee/spec-ai/issues/17), and [#18](https://github.com/geoffsee/spec-ai/issues/18).

---

## 7. Findings & Optimization Targets

1. **Zero unanswered RPC frames & zero dropped telemetry:** Across 1,647 bidirectional JSON-RPC frames and 1,986 OTel relay events, every request received a paired response (`unanswered_requests: []`) and `spec-ai-monitor` reported zero dropped or malformed events.
2. **Surface & persist token accounting (`input`, `output`, `cached`):** Emit token usage in ACP `session/prompt` `_meta`, persist per-session/turn usage in DuckDB, and record `cached_tokens` in `llm.tokens` so optimization work can be measured accurately across restarts.
3. **Prune/stub stale tool outputs & compact resumed sessions:** In 20–40 tool-call turns, re-sending verbatim `file_read`, `file_write`, and `cargo test` payloads causes quadratic input-token growth (~96% input). Stubbing superseded tool outputs and auto-compacting history on `session/resume` (where Turn 10 burned `841,950` tokens in just 16 tool calls) is the highest-leverage cost reduction.
4. **Prompt-cache prefix stability:** Keep system prompts, tool schemas, and immutable history prefixes byte-stable to maximize provider-side prompt caching.
5. **Eliminate wasted round-trips (`47 / 201` tool calls failed):** Add an automatic 1–2× internal retry with format-repair guidance on provider `tool_use_failed` (HTTP 400), graceful fallback when `rg` is absent from `PATH`, and tighter `file_edit` mismatch diagnostics.
