<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F97316,100:FACC15&height=7&section=header" width="100%"/>

# Building AI/ML systems across models, data, and software.

<p>
  I build across machine learning, backend systems, retrieval, and applied AI —
  connecting models with reliable data pipelines, APIs, deterministic guardrails,
  and real-world constraints.
</p>

</div>

---

## What I Build

My projects span the path from **models and data to complete AI/ML systems**:

<div align="center">

| **Models & Data** |  →  | **Inference & Retrieval** |  →  | **APIs & Services** |  →  | **Reliability** |  →  | **Systems** |
| :---------------: | :-: | :-----------------------: | :-: | :-----------------: | :-: | :-------------: | :-: | :---------: |

</div>

This includes recommendation platforms, event-driven AI systems, multimodal ML,
production RAG and document intelligence, large-scale vector retrieval, and embedded ML inference —
with **testing, validation, guardrails, failover, and resource constraints treated as first-class system concerns.**

<div align="center">

|       **5**      |    **849k+**   |     **100k**     |    **20 Hz**   |
| :--------------: | :------------: | :--------------: | :------------: |
| FastAPI services | rows processed | profiles indexed | edge inference |

</div>

---

## Selected Systems

<table>

<tr>

<td width="50%" valign="top">

### 🔷 [Atlas](https://github.com/ParminderSinghGithub/Atlas)

**Recommendation Systems · ML · Backend**

Recommendation platform built around **5 FastAPI services**, LightGBM LambdaRanker, Redis session intent, PostgreSQL preference profiles, and Dockerized services.

**191 automated tests** · **NDCG@10: 0.9992**

`FastAPI` `LightGBM` `Redis` `PostgreSQL` `Docker`

</td>

<td width="50%" valign="top">

### 💳 [PaymentFlow](https://github.com/ParminderSinghGithub/PaymentFlow)

**Event-Driven Systems · AI Agent · Reliability**

Checkout recovery platform ingesting Razorpay failure webhooks, pairing Gemini advisory triage over MCP with a deterministic **10-invariant guardrail engine**, transactional row locks, and controlled recovery actions.

**343 tests** · **61.71% recovery in 3,750 Monte Carlo draws (+29.98% uplift)**

`FastAPI` `Gemini` `MCP` `PostgreSQL` `Docker`

</td>

</tr>

<tr>

<td width="50%" valign="top">

### 🟠 [SpectralReader](https://github.com/ParminderSinghGithub/SpectralReader)

**Production RAG · Document Intelligence · Backend**

Document intelligence platform with scanned/searchable PDF detection, Tesseract OCR, FAISS dense retrieval, Cross-Encoder reranking, and Gemini QA with **3-tier HTTP 429 failover**.

**47 automated tests** · **3,239-line E2E validation framework**

`FastAPI` `FAISS` `Cross-Encoder` `Gemini` `Tesseract OCR`

</td>

<td width="50%" valign="top">

### 🟣 [Sentinel](https://github.com/ParminderSinghGithub/Sentinel)

**Multimodal ML · NLP · Inference**

Workforce risk intelligence system combining a **380-feature PyTorch MLP** with a DistilBERT classifier fine-tuned with LoRA through calibrated late fusion.

PySpark ETL processes **849,999 rows**; inference was profiled within a **512 MB container limit**.

**57 automated tests** · **86.60% holdout recall**

`PyTorch` `Transformers` `LoRA` `PySpark` `FastAPI`

</td>

</tr>

<tr>

<td colspan="2" width="100%" valign="top">

### 🔵 [Intelligent Candidate Discovery](https://github.com/ParminderSinghGithub/India-Runs-Intelligent-Candidate-Discovery)

**Large-Scale Retrieval · Ranking · Information Retrieval**

Candidate discovery engine indexing **100,000 profiles** using FAISS (`IndexFlatIP`) and 768-dimensional BGE embeddings, followed by calibrated multi-criteria ranking.

Includes a **25-step pre-flight health validator** enforcing vector and artifact invariants.

`FAISS` `BGE` `SentenceTransformers` `PyTorch` `Python`

</td>

</tr>

</table>

---

## Additional Systems & Applied Engineering

### 🟢 [NoteShield](https://github.com/ParminderSinghGithub/NoteShield)

**Computer Vision · Deep Learning · Explainability**

