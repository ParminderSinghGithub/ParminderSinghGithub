<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F97316,100:FACC15&height=7&section=header" width="100%"/>

# Engineering AI/ML systems, agentic workflows, and scalable backend services.

<p>
  Connecting machine learning, retrieval, and autonomous agents with reliable APIs, deterministic guardrails, and evaluation harnesses.
</p>

[LinkedIn](https://www.linkedin.com/in/parminder-singh-tech) · [Email](mailto:tech.singh.parminder@gmail.com)

</div>

- **AI/ML & Retrieval:** Two-stage ranking (`LightGBM`), multimodal fusion (`PyTorch` + `LoRA`), `FAISS`/`pgvector` + `CrossEncoder` RAG, and `PySpark` ETL.
- **Agents & Evals:** Stateful `LangGraph` + `MCP` workflows with deterministic guardrails, `HITL` checkpointing, `LangSmith` tracing, and `LLM-as-judge` harnesses.
- **Backend & Systems:** Async `FastAPI` and `Node.js` microservices, `PostgreSQL` row-level concurrency, `Redis`, `Docker`, `Kubernetes`, and `C++` edge inference.

---

## Selected Systems

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [AuditFlow](https://github.com/ParminderSinghGithub/AuditFlow)
Cyclic LangGraph compliance agent inspecting live web targets via Playwright + MCP against pgvector/FTS5 controls, with zero-hallucination guardrails and HITL `interrupt()` sign-off.

**46 tests** · **100% recall (18 evals, 5.0/5 faithfulness)** · [Live](https://auditflow-production-febcd3ad.up.railway.app)

`LangGraph` `pgvector` `Playwright` `MCP` `FastAPI`

</td>
<td width="50%" valign="top">

### 💳 [PaymentFlow](https://github.com/ParminderSinghGithub/PaymentFlow)
Event-driven payment recovery backend ingesting Razorpay webhooks (HMAC-SHA256), pairing Gemini triage over MCP with a 10-invariant guardrail engine and PostgreSQL row-level locks.

**343 tests** · **90.84% recovery (+29.98% uplift)** · [Live](https://paymentflow-recovery-agent.vercel.app/)

`FastAPI` `PostgreSQL` `Gemini` `MCP` `Docker`

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🔷 [Atlas](https://github.com/ParminderSinghGithub/Atlas)
Two-stage recommender across 5 FastAPI microservices combining LightGBM LambdaRank with real-time Redis session intent, PostgreSQL profiles, and Kubernetes deployment.

**191 tests** · **NDCG@10: 0.9992** · [Live](https://atlas-six-roan.vercel.app/)

`FastAPI` `LightGBM` `Redis` `PostgreSQL` `Kubernetes`

</td>
<td width="50%" valign="top">

### 🟠 [SpectralReader](https://github.com/ParminderSinghGithub/SpectralReader)
Document QA service auto-routing PDFs through native extraction or Tesseract OCR, FAISS + CrossEncoder two-stage RAG, and Gemini with 3-tier 429 failover.

**47 tests** · **113-call E2E benchmark** · [Live UI](https://parmindersinghgithub-spectralreader-appmain-4nyq8c.streamlit.app/)

`FastAPI` `FAISS` `CrossEncoder` `Tesseract OCR` `Gemini`

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🟣 [Sentinel](https://github.com/ParminderSinghGithub/Workforce-Risk-ML)
Multimodal risk pipeline fusing a 380-feature PyTorch MLP with a LoRA-tuned DistilBERT classifier on 849,999 rows processed via PySpark ETL and FastAPI inference.

**57 tests** · **86.60% holdout recall** · [Live](https://sentinel-workforce-risk-production.up.railway.app)

`PyTorch` `Transformers` `LoRA` `PySpark` `FastAPI`

</td>
<td width="50%" valign="top">

### 🔵 [Intelligent Candidate Discovery](https://github.com/ParminderSinghGithub/India-Runs-Intelligent-Candidate-Discovery)
Retrieval engine indexing 100,000 profiles in FAISS (`IndexFlatIP`) with 768-dim BGE embeddings and a 5-signal hybrid ranker (semantic + BM25).

**25-step pre-flight validator** · [Live](https://huggingface.co/spaces/ParminderzHuggingFace/redrob-ai-candidate-ranking)

`FAISS` `BGE` `BM25` `PyTorch` `Python`

</td>
</tr>
</table>

---

## Open Source

* **Open Source Contributor:** Merged PRs across AI/ML and developer-tooling repositories—including **[sktime-mcp](https://github.com/sktime/sktime-mcp)** ([#216](https://github.com/sktime/sktime-mcp/pull/216), [#225](https://github.com/sktime/sktime-mcp/pull/225), [#298](https://github.com/sktime/sktime-mcp/pull/298): pipeline validation, regression tests, cross-platform fixes) and **[GitNexus](https://github.com/abhigyanpatwari/GitNexus)** ([#4443](https://github.com/abhigyanpatwari/GitNexus/pull/4443)).

---

## Industry Experience

### Machine Learning Intern · Hypertangent Technologies — IIT Delhi

**May 2025 – Jul 2025 · Delhi, India**

* Trained and evaluated a **15-tree Random Forest activity classifier**, achieving **71.15% accuracy across 5 classes** on windowed IMU/barometer telemetry.
* Engineered a custom **Python → embedded C++ transpiler** converting scikit-learn decision trees for ESP32 execution.
* Implemented circular-buffer sliding-window feature extraction for sensor telemetry.
* Trained and evaluated **Isolation Forest anomaly screening** on windowed sensor data.
* Targeted **20 Hz real-time inference** on resource-constrained ESP32 hardware.

> The underlying implementation is private due to company requirements.

---

## Technical Stack

* **Languages:** Python · SQL · TypeScript · JavaScript · C++ · C · PL/pgSQL
* **Agentic AI & Evals:** LangGraph · LangChain · LangSmith · MCP · Gemini API · HITL Checkpointing · LLM-as-Judge Evals
* **ML, RAG & Data:** PyTorch · Transformers · PEFT/LoRA · LightGBM · scikit-learn · FAISS · pgvector · CrossEncoder · PySpark · Tesseract OCR
* **Backend & Infra:** FastAPI · Node.js · Express · React · Playwright · PostgreSQL · Redis · Docker · Kubernetes (AKS) · GitHub Actions · Pytest

---

## Recognition

* 🏆 **NASA Space Apps Challenge 2025 — Global Nominee** ([WeatherScope](https://github.com/ParminderSinghGithub/WeatherScope-CloudCommanders)): Selected among 1,290+ Global Nominees from 11,500+ submissions worldwide.
* 🏅 **UnvibeCode Engineering Challenge 2026 — Top 100 Merit Recognition:** Secured **Overall Rank 63** in Cohort 3 for technical investigation and open-source feedback.
* 🎓 **GATE 2026:** **AIR 348** (Data Science & AI) · **AIR 2040** (Computer Science).

---

## Education

**Rajiv Gandhi Institute of Petroleum Technology (RGIPT)**  
Integrated Dual Degree (B.Tech CSE + M.Tech AI) · **2022 – 2027**
