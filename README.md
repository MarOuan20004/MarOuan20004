# Marwane Hajjy

**AI Engineering student @ ENSIMAG Grenoble INP — M.Sc. in Artificial Intelligence, Université Grenoble Alpes**

I build GenAI systems I can measure: retrieval pipelines, LLM training and evaluation, and ML services with guardrails. Every project below ships with benchmarks, tests, and its limits stated plainly — including the results that went the wrong way.

📍 Grenoble, France · 🎓 Graduating 2027 · 🔍 **Seeking a 6-month GenAI & Agentic AI internship starting January/February 2027**

[LinkedIn](https://www.linkedin.com/in/marwane-hajjy-66972a202) · [GitHub](https://github.com/MarOuan20004)

---

## Selected work

### [TensorRAG-Engine](https://github.com/MarOuan20004/tensor-rag-engine) — Hybrid RAG microservice
Two-stage retrieval on CPU: Qdrant dense search + BM25 fused with RRF, ONNX INT8 cross-encoder reranking, FastAPI with SSE streaming, live web UI with citations and per-stage latency.

- **Real data, not just a demo corpus:** BEIR SciFact, 5,000 PubMed abstracts, 300 test queries — hybrid RRF **NDCG@10 0.7417**, hybrid DBSF **0.7470**
- **Negative result, disclosed:** adding the INT8 reranker *lowers* SciFact NDCG@10 to 0.6914 (−5.03 points). It's in the README, with the explanation, not hidden
- **Honest latency:** live Docker Qdrant TTFT **P50 936 ms / P95 1,045 ms** (INT8), −42.2% P95 vs FP32 — measured end-to-end, not in-memory
- Docker multi-stage, non-root, healthcheck · CI · demo screenshot + video in the repo

`Python` `FastAPI` `Qdrant` `ONNX` `BM25` `Docker`

### [Supply-Chain-Decision-Platform](https://github.com/MarOuan20004/supply-chain-decision-platform) — Forecasting + bounded decision agent
Multi-horizon demand forecasting with conformal calibration, anomaly detection, and a decision agent constrained by deterministic guardrails and human-in-the-loop approval.

- **Real demand data:** UCI Online Retail II — 30 SKUs, 739 days, 22,170 rows
- **CatBoost MASE 0.776 / 0.850 / 0.909** at 7 / 14 / 28-day horizons (below 1.0 = beats the naive baseline)
- Agent benchmark with abstention and HITL breakdown (auto-approved / pending human / abstained) — mock-LLM results are labelled as mock, next to their limits
- Scope & Limitations section up front: what's real, what's simulated, what hasn't run live yet

`Python` `CatBoost` `MLflow` `FastAPI` `Docker` `Guardrails`

### [NanoLLM-Eval-Lab](https://github.com/MarOuan20004/nanollm-eval-lab) — LLM from scratch + factuality evaluation
Decoder-only Transformer implemented in PyTorch (RoPE, RMSNorm, SwiGLU, KV cache), trained, ablated, and then used to evaluate whether LLMs cite honestly.

- **Trained from scratch** on TinyStories: 1.97M parameters, validation perplexity **1,068.81 → 17.68**, with sample generations
- **5-variant ablation:** RoPE confirmed (PPL 40.10 vs 58.05 sinusoidal); LayerNorm/GELU slightly ahead at this scale — reported as-is
- **KV-cache benchmark:** 19.71× speedup at sequence length 1024, with a Roofline explanation of why FLOPs and wall-clock diverge
- **QLoRA on GPU:** Qwen2.5-1.5B, 4-bit NF4, loss **1.9309 → 0.0633** in 80 steps on a Colab T4
- **Factuality eval:** citation F1, abstention and groundedness on live, mock and external query sets — weak numbers included, with causes

`PyTorch` `Transformers` `QLoRA` `PEFT` `KV Cache` `Evaluation`

### [Deca Compiler](https://github.com/MarOuan20004/deca-compiler) — Multi-pass Java compiler
ANTLR parsing, contextual verification, IMA code generation, register allocation, and a matrix extension. The systems project behind the ML ones.

`Java` `ANTLR` `Compilers`

**Also:** Epigenetic Clock Challenge (Codabench) — high-dimensional data (p ≫ n), PCA/PCR, Ridge/Lasso/ElasticNet, k-fold cross-validation.

---

## Research

**Summer Intern, HPC & Neural Surrogate Modeling · GIPSA-lab (CNRS)**

Voice production simulation: optimized a C++/Eigen/OpenMP biomechanical simulator and trained a PyTorch neural surrogate for speech motor-control research. Simulation runtime **89 s → 1.9 s**, enabling **5,000+ simulations** for machine-learning workflows.
*Write-up in progress.*

---

## How I work

- **Measure, then claim.** If a number is in a README, the JSON behind it is in the repo.
- **Publish the negative result.** A reranker that hurts, an abstention rate that's too low, a mock benchmark labelled mock.
- **AI accelerates, I decide.** AI helps me type and draft faster; design, verification and every claim are mine.

## Background

- **ENSIMAG, Grenoble INP** — final-year engineering student · **M.Sc. Artificial Intelligence, Université Grenoble Alpes**
- Preparatory Classes MPSI/MP, Morocco (2022–2024) — advanced mathematics and structured problem-solving
- Civic Service, Banque Alimentaire de l'Isère (2025–2026) — project coordination and logistics
- Languages: Arabic (native) · French (fluent) · English (fluent) · Spanish (basic)

## Stack

**GenAI / ML:** PyTorch · Transformers · PEFT/QLoRA · RAG · Qdrant · ONNX · scikit-learn · CatBoost
**Engineering:** Python · FastAPI · Docker · CI/CD · Java · C++ · SQL · Git

---

*Open to a 6-month GenAI & Agentic AI internship from January/February 2027 — [let's talk on LinkedIn](https://www.linkedin.com/in/marwane-hajjy-66972a202).*
