# spec-ai Wiki

Documentation, dogfooding logs, and experiments for [`geoffsee/spec-ai`](https://github.com/geoffsee/spec-ai).

## Experiments

- **[[Experiment Progression: v1.1.1 → v1.4.0|Experiment-Progression-v1.1.1-to-v1.4.0]]** — Side-by-side longitudinal summary of token efficiency, prompt-cache hit rates (`52.5% → 75.4%`), Neocortex calibration, snapshot compression (`12.1×`), and local embeddings across all releases.
- [[Experiment: v1.4.0 Neocortex + Local potion-base-2M & Graph Fix Benchmark|Experiment-v1.4.0-Neocortex-Potion-2M-Benchmark]] — Pre-release `v1.4.0` benchmark (#34–#37): zero-proxy `minishlab/potion-base-2M` local embeddings with Groq (`0.4–4.2 ms` debug), `0` DuckDB goal FK warnings, calibrated novelty (`1.00 → 0.395 → 0.315`), and `12.1×` smaller `zstd` cortex snapshots (`6.2 MB → 512 KB`).
- [[Experiment: v1.3.0 Neocortex & Graph Memory A/B Evaluation|Experiment-v1.3.0-Neocortex-And-Graph-Memory]] — Live evaluation of `spec-ai-neocortex` (`cortex_mode = "advise"`, SNN observation in `5.7–7.4 ms`, `.cortex.json` snapshot persistence across `session/resume`, late correction detection) + `graph_memory` on official immutable `v1.3.0`.
- [[Experiment: v1.3.0 ACP Cache-Checkpoint & Dedup Benchmark|Experiment-v1.3.0-ACP-Cache-Checkpoint-Benchmark]] — Pre-release combined RC benchmark for `v1.3.0` (#23–#27): prompt-cache hit rate jumped from 52.5% to **71.4%** (sustained **72.2%** on `session/resume`), `session/resume` uncached input/tool dropped **2.17×** further (`9,540 → 4,401`), and redundant `file_read` dedup fired 12 times live.
- [[Experiment: v1.2.0 ACP Optimization Benchmark|Experiment-v1.2.0-ACP-Optimization-Benchmark]] — Controlled A/B follow-up on immutable `v1.2.0` measuring exact Input / Output / Cached token splits via ACP `_meta.usage` and DuckDB persistence, prompt-cache hit rates (52.5%), `session/resume` compaction (3.25× fewer tokens/tool), and tool-loop reliability against the `v1.1.1` baseline.
- [[Experiment: v1.1.1 ACP Dogfood — Building acpspy|Experiment-v1.1.1-ACP-Dogfood-acpspy]] — Initial baseline validation of immutable `v1.1.1` (`spec-ai acp`, `spec-ai-otel-relay`, and `spec-ai-monitor`) driving Groq (`openai/gpt-oss-120b`) to build `acpspy`.
