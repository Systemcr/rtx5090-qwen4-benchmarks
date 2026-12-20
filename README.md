# RTX 5090 & 3090 Local LLM Benchmarks — Qwen4 · Muse 1.5 · Qwen3.8

Interactive local inference benchmarks executed across **two systems**:

- **RTX 5090 (32 GB VRAM)** + AMD Ryzen 7 7700 (8-core) + 64 GB DDR5 — `llama.cpp b12973` (CUDA 13.5) with Flash Attention, `q8_0` KV cache, and built-in MTP speculative decoding (batches `A`–`H`, 19 Horse runs, all 18 `llama-bench` rows).
- **RTX 3090 (24 GB VRAM)** + 64 GB RAM — **Strata `0.1.77` / `v0.2.29`** for `Qwen4-35B-A3B GSQ-RCO` (`IQ3_S` batches `K`–`L`, `Q4_K_S` batches `T`–`U`, 4 Horse runs) and **`llama-server`** (up to **`b13494`**) for `Muse-Glimmer-1.5-30B` (batches `M`–`S`, `V`–`W`, 4 Horse runs, 4 Voxel Castle 3D HTMLs, 4 ThoroughBench Hermes HTMLs).

---

## 🌐 Live Interactive Dashboards (GitHub Pages)

- **Main Tabbed Viewer:** https://systemcr.github.io/rtx5090-qwen4-benchmarks/
- **🐎 Horse Frontier 3D Arena (27 runs, inline fullscreen modal):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/horse_frontier_arena.html
- **⚡ llama-bench (RTX 5090, 32K → 96K):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/llama_bench_report.html
- **📈 TradingAgents-Lab Benchmark (163 runs):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/tradingagents_5model_live_benchmark_report.html
- **🚀 RTX 5090 vs 3090 (Cleaned Speed & Quality):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/mtp_depth_benchmark.html
- **🧪 Muse 3090 Compare (M–S, Horse 3 sweeps, Voxel 2 sweeps):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/muse_3090_compare.html
- **📊 All Runs (Complete 163-run Archive):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/all_benchmarks.html
- **Raw Dataset:** [`dataset.json`](dataset.json) (163 pipeline runs, 27 Horse runs, 18 `llama-bench` rows, 13 unique models)

---

## Audit & Cleanup Notes

- **Hardware distinction:** Every chart, KPI, and table separates **`RTX 5090`** from **`RTX 3090`** via compact `[5090]` / `[3090]` badges and GPU filter chips.
- **Chart clarity vs. full archive:** `Qwen3.8 Q6_K_M` and `Qwen4 Q6_K_XL` are excluded from all charts to keep visual comparisons readable, while **every single row** remains preserved in all data tables and CSV exports. Default cross-model charts include only Muse's latest clean winner (**Batch Q**); all 5 Muse configs (`M`–`Q`) are compared side-by-side on **Muse 3090 Compare** and archived in **All Runs**.
- **Fullscreen fix:** Horse Arena and Muse 3090 Compare previews now open in an inline fullscreen modal (`requestFullscreen()` + `Open in New Tab ↗`), and the outer `index.html` iframe grants `allow-popups allow-popups-to-escape-sandbox`.
- **Live 3D artifacts:** Includes `horse_muse_glimmer_1_5_30b_{xhigh,high,medium,low}.html` (32K + DFlash tweak) and `voxel_muse_glimmer_1_5_30b_{xhigh,high,medium,low}.html` (64K max, all 4 passed `node --check`).

---

## Dataset Summary (`dataset.json`)

| Suite | Count | Hardware Breakdown |
| :--- | :---: | :--- |
| **TradingAgents-Lab pipeline** | **163 runs** | Batches `A`–`H` on RTX 5090 (124) · Batches `K`–`L`, `T`–`U` Strata on RTX 3090 (12) · Batches `M`–`S`, `V`–`W` Muse on RTX 3090 (27) |
| **Horse Frontier 3D Arena** | **27 runs** | 19 on RTX 5090 · 4 Strata IQ3_S + 4 Muse 1.5 30B on RTX 3090 |
| **Voxel Castle 3D (Muse)** | **4 live HTMLs** | `64K max` sweep on RTX 3090 (`32K` vs `64K` metrics in **Muse 3090 Compare**) |
| **`llama-bench` (32K / 64K / 96K)** | **18 rows** | RTX 5090 (`llama.cpp b12973`, no MTP, 3 reps) |

### Key Cross-GPU Takeaways (Clean `reasoning_effort=low`)

| System | Config | Avg Decode | Avg Wall | Avg Out Tok | Retries | Claims | Outcome |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RTX 5090** | `Qwen4 Q4_K_XL` (Batch `H`, Dec 7 MTP n=2) | **211.6 t/s** | 8.5 m | 95,584 | 3 | **0** | 1 Hold / 2 REVIEW |
| **RTX 3090** | `Qwen4 Strata IQ3_S` (Batch `L`, MTP-only 128K) | **249.6 t/s** | 9.3 m | 103,365 | 3 | **0** | 2 Hold / 1 REVIEW |
| **RTX 3090** | `Qwen4 Strata Q4_K_S` (Batch `T`, Option A 417c) | **230.4 t/s** | **7.6 m** | **77,406** | **1** | **0** | 1 Hold / 2 REVIEW |
| **RTX 3090** | `Qwen4 Strata Q4_K_S` (Batch `U`, post-update, Option A 417c) | 231.3 t/s | 7.6 m | 77,825 | 3 | **0** | 1 Hold / 2 REVIEW |
| **RTX 3090** | `Muse-Glimmer-1.5-30B` (Batch `V`, 384K ctx, unlimited, Option A 417c, `b13548` clean3) | **45.2 t/s** | 7.0 m | 31,522 | **0** | **0** | 2 Hold / 1 REVIEW |
| **RTX 3090** | `Muse-Glimmer-1.5-30B` (Batch `W`, 384K ctx, unlimited, Option A 417c, `b13548` rerun ★) | 43.5 t/s | **6.7 m** | **29,144** | **0** | **0** | 2 Hold / 1 REVIEW |

*(Open the live dashboards above for exact per-ticker metrics, interactive slicers, and CSV exports.)*
