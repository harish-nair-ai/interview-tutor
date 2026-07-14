# 🏗️ System Design — Frameworks & Cases

**Real loops for your roles test THREE system-design competencies — not just ML.** This file is the method hub; the deep case libraries are split across three modules:

| Module | When it's tested | File |
|---|---|---|
| **Classic / distributed systems** | Google **L5+ mandatory**; the fundamentals everything builds on | [`classic-system-design.md`](classic-system-design.md) |
| **AI-infra systems** (GPU batch inference, LLM serving, Claude chat, distributed rate limiter) | **OpenAI/Anthropic signature** — classic systems abstracted onto AI workloads | [`ai-infra-system-design.md`](ai-infra-system-design.md) |
| **ML system design** (recs, spam, RAG, ranking) | Google AI/ML loop core; the modeling angle | Part 2 below |

> Don't over-index on ML design alone — that was the original gap. At senior levels and at the labs, classic + AI-infra are just as likely. **2026 rule across all three: cost, monitoring, and failure modes are explicit scoring criteria.**

Backbones: Alex Xu / ByteByteGo · Hello Interview (Delivery Framework + ML in a Hurry) · Chip Huyen *Designing ML Systems*.

---

## Part 1 — Generic System Design Framework (45 min)

| Phase | Time | Do |
|---|---|---|
| **1. Requirements** | ~5 min | Clarify **functional** (features) + **non-functional** (scale, latency, availability, consistency). Ask, don't assume. |
| **2. Estimation** | ~5 min | Back-of-envelope: DAU → QPS (peak = ~2–3× avg), storage/day, bandwidth. Know your latency numbers. |
| **3. High-level design** | ~10 min | Draw the boxes: clients → LB → API/services → DB/cache → queue. Define the API. |
| **4. Deep dive** | ~15 min | Zoom into 1–2 components the interviewer cares about. Discuss data model, sharding, caching, replication. |
| **5. Bottlenecks & tradeoffs** | ~5 min | Single points of failure, scaling limits, consistency vs availability (CAP), what you'd do next. |

**Core building blocks to own:** load balancing · caching (where/what/eviction, cache invalidation) · DB (SQL vs NoSQL, indexing, sharding, replication) · CAP theorem · consistent hashing · message queues (Kafka) · CDN · rate limiting.

**Estimation numbers to memorize:** L1 ~1ns · RAM ~100ns · SSD ~100µs · network round trip within DC ~0.5ms · disk seek ~10ms · cross-continent ~150ms. 1 day ≈ 86.4k sec. 1M writes/day ≈ ~12/sec avg.

**Practice cases:** Rate Limiter · URL Shortener · Key-Value Store · News Feed · Chat (WhatsApp) · YouTube · Web Crawler · Consistent Hashing.

---

## Part 2 — ML System Design Framework (the one that matters for you)

A **6-step** framework. In a 45-min round: ~5 min framing, ~5–7 min per step, ~5 min tradeoffs.

### Step 0 — Clarify & frame (5 min)
- **Business objective** → **ML objective.** E.g., "increase watch time" → "predict P(click & watch >30s)."
- Clarify scale, latency budget (online vs batch), constraints. Is ML even the right tool?

### Step 1 — Problem framing
- Frame as classification / regression / ranking / retrieval / generation.
- Define **inputs, outputs, and the label.** How do you *get* labels? (explicit, implicit, human).

### Step 2 — Data & features
- Data sources, volume, labeling strategy, class imbalance.
- **Feature engineering:** user / item / context features; embeddings; handling missing/sparse; feature store; training-serving skew.

### Step 3 — Model
- Baseline first (logistic regression / GBDT) → then deep. Justify complexity.
- Architecture choice + why. For your role: two-tower retrieval, wide&deep, transformers, LLM+RAG.
- Loss function tied to the objective.

### Step 4 — Training & evaluation
- **Offline metrics** (AUC, precision@k, NDCG, MAP) — pick metrics that match the objective.
- **Online metrics** (CTR, watch time, revenue) + **A/B testing.**
- Train/val/test splits (time-based to avoid leakage), retraining cadence.
- *2026 emphasis: "evaluation methodology is the new system design."* Spend real time here.

### Step 5 — Deployment & serving
- Batch vs online (real-time) inference; latency budget; model serving; **candidate generation → ranking → re-ranking** funnel.
- Scaling, caching, cost. For LLMs: KV-cache, batching, quantization.
- **GPU capacity math (do this out loud for any LLM-serving case):** tokens/sec throughput, **KV-cache memory vs batch size** (see [concept bank Cluster 5b](../ml-concepts/concept-bank.md) + [gold-standard Q4](../gold-standard-answers.md)), how KV memory caps batch which caps throughput, and **cost per 1k requests**. This numeric reasoning is the L5 marker.

### Step 6 — Monitoring & feedback
- **Data/model drift**, performance decay, **feedback loops** (and their dangers — e.g., popularity bias reinforcing itself).
- Guardrails, fairness, logging, alerting, retraining triggers.

> **Mnemonic:** **F-D-M-T-D-M** — *Frame (Steps 0–1: business→ML objective + problem type) · Data · Model · Train/eval · Deploy · Monitor.* (Framing = one combined move; the other five are the pipeline.)

---

## ML System Design cases to drill (Week 3–4)

| Case | Key challenges to nail |
|---|---|
| ⭐ **Recommendation system** (YouTube/feed) | Candidate gen (two-tower) → ranking; implicit feedback; cold start (content features in item tower); watch-time objective; feedback loops. **Two-tower training depth (the L5 marker):** in-batch negatives, **log-Q correction** for popularity sampling bias, position-bias handling. Full answer: [gold-standard Q5](../gold-standard-answers.md). |
| ⭐⭐ **LLM agent / copilot platform** (your most likely case) | Given your profile, interviewers steer here. Regression-gated release pipeline + runtime safety + online eval; trajectory logging; sandboxed record/replay eval; deterministic checkers + calibrated LLM-judge; shadow→canary rollout; guardrails; GPU capacity math. Full answer: [gold-standard Q6](../gold-standard-answers.md). |
| ⭐ **Spam / abuse detection** | Class imbalance; adversarial drift; precision/recall tradeoff; fast retraining. |
| **Fraud detection** | Extreme imbalance; low latency; cost-sensitive; explainability. |
| ⭐ **RAG / LLM-serving system** | Chunking/embeddings/vector DB; retrieval quality; latency + cost; hallucination guardrails; eval. |
| **Search / learning-to-rank** | NDCG; query understanding; multi-stage ranking. |
| **Ad CTR prediction** | Calibration; feature crosses; real-time serving at massive QPS. |

For each case, do a full timed pass out loud, then debrief against the [mock rubric](../mock-interviews/rubrics.md).
