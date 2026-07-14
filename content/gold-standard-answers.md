# 🏅 Gold-Standard Reference Answers

Six genuinely hard, Google-caliber questions with model expert answers — vetted by a (simulated) Google hiring-committee reviewer. These are your **depth benchmarks**: your goal isn't to memorize them, it's to be able to *reconstruct the reasoning*. The tutor uses these to calibrate what a "strong hire" answer actually sounds like.

Read one, cover it, reproduce the reasoning out loud, then check. Each is a spaced-repetition card.

---

## Q1 — DSA: Shortest subarray with sum ≥ K, **negatives allowed** (LeetCode 862)
*"Integer array (values may be negative) and K. Return the length of the shortest contiguous subarray with sum ≥ K, or −1."*

**The trap:** it screams sliding window ("shortest contiguous subarray satisfying a condition"). But the **shrink template is unsound with negatives** — extending the window doesn't monotonically increase the sum, so shrinking `left` when the condition is met can throw away the true optimum. *Stating this failure is the main scored insight.*

**Correct approach — monotonic deque over prefix sums:** Build prefix sums `P[0..n]`. Want min `j − i` with `P[j] − P[i] ≥ K`. Maintain a deque of indices with **strictly increasing P values**. For each `j`:
1. While `P[j] − P[deque.front] ≥ K`: record `j − front`, **pop front** (front can't give a shorter answer for any later `j`).
2. While `P[deque.back] ≥ P[j]`: **pop back** (back is dominated — `j` is later *and* has smaller-or-equal prefix, so a strictly better left endpoint for all future `j`).
3. Push `j`.

Each index enters/leaves once → **O(n) time, O(n) space**. The hire-bar articulation is the **two dominance arguments** (why each pop is safe), not the code. Follow-up: "all positive?" → collapses to plain sliding window; explain *why* positivity restores monotonicity.

---

## Q2 — DSA: Bus Routes (LeetCode 815)
*"routes[i] = stops bus i cycles through. Minimum number of buses to get from stop S to T?"*

**The scored skill is graph modeling.** You minimize *buses boarded*, so **BFS nodes must be routes, not stops** — an edge between two routes that share a stop. Modeling on stops makes BFS count stops traveled — wrong metric.

**Approach:** Build `stop → [routes]` (hash map). BFS from all routes containing S at level 1. Expanding a route = visit all its stops, enqueue every unvisited route through those stops. Mark **both routes and stops visited** (stops → each stop's route list scanned once; without this, complexity degrades). Answer = level when a dequeued route contains T. Handle `S == T → 0`. **O(Σ route lengths)** time/space. Follow-ups: millions of routes → the O(R²) route-route matrix is the *wrong* call; stop-indexed expansion keeps it linear. Bidirectional BFS for large graphs.

---

## Q3 — ML deep-dive: Derive the softmax + cross-entropy gradient; explain the fusion and numerical stability

Logits `z`, `p = softmax(z)`, true class `y`, `L = −log p_y`.
- Softmax Jacobian: `∂p_y/∂z_i = p_y(δ_iy − p_i)`.
- Chain rule: `∂L/∂z_i = −(1/p_y)·p_y(δ_iy − p_i) = p_i − δ_iy` → **∇_z L = p − y** (one-hot y).

**Three consequences to state:**
1. Gradient is bounded in [−1, 1] and **largest exactly when the model is confidently wrong**. Contrast **MSE-on-softmax**: its gradient keeps the σ′ Jacobian factor and **vanishes** in the confidently-wrong regime — the rigorous version of "CE has better gradients." (This replaces the hand-wavy "calibrated with softmax.")
2. It's why frameworks **fuse** softmax+CE into one op — the fused backward is trivially stable.
3. Forward stability needs **log-sum-exp**: `log p_y = z_y − m − log Σ exp(z_i − m)`, `m = max(z)`. Naive `log(softmax(z))` overflows `exp` for large logits and gives `log(0) = −inf` for small ones.

**Follow-ups a strong candidate handles:** label smoothing → target `q = (1−ε)y + ε/K`, gradient `p − q` (prevents logit divergence, better calibration); binary case → `σ(z) − y`; at scale, z-loss / logit-norm penalties keep softmax from saturating in bf16.

---

## Q4 — ML deep-dive: KV-cache sizing; why decode is memory-bound
*"Serve a Llama-70B-class model (80 layers, GQA with 8 KV heads, head_dim 128), fp16, batch 32, context 8k. Size the KV cache. Why does it dominate? Remedies?"*

- Per token per layer: `2 (K,V) × 8 heads × 128 × 2 bytes = 4 KB`. × 80 layers = **320 KB/token**.
- × 8192 tokens ≈ **2.6 GB/sequence** → × 32 ≈ **~84 GB for the batch** — more than an H100's 80 GB, *before* the ~140 GB of fp16 weights.

**Depth markers:**
1. Without GQA (64 full KV heads) it'd be **8× larger (~670 GB)** — GQA exists precisely for this.
2. Decode is **memory-bandwidth-bound, not FLOP-bound**: each generated token reads all weights + the whole KV cache → arithmetic intensity ~1 FLOP/byte. Batching amortizes weight reads but KV reads grow linearly with batch → **KV memory caps batch size, batch size caps throughput.**

**Remedy toolbox (each with mechanism):** GQA/MQA (fewer KV heads), MLA (low-rank latent KV, DeepSeek-style), KV quantization (fp8/int8), **PagedAttention** (block-allocated KV kills fragmentation → higher effective batch), prefix/prompt caching (shared system-prompt KV), sliding-window/hybrid attention (bounded KV), speculative decoding (attacks per-token weight-read cost). Pick by bottleneck: capacity → quantize/MLA; fragmentation → paging; latency → speculative.

---

## Q5 — ML system design: Candidate generation for YouTube-scale recommendations
*"100M+ items, hundreds of millions of users; design the retrieval stage."*

**Frame:** goal (long-term satisfied watch time) → retrieval objective: from ~100M items return ~1–5k candidates with high recall of what the ranker would surface; latency ~10s of ms. Multi-source retrieval (two-tower + subscriptions + trending + co-occurrence), union → ranker.

**Model:** two-tower — user tower (watch history, context) + item tower (id embedding **+ content features = your cold-start answer**), dot product predicts engagement.

**The L5 depth is in training:** softmax over the corpus, approximated with **in-batch negatives** — but those are sampled ∝ popularity, punishing popular items → correct with **log-Q correction** (subtract `log Q(item)` from the logit). Handle **position bias**: train with position as a feature, serve it fixed.

**Serving:** item embeddings → ANN index (ScaNN/HNSW); user embedding computed online; index rebuilt/incrementally updated for freshness; **log features at serving time** to kill training-serving skew.

**Eval:** offline recall@k vs next-watch (**time-split, never random-split** behavioral logs); online A/B on watch time + guardrails (dissatisfaction, diversity).

**Feedback loops:** model trains only on what it exposed → exploration slice + log propensities; watch popularity feedback (log-Q helps). Close with the funnel: retrieval = recall, ranking = calibrated engagement, re-rank = diversity/freshness/policy — different objective per stage is the point.

---

## Q6 — ML system design: Evaluation & safety platform for a fleet of LLM agents
*"Agents take real actions (refunds, order changes, emails). Design the system to ship model/prompt changes safely and know the agents work."* **(Most likely case for your profile — the interviewer will steer to your claimed expertise.)**

**Frame:** the deliverable is a **regression-gated release pipeline + runtime safety + online measurement** — "eval methodology is the system." North-star: task success rate at acceptable cost + intervention rate.

**Data layer:** structured **trajectory logging** — every step (model call, tool call, args, result, tokens, latency, cost) with a trace ID. This schema is the foundation.

**Offline eval:** golden task suite replayed in a **sandboxed record/replay environment** (tool calls mocked from fixtures — you can't eval refund agents in prod). Two grading layers: **outcome-level** deterministic checkers where possible (refund amount correct? state converged?) + **step-level LLM-judge rubric** (unnecessary steps, hallucinated args, policy violations). **The judge is a measured component:** calibrate vs a refreshed human-labeled sample, track judge–human agreement (Cohen's κ), re-calibrate on drift — an uncalibrated judge silently corrupts every decision.

**Release gating:** any prompt/model/tool change runs the suite in CI; ship requires no regression on success/cost/latency + safety-critical subsets at 100%.

**Rollout:** shadow mode (actions suppressed, graded vs incumbent) → canary % with auto-rollback on intervention-rate/spend anomalies.

**Runtime guardrails:** least-privilege tool permissions per task type, human-approval gates on irreversible/high-value actions, prompt-injection screening on retrieved/user content, hard spend + step-count budgets per episode.

**Online:** task success, human-handoff rate, cost per resolved task, p95 latency, query-distribution drift; and the **flywheel** — cluster production failures → promote to new golden tasks, so the suite grows where the agent fails.

**Tradeoffs to volunteer:** deterministic checkers cheap/trustworthy but partial coverage; LLM judges scale but need calibration; shadow mode doubles inference — sample it.
