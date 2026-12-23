# Experiment: v1.9.0 Head-to-Head Token Efficiency vs. Other Coding Harnesses (Groq `openai/gpt-oss-120b`)

**Date:** 2026-12-23
**Binary:** Official `spec-ai v1.9.0` release (`aarch64-unknown-linux-gnu`), run in a container with the `blink-code-16M` model2vec cache
**Model:** Groq `openai/gpt-oss-120b` for every harness (`openai/gpt-oss-20b` configured as `fast_model` in the spec-ai default-template arm only)
**Workload:** 12 score-facing tasks from [`eishan05/harness-efficiency-bench`](https://github.com/eishan05/harness-efficiency-bench) (`v2` branch, `6535691`), one repeat (`r1`)
**Harnesses:** spec-ai (2 configs), Aider `0.86.2`, pi `1.6.0`, Claude Code `2.1.329` (`--bare`), OpenCode `1.19.6`, Codex CLI `0.171.0`

## Summary

How does spec-ai's token consumption compare with other harnesses when they all drive the same model through the same measurement path? Every harness ran in a container and talked to one logging proxy on the host, which held the Groq key and recorded each request's usage, so no harness's own accounting is trusted.

| Harness | Solved | Tokens / solve | Cache-discounted tokens / solve | Model calls / task | Cached share of input | Startup tax | Est. cost / solve |
|---|---:|---:|---:|---:|---:|---:|---:|
| Aider (`diff` format) | 11/12 | 4,062 | 3,371 | 1.0 | 23.6% | 2,953 | $0.0009 |
| pi | 10/12 | 9,851 | 4,782 | 4.9 | 62.6% | 1,283 | $0.0014 |
| **spec-ai, default template** | 9/12 | 18,092 | 7,775 | 4.8 | 67.3% | 2,215 | $0.0023 |
| **spec-ai, tuned** | **12/12** | 41,536 | 14,022 | 12.3 | 77.5% | 3,100 | $0.0049 |
| Claude Code (`--bare`) | 8/12 | 42,825 | 19,843 | 9.3 | 69.1% | 744 | $0.0071 |
| OpenCode | 9/12 | 81,320 | 22,747 | 8.8 | 81.2% | 8,101 | $0.0079 |
| Codex | 0/12 | n/a | n/a | 3.7 | 95.1% | 5,495 | n/a |

**Column definitions**
- **Tokens / solve:** total input + output tokens across all 12 tasks (cached input counted in full), divided by the number of solved tasks. Failed tasks still spend tokens, so they count against a harness.
- **Cache-discounted:** the same figure with cached input weighted at 0.1.
- **Startup tax:** tokens in a harness's first model call, which is fixed prompt overhead (median across tasks).
- **Est. cost:** per solved task, at the open-weight list card used elsewhere on this wiki: `$0.15` uncached input, `$0.075` cached input, `$0.60` output per million tokens. The cached rate is an assumption; Groq does not publish a cached-input price for this model.

### Headline
- **Tuned spec-ai is the only harness that solved all 12 tasks.** It used about the same tokens per solve as Claude Code (`41.5k` vs `42.8k`) and about half as many as OpenCode (`81.3k`).
- **spec-ai's prompt prefix is stable.** `77.5%` of its input was served from cache, with a median prefix reuse of `91.6%` between consecutive calls. Only OpenCode and Codex cached more.
- **Aider and pi are leaner but solved fewer tasks.** Aider's number is not like-for-like (see below).
- **The default `v1.9.0` template cannot run these tasks as shipped** (see Findings).

## Methodology

- **One measurement path.** Each harness ran in a Podman container (read-only root, tmpfs home, host user) and reached Groq only through a usage-only proxy on the host. The proxy swaps in the real key, so containers never held it. Token counts come from the proxy's per-call records, not from harness output.
- **Same tasks.** 12 tasks: 9 small Python repair/feature tasks, 2 `harness-stress-*` tasks (conflicting specs, log triage), and `toy-write-file`. Each is graded by a command oracle in the task workspace.
- **Same model.** `openai/gpt-oss-120b` on Groq for all arms. Concurrency was 2 harnesses at a time, well inside the `250k` tokens-per-minute limit.
- **Native configuration where possible.** Competitors ran with their own default prompts and tools, with only the minimum changes needed to reach Groq (below). spec-ai ran two ways: its first-run template with the minimum change needed to edit files, and a tuned profile.

### Per-harness adaptations
| Harness | How it reached Groq | Changes beyond defaults |
|---|---|---|
| spec-ai | OpenAI-compatible `base_url` | Default arm: `denied_tools` reduced to `["audio_transcribe"]` (see Findings). Tuned arm: see below. |
| Aider | OpenAI-compatible | None. `diff` edit format, repo map `8192` tokens. |
| pi | OpenAI-compatible | None. |
| Claude Code | Local LiteLLM bridge (Groq has no Anthropic Messages endpoint) | LiteLLM drops `prompt_cache_key`, which Groq rejects. `--bare`, `--max-budget-usd 20`. |
| OpenCode | Native `groq` provider | The OpenRouter provider sends a `usage` field Groq rejects. |
| Codex | Groq `/openai/v1/responses` | Set `model_reasoning_summary = none`, `web_search = disabled`, `features.multi_agent = false`. Proxy drops `client_metadata` and `include`. |

### spec-ai configurations
- **Default template:** the `v1.9.0` first-run config (`gpt-5` replaced by `gpt-oss-120b`, `fast_reasoning = true` with `gpt-oss-20b`). Safety limits: `max_model_calls_per_run = 6`, `max_tool_calls_per_run = 12`, `max_tool_loop_iterations = 5`.
- **Tuned:** temperature `0.2`, `blink-code-16M` embeddings, `approval = allow_all`, limits `128 / 256 / 128 / 12 / 800k`, `cached_token_budget_weight = 0.25`, `max_tool_output_bytes = 256000`, telemetry/plugins/skills/MCP off, graph features off, `fast_reasoning = false`, `memory_k = 20`.

The tuned profile was written by the spec-ai side. Competitor arms were not tuned. Read the solved counts with that in mind.

## Findings

### 1. The default template's limits cost it tasks
All 3 default-template failures (`harness-stress-conflicting-specs`, `python-plugin-registry`, `python-json-config-migration`) stopped on `max_tool_loop_iterations` (configured `5`). The same tasks pass under the tuned profile, which raises the limits and removes the other restrictions.

### 2. The shipped template's default agent cannot edit files
`[agents.default] denied_tools = ["audio_transcribe","bash","file_write","shell"]` in the `v1.9.0` first-run template. With it, the agent refused to write files, so the default arm needed `denied_tools` reduced to `["audio_transcribe"]` before it could attempt a task. The default-arm numbers above include that change.

### 3. Groq turns malformed tool calls into dead turns
Groq validates tool calls server-side and returns HTTP `400 tool_use_failed` when the model produces a call that does not match the declared schema. Harnesses that treat this as fatal lose the turn:

| Harness | Failed tasks from `tool_use_failed` |
|---|---:|
| Codex | 12/12 |
| Claude Code | 4/4 of its failures |
| OpenCode | 3/3 of its failures |
| spec-ai (either arm) | 0 |
| pi | 0 (its 2 failures were not diagnosed) |
| Aider | 0 (makes no tool calls) |

- **Codex** failed every task: `gpt-oss-120b` calls `apply_patch`, but Codex `0.171` can only declare that tool as a freeform (custom) tool, which Groq's Responses API rejects, so the call is invalid. Codex can't be made to run on this model/provider pair without changing the harness, so it is shown as not runnable instead of with a token figure.
- **Claude Code** hit it when the model sent `Read` with `path` instead of `file_path`.
- spec-ai never lost a task to this error. Whether it hit and recovered from any rejected calls was not counted separately.

### 4. Aider's number is a floor, not a like-for-like efficiency figure
Aider made exactly **1 model call per task** in all 12 runs. It has no tool loop: files are pre-loaded into the chat, the model returns `SEARCH/REPLACE` blocks as text, and Aider applies them itself. It never reads, runs tests, or verifies. That makes it very cheap and also shows how small these tasks are: most can be solved in one shot with the files in context. It says little about repos where files must be discovered.

### 5. Cache behavior
| Harness | Cached share of input | Cached share, calls 2+ | Median prefix reuse |
|---|---:|---:|---:|
| spec-ai tuned | 77.5% | 79.4% | 91.6% |
| spec-ai default | 67.3% | 67.1% | 90.4% |
| Claude Code | 69.1% | 69.5% | 88.9% |
| OpenCode | 81.2% | 81.7% | 96.4% |
| pi | 62.6% | 62.2% | 78.4% |
| Codex | 95.1% | 94.4% | 96.6% |
| Aider | 23.6% | n/a | n/a |

## Limitations

- **Single run, 12 tasks.** One repeat (`r1`). A one-task difference in solved count is within noise. Token figures could move with more repeats.
- **Small tasks.** These are short, self-contained repair tasks. They do not reproduce the cost profile of a large multi-session project such as the `policygate` benchmark (about `1.4M` tokens per task, see [[Experiment: v1.7.0 Official Release Baseline (blink-code-16M)|Experiment-v1.7.0-Baseline-Blink-Code]]).
- **Not tuned equally.** The tuned spec-ai arm used author-chosen settings; competitor arms used defaults.
- **Provider quirks affect the harnesses unevenly.** Groq's strict tool-call validation decided several failures. A second run where the proxy retries rejected calls would isolate token efficiency from tool-call robustness; it was not done.
- **Pi's 2 failures** (`python-csv-ledger-reconcile`, `python-plugin-registry`) were not diagnosed.
- **Bench changes are local.** The upstream bench was extended with a spec-ai image, Groq manifests, a LiteLLM bridge config, a Groq provider branch for OpenCode, and a `drop_request_fields` option in the usage proxy. These changes are not published.
- **Cost uses a list card, not a Groq invoice.**
- Failures are classified by searching harness output for `tool_use_failed` and for safety-limit messages; a failure with neither is listed as undiagnosed.

## Reproducing

The runs used `scripts/groq/run.sh suite r1` from the extended bench, with `JOBS=2`, `GROQ_API_KEY` set, and `uvx --python 3.12 --from 'litellm[proxy]' litellm --config scripts/groq/litellm.yaml` serving on `127.0.0.1:4000` for Claude Code. Pool with `scripts/v2/pool.py runs/groq/r1`.
