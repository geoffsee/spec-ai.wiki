# Experiment: v1.9.0 Token Efficiency vs. Other Coding Harnesses on Groq `openai/gpt-oss-120b`

**Date:** 2026-12-23 / 2026-12-24
**Binary:** Official `spec-ai v1.9.0` release (`aarch64-unknown-linux-gnu`), run in a container with the `blink-code-16M` model2vec cache
**Model:** Groq `openai/gpt-oss-120b` for every harness (`openai/gpt-oss-20b` configured as `fast_model` in the spec-ai default-template arm only)
**Workload:** 12 score-facing tasks from [`eishan05/harness-efficiency-bench`](https://github.com/eishan05/harness-efficiency-bench) (`v2` branch, `6535691`)
**Rounds:** `r1` (stock harnesses, 1 repeat) and the **fair round** (3 repeats, retry on `tool_use_failed`, Aider test loop on, a third spec-ai profile)
**Harnesses:** spec-ai (3 configs), Aider `0.86.2`, pi `1.6.0`, Claude Code `2.1.329` (`--bare`), OpenCode `1.19.6`, Codex CLI `0.171.0`

## Read this first

**This is not a ranking.** The harnesses do different jobs. Aider makes one model call and applies a text edit; spec-ai, Claude Code, OpenCode, pi and Codex run an agent loop with tools. The spec-ai arms were configured by the spec-ai side; competitors ran on defaults. Groq's strict tool-call validation also hurt harnesses unevenly. Use the numbers to see where tokens go, not to name a winner.

The first round (`r1`) was criticised as not like-for-like, mainly because Aider never ran commands and Groq rejections ended runs for some harnesses. The **fair round** below addresses both and is the one to quote. `r1` is kept at the end for reference.

## Fair round results

3 repeats x 12 tasks = 36 task runs per arm. Token figures are medians over the 3 repeats (min to max in the next column); cost is the pooled total per task.

| Harness | Solved (of 36) | Tokens / solve (median) | Min to max | Cache-discounted / solve | Model calls / task | Cached share of input | Est. cost / task | Est. cost / solve |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Aider (`diff`, test loop on) | 36 | 3,945 | 3,758 - 4,363 | 3,042 | 1.1 | 41% | $0.0009 | $0.0009 |
| pi | 28 | 9,667 | 9,593 - 9,683 | 4,217 | 4.7 | 67% | $0.0011 | $0.0014 |
| **spec-ai, default template** | 31 | 15,886 | 14,968 - 16,229 | 5,193 | 4.8 | 77% | $0.0017 | $0.0020 |
| **spec-ai, `limits` (limits raised only)** | 36 | 34,260 | 32,795 - 36,299 | 11,435 | 9.9 | 79% | $0.0042 | $0.0042 |
| Claude Code (`--bare`) | 35 | 35,124 | 29,514 - 40,598 | 17,422 | 12.8 | 68% | $0.0064 | $0.0066 |
| **spec-ai, tuned** | 36 | 44,382 | 42,113 - 46,807 | 14,699 | 12.9 | 78% | $0.0053 | $0.0053 |
| OpenCode | 30 | 99,876 | 87,154 - 103,975 | 21,929 | 11.1 | 88% | $0.0073 | $0.0088 |
| Codex (custom model catalog) | 5 | 217,622 | 182,720 - 427,459 | 46,319 | 4.3 | 88% | $0.0031 | $0.0224 |

**Column definitions**
- **Tokens / solve:** total input + output tokens across the 12 tasks of one repeat (cached input counted in full) divided by tasks solved in that repeat. Failed tasks still spend tokens, so they count against a harness.
- **Cache-discounted:** the same with cached input weighted at 0.1.
- **Est. cost:** at the open-weight list card used elsewhere on this wiki: `$0.15` uncached input, `$0.075` cached input, `$0.60` output per million tokens. The cached rate is an assumption; Groq does not publish one for this model. Cost per solve divides total cost by solved tasks.
- Retried requests that Groq rejected carry no usage record, so retried arms are **lower bounds** (see Retries).

### What changed from `r1`

| Change | Why |
|---|---|
| Usage proxy retries a request up to 4 times when Groq answers `tool_use_failed` (including the SSE `event: error` / `response.failed` form) | Stops a Groq rejection from ending a run, so tokens reflect the harness rather than provider validation |
| Aider runs `python3 -m unittest discover -s tests` after its edit (`--auto-test`) and may fix failures | `r1` Aider never ran any command |
| spec-ai gets a third profile, `limits` | Separates "limits were too low" from "everything else in the tuned profile" |
| 3 repeats instead of 1 | Show run-to-run spread |
| Codex runs with a patched model catalog | See Codex below. It still cannot run properly |

### Findings

**1. Aider stays cheapest even with its tests running.** With the test loop enabled Aider solved 36/36 at `3.9k` tokens per solve and `1.1` calls per task, so about 4 of 36 runs needed a second call. This does not support the idea that skipping command execution explains its low cost on this task set. These tasks are small and fit in context, so a one-shot SEARCH/REPLACE edit usually passes. It says little about repos where files must be found first.

**2. The spec-ai default template cannot solve all 12 tasks, and the cause is its limits.** All 5 default-template failures (`harness-stress-conflicting-specs` once, `python-cli-subcommands` once, `python-plugin-registry` 3 of 3 repeats) stopped on `max_tool_loop_iterations = 5`. The `limits` profile, which changes only the safety limits, solved 36/36. So most of the extra cost of the tuned profile is the model working longer on tasks the template cuts off.

**3. The tuned profile costs more than `limits` and solved the same.** Tuned spent `44.4k` tokens per solve against `34.3k` for `limits` (`+30%`). Both solved 36/36. On this workload the extra tuned settings (`approval = allow_all`, `memory_k = 20`, `fast_reasoning = false`, etc.) bought nothing measurable. Its first-call cache share (`59.7%`) is also lower than `limits` (`91.2%`).

**4. Where spec-ai sits.** Among arms that solved at least 35/36 (Aider, spec-ai `limits`, Claude Code, spec-ai tuned), spec-ai `limits` is below Claude Code on tokens per solve (`34.3k` vs `35.1k`) and clearly below on cost (`$0.0042` vs `$0.0066` per solve), largely because Claude Code produces `6.1k` output tokens per task against `2.1k`. Per solve, Aider uses about 9x fewer tokens and costs about 5x less than spec-ai `limits`; pi uses about 3.5x fewer tokens and costs about 3x less, but solved 28/36. These are one model, one provider and 12 small tasks.

**5. Input tokens are the cost driver.** For spec-ai `limits`, per task `32.4k` input tokens (`79%` cached) against `2.1k` output. spec-ai's prompt prefix is stable (median prefix reuse `91%`), but at `9.9` calls per task the repeated context dominates.

**5a. Startup tax.** spec-ai's first call is about `2.2k` tokens by default and `3.4k` tuned; Claude Code `1.1k`, pi `1.3k`, Aider `3.0k`, OpenCode `8.1k`, Codex `8.7k`.

### Retries

Groq validates tool calls server-side and returns HTTP `400 tool_use_failed` (or an in-stream error) when the model emits a call that does not match the declared schema. The proxy retried these. Retries counted in the proxy log over 36 task runs:

| Harness | Proxy retries |
|---|---:|
| Codex | 422 |
| Claude Code | 368 |
| pi | 161 |
| OpenCode | 24 |
| spec-ai tuned | 2 |
| spec-ai default / `limits` | 0 |
| Aider | 0 |

Rejected requests carry no usage, so their tokens are not counted. For Codex, Claude Code and pi the true spend is higher than shown. spec-ai's agent loop hits this error far less often in this setup.

### Codex does not run on this provider

Codex has no Groq preset (built-in providers are OpenAI, Ollama, LM Studio and Bedrock; `wire_api = "chat"` is unsupported). Through a custom Responses provider it fails because `gpt-oss-120b` calls `apply_patch`, which Codex `0.171` can only declare as a freeform (custom) tool, and Groq's Responses API rejects it. The fair round used a patched model catalog that removes `apply_patch` and tells the model to edit with shell commands. That gets Codex running but `gpt-oss-120b` often emits `exec_command.cmd` as an array, which Groq rejects. Result: 5/36 solved. Treat the Codex row as "not runnable", not as a measure of Codex's efficiency.

### Failures that were not diagnosed

spec-ai's default failures are all `max_tool_loop_iterations`. Failures for pi (8), OpenCode (6) and Claude Code (1) were not diagnosed beyond "oracle failed". Codex logs contain `tool_use_failed` for many failures; the rest are undiagnosed. Failures are classified by searching harness output, so a failure with no matching string is listed as undiagnosed.

## Methodology

- **One measurement path.** Each harness ran in a Podman container (read-only root, tmpfs home, host user) and reached Groq only through a usage-only proxy on the host. The proxy swaps in the real key, so containers never held it. Token counts come from the proxy's per-call records, not from harness output.
- **Same tasks.** 12 tasks: 9 small Python repair/feature tasks, 2 `harness-stress-*` tasks (conflicting specs, log triage), and `toy-write-file`. Each is graded by a command oracle in the task workspace.
- **Same model.** `openai/gpt-oss-120b` on Groq for all arms. Concurrency was 2 harnesses at a time, inside the `250k` tokens-per-minute limit.
- **Native configuration where possible.** Competitors ran with their own default prompts and tools, with only the minimum changes needed to reach Groq.

### Per-harness adaptations
| Harness | How it reached Groq | Changes beyond defaults |
|---|---|---|
| spec-ai | OpenAI-compatible `base_url` | Default arm: `denied_tools` reduced to `["audio_transcribe"]`. `limits` and tuned: see below. |
| Aider | OpenAI-compatible | `diff` edit format, `--yes-always`, repo map `8192`; fair round adds `--auto-test` with the task's unittest command. No auto-lint, no auto-commit. |
| pi | OpenAI-compatible | None. |
| Claude Code | Local LiteLLM bridge (Groq has no Anthropic Messages endpoint) | LiteLLM drops `prompt_cache_key`, which Groq rejects. `--bare`, `--max-budget-usd 20`. |
| OpenCode | Native `groq` provider | The OpenRouter provider sends a `usage` field Groq rejects. |
| Codex | Groq `/openai/v1/responses` | `model_reasoning_summary = none`, `web_search = disabled`, `features.multi_agent = false`. Proxy drops `client_metadata` and `include`. Fair round: custom model catalog without `apply_patch`. |

### spec-ai configurations
- **Default template:** the `v1.9.0` first-run config (`gpt-5` replaced by `gpt-oss-120b`, `fast_reasoning = true` with `gpt-oss-20b`). Safety limits: `max_model_calls_per_run = 6`, `max_tool_calls_per_run = 12`, `max_tool_loop_iterations = 5`.
- **`limits`:** the default template with only the safety limits raised: `max_model_calls_per_run = 128`, `max_tool_calls_per_run = 256`, `max_tool_loop_iterations = 128`, `max_repeated_tool_calls = 12`, `max_total_tokens_per_run = 800000`, `max_output_tokens_per_call = 8192`, `max_prompt_bytes_per_run = 4000000`, `max_tool_output_bytes = 256000`.
- **Tuned:** `limits` plus temperature `0.2`, `blink-code-16M` embeddings, `approval = allow_all`, `cached_token_budget_weight = 0.25`, telemetry/plugins/skills/MCP off, graph features off, `fast_reasoning = false`, `memory_k = 20`.

The spec-ai profiles were written by the spec-ai side. Competitor arms were not tuned.

## Product findings for spec-ai

- The `v1.9.0` first-run template denies `bash`, `shell` and `file_write` for the default agent: `[agents.default] denied_tools = ["audio_transcribe","bash","file_write","shell"]`. The default arm needed `denied_tools` reduced to `["audio_transcribe"]` before it could attempt a task.
- The template's loop limit (`max_tool_loop_iterations = 5`) fails 5 of 36 default-template task runs here; raising limits alone fixes all of them.
- The tuned profile adds cost over `limits` without improving solved count on these tasks.

## Limitations

- **12 small tasks, 3 repeats, one model, one provider.** They do not reproduce the cost profile of a large multi-session project such as the `policygate` benchmark (about `1.4M` tokens per task, see [[Experiment: v1.7.0 Official Release Baseline (blink-code-16M)|Experiment-v1.7.0-Baseline-Blink-Code]]).
- **Not tuned equally.** spec-ai profiles were author-chosen; competitors ran defaults.
- **Retried arms are lower bounds.** Rejected requests have no usage record.
- **Retrying is itself an intervention.** It favours harnesses that hit `tool_use_failed` often (Codex, Claude Code, pi). It does not make Codex runnable.
- **Aider's test command** is the task's own unittest command; its oracle may be stricter than the visible tests.
- **Cost uses a list card, not a Groq invoice.**
- **Bench changes are published as a patch overlay** in [geoffsee/spec-ai#127](https://github.com/geoffsee/spec-ai/pull/127) (`utilities/harness-bench/`), not upstream.

## Reproducing

From the extended bench: `GROQ_ROUND=fair uv run --with pyyaml python scripts/gen_groq_manifests.py`, then `MANIFESTS=groq-fair RUNS_DIR=groq-fair JOBS=2 scripts/groq/run.sh suite f1` (repeat for `f2`, `f3`), with `GROQ_API_KEY` set and `litellm --config scripts/groq/litellm.yaml` serving on `127.0.0.1:4000` for Claude Code. Codex needs `scripts/groq/make_codex_catalog.py` first. Pool with `scripts/v2/pool.py runs/groq-fair/f1 runs/groq-fair/f2 runs/groq-fair/f3`.

## Appendix: round `r1` (stock harnesses, 1 repeat)

`r1` ran every harness on defaults with no retries and Aider without its test loop. Superseded by the fair round above.

| Harness | Solved | Tokens / solve | Cache-discounted | Cached share |
|---|---:|---:|---:|---:|
| Aider | 11/12 | 4,062 | 3,371 | 23.6% |
| pi | 10/12 | 9,851 | 4,782 | 62.6% |
| spec-ai default template | 9/12 | 18,092 | 7,775 | 67.3% |
| spec-ai tuned | 12/12 | 41,536 | 14,022 | 77.5% |
| Claude Code | 8/12 | 42,825 | 19,843 | 69.1% |
| OpenCode | 9/12 | 81,320 | 22,747 | 81.2% |
| Codex | 0/12 | n/a | n/a | 95.1% |

In `r1`, Groq `tool_use_failed` rejections ended all 12 Codex runs, 4 of Claude Code's 4 failures and 3 of OpenCode's 3 failures.
