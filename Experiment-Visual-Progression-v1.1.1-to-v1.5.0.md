# `spec-ai` Complete Visual Experiment Gallery (`v1.1.1` → `v1.5.0`)

All 10 charts generated directly from the `v1.4.0` and `v1.5.0` benchmark JSONs, `acp.stderr.log` SNN traces, and DuckDB `project.db` knowledge graphs.

---

## 1. Release Progression: Cache Hit Rate vs. Tool-Call Failure Rate
![Release Progression](images/01_release_progression.png)

## 2. Multi-Session Token Consumption (`v1.5.0`)
![Cumulative Token Consumption](images/02_cumulative_tokens_v150.png)

| Arm | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total (`in + out`) | Tool Fail % | Embed Med | Wall Time | `test` / `clippy` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Arm A (`off`) | `788,958` | `2,100,224` | `72.7%` | `81,766` | `2,970,948` | `7.9%` | — | `244.7 s` | Pass / Fail |
| Arm B (`potion-2M`) | **`512,667` (-35.0%)** | `1,145,600` | `69.1%` | **`50,008`** | **`1,708,275` (-42.5%)** | `6.5%` | **`0.34 ms`** | **`155.7 s` (-36.4%)** | **Pass / Pass** |
| Arm C (`Granite R2`) | `598,230` (-24.2%) | `1,313,024` | `68.7%` | `55,809` | `1,967,063` (-33.8%) | **`5.8%`** | `14.08 ms` | `217.6 s` (-11.1%) | **Pass / Pass** |

## 3. Cumulative Wall Time Across 3 Sessions (`v1.5.0`)
![Cumulative Wall Time](images/03_cumulative_wall_time_v150.png)

## 4. Cold-Restart Recall (`v1.4.0` vs. `v1.5.0`) & Local Embedding Latency
![Cold Restart and Latency](images/04_cold_restart_and_latency.png)

## 5. Neocortex Familiarity / Novelty Trace (`v1.5.0`)
![Neocortex Novelty Decay](images/05_neocortex_novelty_decay.png)

## 6. Tool Reliability Deep Dive: `#43` Impact & Per-Tool Failure Breakdown
![Tool Failures and Issue 43](images/06_tool_failures_and_issue43.png)

## 7. Per-Turn Prompt Caching & Uncached Tokens per Tool Call (`v1.5.0`)
![Per-Turn Cache and Efficiency](images/07_per_turn_cache_and_efficiency.png)

## 8. Neocortex SNN Internal Telemetry (Firing Rate, Active Fraction, Latency)
![SNN Neocortex Internals](images/08_snn_neocortex_internals.png)

## 9. Per-Call Embedding Latency Distributions & Snapshot Compression
![Embedding Distributions and Snapshots](images/09_embedding_distributions_and_snapshots.png)

## 10. DuckDB Knowledge Graph Growth (`project.db`, `0` FK Warnings)
![Knowledge Graph Growth](images/10_knowledge_graph_growth.png)

---

**See also:** [[Deep Insights: v1.5.0 Raw Event Stream & Code Yield Analysis|Experiment-v1.5.0-Deep-Insights-Event-Stream-Analysis]] (per-request context curves, tool-loop transition heatmaps, code yield / estimated dollar cost, and local AI overhead).
