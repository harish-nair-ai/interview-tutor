# 🧠⚙️ AI-Infra System Design — the frontier-lab bridge

**This is the module that wins OpenAI/Anthropic loops.** Their system design is AI-flavored but tests **classic distributed systems abstracted onto AI workloads**. From real experiences: *"Design the Claude chat service," "Design a batch inference API for a GPU cluster."* The explicit signal they reward: **abstract the AI framing** — turn "batch inference on a GPU" into "batched processing on a constrained, expensive compute resource." Concurrency/multithreading recur across rounds.

Sits between [classic](classic-system-design.md) (the fundamentals) and [ML system design](framework.md#part-2--ml-system-design-framework-the-one-that-matters-for-you) (the modeling). Use the generic framework, but the deep-dives live in serving/queuing/GPU economics.

---

## The mindset shift (say this out loud in the interview)
- A **GPU is a constrained, expensive, high-throughput resource** → the problem becomes: maximize utilization, batch under latency constraints, queue fairly, degrade gracefully.
- **Inference ≠ stateless web request:** variable latency (output length), memory-bound decode, KV-cache state, cost per token is real money.
- Bring the [scaling/serving math](../ml-concepts/concept-bank.md) (KV-cache sizing, throughput vs batch, cost/1k req) — numeric reasoning is the senior marker.

---

## Core cases (drill these for the labs)

### 1. Batch Inference API for a GPU cluster ⭐ (Anthropic's most-reported)
- **Requirements:** accept many inference requests, run on limited GPUs, meet a latency SLA, maximize throughput/utilization, handle bursts.
- **Design:** API gateway → **request queue** (priority + fairness) → **batching scheduler** (form batches under a max-latency/max-batch-size constraint — the classic latency-vs-throughput knob) → GPU worker pool → result store → **async-to-sync mapping** (client polls or long-polls / webhook / streamed tokens).
- **Deep-dives they push:** dynamic/**continuous batching** (don't wait for a full batch; add sequences as others finish), **KV-cache memory caps batch size**, backpressure when the queue grows, autoscaling GPU workers (slow — warm pools), preemption/priority tiers, retries + idempotency, cost per request.
- **The abstraction move:** "this is batched processing on a constrained compute resource with a latency SLA" — state it explicitly.

### 2. LLM Serving / Inference System (real-time chat, e.g. Claude/ChatGPT) ⭐
- **Requirements:** low **time-to-first-token** + steady token stream, thousands of concurrent sessions, long contexts, high availability, cost control.
- **Design:** load balancer → session/routing service → model servers (vLLM/TGI-style) with **PagedAttention + continuous batching** → **streaming** tokens over SSE/WebSocket → **prompt/KV prefix caching** for shared system prompts → guardrails/safety filter in-path.
- **Deep-dives:** KV-cache management (paging, eviction), quantization (fp8/int8) for capacity, speculative decoding for latency, GQA/MLA, multi-region + GPU capacity planning, graceful degradation (shed load, shorter max-tokens), cost per 1k requests. See [gold-standard Q4](../gold-standard-answers.md).

### 3. Design the Claude/ChatGPT chat *service* (product layer) ⭐
- **Requirements:** conversations with history, streaming responses, multi-turn context, rate limits/quotas per user, safety, persistence, scale.
- **Design:** classic chat backbone (WebSocket/SSE, session store, conversation DB) **+** the LLM serving layer above + **distributed rate limiter** (per-user/token quotas) + context assembly (history + retrieval) + moderation pipeline + usage metering/billing.
- **Ties together:** classic chat design + AI serving + rate limiting — a favorite because it spans all three.

### 4. Distributed Rate Limiter for an API (token/quota aware) ⭐
- Same as [classic §2](classic-system-design.md) but with **token-budget** semantics (limit by tokens, not just requests), per-user/per-tier quotas, and fail-open vs fail-closed under load. Redis-backed atomic counters; sliding window.

### 5. Model / feature serving & the eval + safety platform
- **Serving:** model registry, versioning, canary/shadow rollout, A/B, monitoring/drift, feature store (online/offline parity).
- **Eval & safety platform:** the full regression-gated release pipeline + runtime guardrails + online measurement — this is [gold-standard Q6](../gold-standard-answers.md) (agent eval platform). Increasingly asked; "eval methodology is the new system design."

### 6. Web-scale crawl + indexing / RAG ingestion
- Crawler ([classic §7](classic-system-design.md)) → chunking → **embedding pipeline** (batch inference! reuse §1) → vector DB → retrieval + re-rank. Concurrency, dedup, freshness, cost of embedding at scale.

---

## Per-lab flavor (from real 2026 experiences)
- **Anthropic:** 50–55 min, open-ended ("Design the Claude chat service"); you scope it. Batch-inference-on-GPU is the signature. **Concurrency/multithreading across rounds.** Reliability + safety + cost tradeoffs. ⚠️ **The values/safety-culture round is where most candidates fail** — prep a genuine, non-performative stance on AI safety/alignment (see [behavioral](../behavioral/story-bank.md)).
- **OpenAI:** engineering-heavy — build scalable systems, handle changing requirements, debug fast, decide under pressure. Design/implementation-flavored coding too (Design SQL, Memory Allocator).
- **DeepMind / research-eng:** leans research + large-scale training/serving infra.

## 🎯 Practice protocol
Timed 45–55 min, out loud. Always: state the **abstraction** (constrained compute + latency SLA), bring the **numbers** (KV/throughput/cost), and volunteer **failure modes + cost + monitoring**. Own cases 1–4 cold; be conversant in 5–6.
