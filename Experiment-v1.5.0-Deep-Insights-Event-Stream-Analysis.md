# `spec-ai` Deep Insights: Mining the Raw `project.db` Event Stream & Generated Code (`v1.5.0`)

Beyond the per-turn summary tables, mining the raw DuckDB `model_usage` (`502` individual LLM calls), `tool_log` (`476` individual tool calls), and generated Rust `policygate` codebases reveals **why** `potion-base-2M` + Neocortex wins by such a wide margin.

---

## 1. Per-Request Context Curve: 94 Fewer LLM Round-Trips (-42%)

Plotting `prompt_tokens` for every individual LLM request shows that `Arm B (potion-2M)` does **not** just have slightly smaller prompts — it finishes the entire 3-session crate in **130 LLM calls** vs. **224 LLM calls** for `Arm A (off)` (**-42.0% fewer round-trips**).

![Per-Call Context Curve](images/11_per_call_context_curve.png)

---

## 2. Root Cause of the Savings: 65% Less `file_read → file_read` Thrashing

Mining `tool_log` transitions (`tool[i] → tool[i+1]`) explains *where* those 94 extra LLM calls went:
- Without cross-session memory, `Arm A (off)` got stuck in **`57` consecutive `file_read → file_read` loops** rediscovering repo layout and conventions after session restarts.
- `Arm B (potion-2M)` cut consecutive `file_read → file_read` loops to **`20`** (**-64.9%**), and `Arm C (Granite R2)` cut them to **`32`** (**-43.9%**).

![Tool Transition Analysis](images/12_tool_transition_analysis.png)

---

## 3. Code Yield & Real Dollar Cost: 2.5× More Passing Tests per Uncached Token

Measuring the actual generated Rust crates (`src/*.rs` + `tests/*.rs`):
- **`Arm B (potion-2M)`** produced the **largest and cleanest codebase** (`715` LOC across `5` files, `18` passing tests, `0` clippy warnings) while consuming the fewest tokens:
  - **`717` uncached tokens / Rust LOC** vs. `1,367` (`Arm A`) — **1.91× higher code yield**
  - **`28.5k` uncached tokens / passing test** vs. `71.7k` (`Arm A`) — **2.52× higher test yield**
- At frontier API pricing (`$3 / $0.30 / $15` per 1M uncached / cached / output), that translates to **`$2.63` vs. `$4.22`** per 3-session task (**-37.7% real spend**).

![Code Productivity and Cost](images/13_code_productivity_and_cost.png)

---

## 4. Overhead Reality Check: Local Embeddings + SNN = `< 0.04%` of Wall Time

Comparing total local compute time against end-to-end session wall time:
- **`Arm B (potion-2M)`:** `3.3 ms` total embeddings + `53.6 ms` total SNN = **`56.9 ms` out of `155.7 s`** (**`0.037%`** of wall time!) — paying `< 0.04%` overhead to save **36.4% wall time** and **42.5% tokens**.
- **`Arm C (Granite R2)`:** `97.1 ms` total embeddings + `50.1 ms` total SNN = **`147.2 ms` out of `217.6 s`** (**`0.068%`** of wall time).

![Overhead and Throughput](images/14_overhead_and_throughput.png)
