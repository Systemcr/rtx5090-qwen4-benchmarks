# RTX 5090 Local LLM Benchmarks — Qwen4 vs. Qwen3.8 vs. Qwen3.6

Interactive local inference benchmarks executed on **NVIDIA GeForce RTX 5090 (32 GB VRAM)** + **AMD Ryzen 7 7700 (8-core)** + **64 GB DDR5** using upstream **`llama.cpp` `b12973` (CUDA 13.5)** with Flash Attention, `q8_0` KV cache, and built-in **MTP speculative decoding** (`--spec-type draft-mtp --spec-draft-n-max 3 --spec-draft-p-min 0.15`).

---

> **Start here: [All runs & settings](https://systemcr.github.io/rtx5090-qwen4-benchmarks/all_benchmarks.html)** compares all 70 TradingAgents-Lab pipeline runs (reasoning off, low, high and xhigh; 10 model files; 4 tickers; the same 8 models × GOOGL, ANT, NVDA at both low and off), the horse arena and llama-bench on one page, with the raw data in [`dataset.json`](dataset.json).
> It also corrects section 1 below: the stated sampling settings and `max_tokens=16384` were never applied in that batch (its profile's model name did not match, so llama-server defaults ran), Qwen3.8 ran at xhigh rather than high, the market data was only partly frozen, and the 0-100% quality score measured report length and keywords rather than accuracy.

## 🌐 Live Interactive Dashboards (GitHub Pages)
- **Landing Page:** https://systemcr.github.io/rtx5090-qwen4-benchmarks/
- **📊 All runs & settings (start here):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/all_benchmarks.html
- **📈 5-Model Live TradingAgents-Lab Benchmark (Chart.js):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/tradingagents_5model_live_benchmark_report.html
- **🐎 Horse Frontier Arena — 3D Galloping Horses (Three.js):** https://systemcr.github.io/rtx5090-qwen4-benchmarks/horse_frontier_arena.html

---

## 1. 5-Model Live `TradingAgents-Lab` Benchmark (`NA.TO`, `NVDA`, `ANT`)

**Methodology:** 100% live end-to-end financial multi-agent pipeline (`128K` context, `max_tokens=16384`, `temp=1.0`, `top_p=0.95`, `top_k=20`, `presence_penalty=0.0`, `repeat_penalty=1.0`, native Thinking Mode):
- 4 live Analysts (`Market`, `Sentiment`, `News`, `Fundamentals`) with multi-step tool calls
- `Deterministic Verification` + 3-Round Research Debate (6 turns) + `Research Manager` + `Trader`
- 3-Round Risk Debate (9 turns) + `Portfolio Manager` + `Decision Check`
- Frozen live market/news snapshot captured on Model 1 so all 5 models were judged on identical data
- **5-Pillar Quality Rubric (0–100%):** Factual Grounding (30%) · Report Completeness (25%) · Schema Compliance (20%) · Risk & Policy Discipline (15%) · Tool-Use Efficiency (10%)

| Model | Avg Quality % | `NA.TO` / `NVDA` / `ANT` | Total Wall Time (3 Tickers) | Avg Decode | Avg Prefill | Total Output Tokens | Schema Retries | Ungrounded `$` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Qwen4-35B-A3B UD-Q4_K_S`** | **94.7%** | 99.0% / 95.0% / 90.0% | **43.1 min** (2,587 s) | 178.1 t/s | 6,718.6 t/s | 436,407 | 3 | **0** |
| **`Qwen4-35B-A3B UD-Q6_K_XL`** | **93.0%** | 95.0% / 85.1%* / 99.0% | 110.2 min (6,613 s) | 99.3 t/s | 1,440.2 t/s | 495,794 | **2** | **0** |
| **`Qwen4-35B-A3B UD-Q5_K_XL`** | **91.7%** | 95.0% / 90.0% / 90.0% | **46.5 min** (2,790 s) | 171.9 t/s | 6,413.9 t/s | 453,644 | 5 | **0** |
| **`Qwen3.8-27B UD-Q6_K_M`** | **91.7%** | 90.0% / 90.0% / 95.0% | 108.8 min (6,531 s) | 104.8 t/s | 2,890.4 t/s | 647,302 | 5 | **0** |
| **`Qwen3.6-35B-A3B UD-Q5_K_S`** | 79.0% | 92.0% / 71.0% / 74.0% | **19.9 min** (1,195 s) | **276.9 t/s** | **8,443.7 t/s** | **307,527** | 6 | 4 |

*\*`Qwen4 UD-Q6_K_XL` spilled out of 32 GB VRAM at `128K` context on `NVDA` & `ANT` (dropping decode to 67–77 t/s), and its `Fundamentals Analyst` hit the 20-round tool cap on `NVDA` leaving `fundamentals_report` empty.*

### Key Findings
- **Best Speed/Quality Frontier on RTX 5090:** **`Qwen4-35B-A3B UD-Q4_K_S`** (94.7% avg quality, 43.1 min) and **`UD-Q5_K_XL`** (91.7% avg quality, 46.5 min) both stay 100% inside 32 GB VRAM at 128K context, score **0 ungrounded `$` flags** and **0 CJK glitches**, and run **2.34–2.52× faster** than dense `Qwen3.8-27B UD-Q6_K_M`.
- **Fastest Overall:** **`Qwen3.6-35B-A3B UD-Q5_K_S`** finished all 3 live tickers in **19.9 min** at **276.9 t/s**, with lighter synthesis depth and 4 rounded/ungrounded `$` target levels.

---

## 2. 🐎 Horse Frontier Arena — Procedural 3D Galloping Horse (Three.js)

**Prompt:** Build a low-poly 3D galloping horse procedurally from primitive Three.js geometry (zero external assets) with animated multi-jointed legs, body bob, head, tail, scrolling ground plane, lighting, shadows, and `OrbitControls` in a single self-contained HTML file (`max_tokens=16384`).

| Model | Wall Time | Generation Speed | Total Tokens | HTML Lines | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Qwen3.6-35B-A3B UD-Q5_K_S`** | **26.9 s** | **358.3 t/s** | 9,487 | **751** | ✅ Valid |
| **`Qwen4-35B-A3B UD-Q5_K_XL`** | **35.6 s** | **198.8 t/s** | **7,017** | 375 | ✅ Valid |
| **`Qwen4-35B-A3B UD-Q4_K_S`** | **40.4 s** | **202.6 t/s** | 8,082 | 294 | ✅ Valid |
| **`Qwen3.8-27B UD-Q6_K_M`** | 166.3 s | 98.7 t/s | 16,384 | 0 | ❌ Over-thought (`length`) |
