# Experiment: `tinymind-rs` Routing Head & Knowledge Graph `GraphSalienceHead` (`v1.6-kg-v2`)

Evaluation of the two-layer `tinymind-rs` integration stacked on `v1.5.0`:
1. **Phase 1 ([PR #56](https://github.com/geoffsee/spec-ai/pull/56)):** Allocation-free online routing heads (`TinymindDense`, `TinymindPrototype`) inside `spec-ai-neocortex` (`route_head.rs`) — **`Tinymind wins routing: true`** (`78.93%` online prequential accuracy, `70% → 90%` across 50-prompt windows vs. `65.67%` logistic / `55.27%` SNN, `0.001 ms` per call).
2. **Phase 2 (`feat/kg-tinymind-salience`):** Canonical project-wide Knowledge Graph (`upsert_canonical_node`, zero-LLM `File`/`Symbol`/`ErrorCode`/`Command` extractor, `ToolResult → File` edges, zero-LLM `File → Symbol` declaration summaries) + online `GraphSalienceHead` (`tinymind::head::DenseHead<f32, 12, 2>`) persisted across ACP restarts in `.cortex.zst` (`ObserverSnapshot.graph_salience_state`), injecting 1 compact top-6 `[Repo Graph]` system message with live `cortex_novelty`.

---

## 1. Multi-Session A/B Summary (`v1.6-kg-v2`)

Controlled 3-arm, 3-session (6-turn) benchmark (`Arm A off` vs. `Arm B potion-2M` vs. `Arm C Granite R2`):

| Arm | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total (`in + out`) | Tool Fail % | Embed Med | SNN Healthy | Wall Time | `cargo test` / `clippy` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Arm A (`off`) | `782,940` | `1,824,768` | `70.0%` | `78,998` | `2,686,706` | `8.0%` | — | `0/6` | `284.0 s` | Fail (`0p`) / Fail |
| Arm B (`potion-2M`) | `1,150,767` | `2,869,248` | `71.4%` | `112,154` | `4,132,169` | `7.8%` | **`0.46 ms`** | **`6/6`** | `373.0 s` | Fail (`15p`) / Fail |
| **Arm C (`Granite R2`)** | **`673,502`** | **`1,801,984`** | **`72.8%`** | **`78,029`** | **`2,553,515`** | **`6.4%`** | `31.63 ms` | **`6/6`** | **`259.2 s`** | **Pass (`17p`) / Pass** |

- **Arm C (`Granite R2`)** dropped **`-35.9%` total tokens** (`3.98M → 2.55M`) and **`-24.8%` wall time** (`344.6s → 259.2s`) vs. the unrefined `v1.6-kg` pass, and was the **only arm in `v1.6-kg-v2` to pass both `cargo test` (`17 passed`) and `cargo clippy` (`0` warnings)**, beating Arm A (`off`) on every metric.
- **Arm B (`potion-2M`)** ran Session 1 cleanly (`297.8k` total tokens, `0` tool failures, `49.8s`) before hitting `max_turn_requests` edit/rg retry loops in S2/S3 (single-run LLM variance).

### Verified Persistence & `File → Symbol` Hubs
- **`.cortex.zst` persistence across S1 → S2 → S3:**
  - Arm B (`potion-2M`): `observations = 6`, `graph_salience_state.updates = 8`, learned `useful` weights `[0.812, 0.514, 0.415, 0.312, 0.358, 0.464, ...]`
  - Arm C (`Granite R2`): `observations = 6`, `graph_salience_state.updates = 5`, learned `useful` weights `[0.809, 0.510, 0.410, 0.308, 0.355, 0.460, ...]`
- **`project.db` canonical `File` hubs (`Arm C` sample):**

| Canonical `File` Hub | Touches | Lines | Extracted Public Declarations (`symbols`) |
|---|---:|---:|---|
| `src/policy.rs` | `56` | `175` | `enum Effect`, `struct Decision`, `struct Rule`, `enum PolicyError`, `struct PolicyEngine`, `fn new`, `fn from_dsl`, `fn evaluate`, `fn explain` |
| `src/lib.rs` | `52` | `101` | `fn evaluate_request`, `fn evaluate_batch` |
| `src/audit.rs` | `28` | `156` | `struct AuditEntry`, `struct AuditLog`, `fn new`, `fn log`, `fn entries`, `fn filter_by_effect`, `fn export_lines` |
| `src/parser.rs` | `23` | `96` | `struct Request`, `enum ParseError` |

---

## 2. Visual Progression & Event-Stream Charts (`v1.6-kg-v2` vs. `v1.5.0`)

### 1. Release Progression: Cache Hit Rate vs. Tool-Call Failure Rate
![Release Progression](images/v16-kg-v2/01_release_progression.png)

### 2. Cumulative Token Consumption Across 3 Sessions
![Cumulative Token Consumption](images/v16-kg-v2/02_cumulative_tokens.png)

### 3. Cumulative Wall Time Across 3 Sessions
![Cumulative Wall Time](images/v16-kg-v2/03_cumulative_wall_time.png)

### 4. Cold-Restart Recall (`v1.5.0` vs. `v1.6-kg-v2`) & Local Embedding Latency
![Cold Restart and Latency](images/v16-kg-v2/04_cold_restart_and_latency.png)

### 5. Neocortex Familiarity / Novelty Trace
![Neocortex Novelty Decay](images/v16-kg-v2/05_neocortex_novelty_decay.png)

### 6. Tool Reliability Deep Dive: `#43` Impact & Per-Tool Failure Breakdown
![Tool Failures and Issue 43](images/v16-kg-v2/06_tool_failures_and_issue43.png)

### 7. Per-Turn Prompt Caching & Uncached Tokens per Tool Call
![Per-Turn Cache and Efficiency](images/v16-kg-v2/07_per_turn_cache_and_efficiency.png)

### 8. Neocortex SNN Internal Telemetry (Firing Rate, Active Fraction, Latency)
![SNN Neocortex Internals](images/v16-kg-v2/08_snn_neocortex_internals.png)

### 9. Per-Call Embedding Latency Distributions & Snapshot Compression
![Embedding Distributions and Snapshots](images/v16-kg-v2/09_embedding_distributions_and_snapshots.png)

### 10. DuckDB Knowledge Graph Growth (`project.db`, `0` FK Warnings)
![Knowledge Graph Growth](images/v16-kg-v2/10_knowledge_graph_growth.png)

### 11. Per-Call Context Growth Curve (`model_usage`)
![Per-Call Context Curve](images/v16-kg-v2/11_per_call_context_curve.png)

### 12. Tool Transition Heatmap (`tool_log`)
![Tool Transition Analysis](images/v16-kg-v2/12_tool_transition_analysis.png)

### 13. Code Productivity & Estimated API Spend
![Code Productivity and Cost](images/v16-kg-v2/13_code_productivity_and_cost.png)

### 14. Local AI Wall-Time Overhead & Throughput
![Overhead and Throughput](images/v16-kg-v2/14_overhead_and_throughput.png)

---

## Conclusion

- **Verdict:** **Initial single-run validation (`n = 1` per arm); superseded by multi-run noise-floor and offline replay tests in `Experiment-v1.6-02`.**
- **Key Evidence:** `TinymindPrototype` reached `78.93%` online accuracy (`0.001 ms`), canonical `File → Symbol` KG extraction populated `37+` hubs / `444–592` edges with `0` DuckDB FK warnings, and `Arm C (Granite R2)` cut tokens `-35.9%` (`3.98M → 2.55M`) in this single-run pass.
- **Gaps Exposed:**
  1. Single-run (`n = 1`) benchmarks cannot separate real gains from the wide LLM variance band (`1.19M–4.76M` tokens).
  2. `TinymindPrototype` recorded **0 live fast-model calls** across all `model_usage` rows because the pre-loop `detect_task_type` gate never triggered on coding prompts.
  3. Online `GraphSalienceHead` updates lacked multi-turn / cross-project generalization checks.
- **Targeted Improvements:**
  1. Gate all future claims on `n ≥ 3` multi-run / paired evaluation rather than `n = 1` runs.
  2. Evaluate `GraphSalienceHead` via causal offline replay and 20-turn long-horizon A/B (`Experiment-v1.6-02`).
  3. Wire `TinymindPrototype` directly into the tool loop if fast-model routing is tested (`Experiment-v1.6-03`).