Dual-head MobileNetV2 system for Indian banknote denomination and authenticity recognition, featuring Grad-CAM decision heatmaps and classical CV feature alignment.

**99.10% denomination accuracy** · **100% counterfeit recall (70/70)**

`TensorFlow` `MobileNetV2` `OpenCV` `Grad-CAM` `Streamlit`

### 🚦 [FlowGuard](https://github.com/ParminderSinghGithub/FlowGuard)

**Intelligent Mobility · Geospatial Systems · Full-Stack**

Urban navigation and road hazard mitigation platform ingesting mobile accelerometer telemetry, performing rolling-median spike filtering, multi-device spatial hazard clustering, and risk-penalized graph routing.

`Django REST` `React` `Leaflet` `Celery` `Redis`

### 📈 [TariffFloat](https://github.com/ParminderSinghGithub/TariffFloat-V1)

**Tabular Machine Learning · Chained Economic Simulation**

Multi-stage chained regression pipeline using RandomForest and GradientBoosting to model tariff-to-volume-to-revenue transmission across 25 engineered interaction features with 5-fold cross-validation.

**R² = 0.9854** · **MAE = 0.0412**

`scikit-learn` `Gradient Boosting` `Feature Engineering` `Streamlit`

### 📦 [BalanceBoard](https://github.com/ParminderSinghGithub/Balance-Board)

**Node.js · Backend · REST APIs**

Server-side financial management application demonstrating structured REST API design, multi-container Docker Compose orchestration, PostgreSQL relational persistence, and JWT authentication.

`Node.js` `Express` `PostgreSQL` `Docker` `REST APIs`

---

## Open Source

### [sktime-mcp](https://github.com/sktime/sktime-mcp)

**3 merged pull requests**

Contributed fixes spanning validation, cross-platform portability, and MCP interface consistency.

|                           PR                          | Contribution                                                                                                                                                               |
| :---------------------------------------------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [#216](https://github.com/sktime/sktime-mcp/pull/216) | Fixed pipeline composition validation to reject invalid forecaster → forecaster chains while preserving valid transformer → forecaster compositions, with regression tests |
| [#225](https://github.com/sktime/sktime-mcp/pull/225) | Replaced hardcoded POSIX `/tmp` paths with `tempfile.gettempdir()` for cross-platform compatibility                                                                        |
| [#298](https://github.com/sktime/sktime-mcp/pull/298) | Migrated documentation and simulation examples from deprecated `search_estimators` to `list_estimators(query=...)`, superseding the initial PR #212                        |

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

## Technical Stack & Focus

<table>

<tr>

<td width="50%" valign="top">

### Machine Learning

PyTorch · scikit-learn · LightGBM · TensorFlow/Keras · Transformers · PEFT/LoRA · multimodal fusion · gradient boosting

</td>

<td width="50%" valign="top">

### Backend & Systems

FastAPI · PostgreSQL · Redis · async Python · REST APIs · Webhooks · event-driven systems · Docker · C++ · Node.js · Linux

</td>

</tr>

<tr>

<td width="50%" valign="top">

### Data & Retrieval

FAISS · PySpark · SentenceTransformers · Cross-Encoders · Pandas · NumPy · Parquet · vector search

</td>

<td width="50%" valign="top">

### AI Applications

Gemini API · Model Context Protocol (MCP) · RAG · AI agents · tool calling · deterministic guardrails · document intelligence · Tesseract OCR · computer vision

</td>

</tr>

</table>

---

## Recognition

<div align="center">

🏆 **NASA Space Apps Challenge 2025 — Global Nominee**

**[WeatherScope](https://github.com/ParminderSinghGithub/WeatherScope-CloudCommanders)** · Selected among **1,290+ Global Nominees from 11,500+ submissions & 93,000+ participants worldwide**

*Climatological risk platform querying NASA Earthdata Cloud with direct S3 access via `xarray`, backed by an asynchronous 8-second NASA POWER API fallback and a 3D Three.js interactive globe.*

&nbsp;

🎓 **GATE 2026**

**AIR 348 — Data Science & AI** · **AIR 2040 — Computer Science**

</div>

---

## Education

**Rajiv Gandhi Institute of Petroleum Technology**

Integrated Dual Degree (B.Tech + M.Tech) in Computer Science Engineering & Artificial Intelligence

**2022 – 2027**

---

<div align="center">

<sub>Building systems where models, data, and software come together.</sub>

</div>
