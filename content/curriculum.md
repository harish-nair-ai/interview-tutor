# 📚 The 4-Week Curriculum

**Cadence:** 4–5 hrs/day on weekdays (early-morning block + evening), 6–8 hrs on weekends.
**Split each day (roughly):** ~50% DSA · ~25% AI/ML · ~25% System Design (shifts toward System Design + Mocks in weeks 3–4).

Three parallel tracks run every week. You don't finish one before starting the next — you interleave.

> **Interleaving must happen WITHIN DSA, not just across tracks.** The recognition skill only grows when consecutive problems are *different, unlabeled* patterns forcing you to choose which applies. So: daily recognition sprint across all patterns, mixed solve blocks (today's pattern + a prior one), and **fully-mixed weekend batches**. Blocked practice (all-sliding-window today) makes "solve it cold" meaningless — the schedule already told you the answer. Every pattern is also taught **attempt-first** (a short cold go *before* the lesson) with a **contrast pair** (the pattern vs a look-alike that isn't it); hard acquisitions (2-D DP, graphs) start with **completion problems** (fill in the blanked state/transition).

| Track | Weight | Backbone |
|---|---|---|
| **A — DSA (pattern-based)** | Highest | NeetCode 150 + [pattern playbook](patterns/) (~19 patterns) |
| **B — AI/ML** | High | [Karpathy Zero→Hero](ml-concepts/) + [concept bank](ml-concepts/concept-bank.md) |
| **C — System Design** | Medium→High | [Alex Xu / Hello Interview](system-design/) + ML system design |

Legend: 🟢 solidify · 🟡 learn new · 🔴 stretch

> **⚠️ Scope discipline (this is what makes 4 weeks actually work).** You do **not** solve all 150. You schedule the **Core ~90** (4–5 highest-yield per pattern — see [problem-sets](problem-sets/neetcode-150.md)); the **Stretch ~60** are Week-4/maintenance material. Two non-negotiables from the vetting: **(1) DP starts at the end of Week 2 and runs continuously through Week 4** — it's the one topic that cannot be crammed, and shallow DP is the #1 Google-loop killer. **(2) Behavioral prep starts Week 2**, not Week 4 — stories need iterations.

---

## Week 1 — Foundations & Fast Patterns
*"Rebuild the reflexes. Get quick wins. Re-teach your hands to code."*

### DSA (Track A) — 6 patterns
| Pattern | Why first | Problems |
|---|---|---|
| 1. Arrays & Hashing / Frequency Counting | The bedrock; builds confidence fast | 9 (NC150 §1) |
| 2. Two Pointers | O(n²)→O(n) intuition | 5 (NC150 §2) |
| 3. Sliding Window | Most-loved interview pattern | 6 (NC150 §3) |
| 4. Stack / Monotonic Stack | Sets up later problems | 7 (NC150 §4) |
| 5. Binary Search / Modified BS | High-frequency, low-effort wins | 7 (NC150 §5) |
| 6. Prefix Sum | Appears everywhere as a sub-tool | 3 (curated) |

### AI/ML (Track B)
- **Karpathy Ep.1** — *The spelled-out intro to backprop / micrograd*. Build micrograd yourself.
- **Karpathy Ep.2** — *makemore Part 1 (bigram)*. Understand a language model as counting + as a 1-layer net.
- Concept bank: **derivatives & the chain rule**, what a gradient *is*, MLP forward/backward by hand.

### System Design (Track C)
- Read Alex Xu Vol.1 Ch.1–3 (scale from zero to millions, back-of-envelope estimation, framework).
- Hello Interview: **Delivery Framework** + **Core Concepts**.
- Learn the estimation toolkit: QPS, storage, bandwidth, latency numbers every engineer should know.

### Weekend 1
- Deep-work: finish any unfinished Week-1 patterns; **timed set** of 4 mixed easy/medium.
- Karpathy Ep.2 code-along end to end.
- First mini **mock**: 1 easy + 1 medium DSA, self-scored against the [rubric](mock-interviews/).

**Week 1 exit check:** Can you *recognize* which of the 6 patterns a fresh problem needs, in <60s? Can you explain backprop through a 2-layer net on paper?

---

## Week 2 — Core Structures & DL Depth
*"Trees, heaps, recursion. Start seeing the machine underneath the model."*

### DSA (Track A) — 5 patterns + start DP early
| Pattern | Core problems |
|---|---|
| 7. Linked List (incl. Fast & Slow, in-place reversal) | ~5 core (NC150 §6) |
| 8. Binary Tree Traversal (DFS recursion, BFS) | ~6 core (NC150 §7) |
| 9. Tries (Prefix Search) | 3 (NC150 §8) |
| 10. Heap / Priority Queue / Top-K | ~4 core (NC150 §9) |
| 11. Backtracking | ~5 core (NC150 §10) |
| **12. DP — 1-D (START HERE)** | Climbing Stairs · House Robber · Coin Change (begin the DP reflex NOW; continues every week) |

### AI/ML (Track B)
- **Karpathy Ep.3** — *makemore Part 2 (MLP)*: train/dev/test, hyperparameters, learning-rate tuning, over/underfitting.
- **Karpathy Ep.4** — *makemore Part 3*: BatchNorm, activations, gradients, initialization — *why* deep nets are finicky.
- Concept bank: **bias–variance**, **regularization (L1 vs L2, dropout)**, **evaluation metrics** (precision/recall/F1/AUC/PR), **loss functions**.

### System Design (Track C) — classic/distributed
- [`classic-system-design.md`](system-design/classic-system-design.md): **Rate Limiter**, **Consistent Hashing**, **Key-Value Store**, URL shortener.
- Building blocks: caching, load balancing, replication, sharding, CAP, SQL vs NoSQL. (Mandatory at Google L5+; the base everything abstracts from.)

### Behavioral (NEW — starts now)
- Draft **STAR stories 1–4** (rough) in wrap blocks — see [story-bank](behavioral/story-bank.md). Tutor critiques structure + pushes for quantified results.
- Begin **ML primitives**: implement logistic regression (batch GD) in numpy this weekend.

### Weekend 2
- Deep-work: trees + backtracking are the week's hardest — **fully-mixed timed batch of 6** (drawn across all patterns to date, unlabeled).
- Karpathy Ep.4 watch@speed; write a 1-paragraph BatchNorm explainer (teach-back).
- **🎤 First FULL coding mock (45 min, real conditions):** bare buffer, timed, **morphing problem** — the tutor mutates constraints mid-solve. Debrief against Rubric A. This surfaces pressure gaps early, on purpose.
- ML rapid-fire: 15 concepts from the bank.

**Week 2 exit check:** Recursion on trees feels automatic. 1-D DP reflex started (state → transition → base case). You can derive why L1 gives sparsity and L2 doesn't, out loud. Stories 1–4 drafted.

---

## Week 3 — Advanced DSA, Transformers & ML System Design
*"Graphs, DP, and the architecture that runs the world. This is the heavy week."*

### DSA (Track A) — graphs + DP (the two that can't be crammed)
| Pattern | Core problems |
|---|---|
| 13. Graphs — BFS/DFS, Matrix, Union-Find, Topo Sort | ~7 core (NC150 §11) |
| 14. Shortest Path (Dijkstra) + advanced graphs | ~3 core (NC150 §12) |
| 15. DP — finish 1-D + **2-D (the boss fight)** | ~5 core 1-D + ~5 core 2-D — *always state the state first* |

*(Intervals + Greedy moved to Week 4 — they're cheap patterns; graphs and 2-D DP are not, so they get the room. DP keeps running into Week 4.)*

### AI/ML (Track B) — the centerpiece
- **Karpathy Ep.6** — *Let's build GPT from scratch*: self-attention, multi-head, positional encoding, residual + layernorm. Build it.
- **Karpathy Ep.7/8** (tokenizer / GPT-2 reproduction) — skim for intuition.
- Concept bank: **attention math** (Q/K/V, scaled dot-product, why √d_k), **transformer block** anatomy, RNN/LSTM → why attention replaced them, **embeddings**.

### System Design (Track C) — ML + more classic cases
- Learn the **6-step ML System Design framework** (see [`framework.md`](system-design/framework.md)).
- ML cases: **Recommendation system** (YouTube/feed), **Spam/abuse detection**, **Fraud detection**.
- Classic cases (real, high-freq): **Chat/WhatsApp**, **News feed** (fan-out/celebrity), **Web crawler** — from [`classic-system-design.md`](system-design/classic-system-design.md).
- Hello Interview: *ML System Design in a Hurry* — delivery framework, deep-dives.

### Weekend 3
- Deep-work: DP is the boss fight — **one blocked batch of 6 DP** (mix 1-D/2-D, state-definition-first every time — the one week a blocked batch is right, to cement the schema) **+ one fully-mixed batch** so recognition keeps interleaving.
- Build GPT (Karpathy Ep.6) fully; write the attention derivation from memory.
- Behavioral: draft **STAR stories 5–8**; run your first **hypothetical drill** ("what would you do if…").
- **Mock:** 1 full ML system design (45 min, recommendation engine — target [gold-standard Q5](gold-standard-answers.md) depth) + 1 hard DSA + hypothetical.

**Week 3 exit check:** You can state a DP problem's *state, transition, base case* before coding. You can whiteboard scaled dot-product attention and a full transformer block.

---

## Week 4 — Integration & Pressure-Testing
*"Simulate the real thing. Find the cracks. Seal them."*

### DSA (Track A) — mixed & hard
- **Pattern-recognition drills:** tutor shows a problem, you name the pattern + approach in 60s (no coding). 20+ reps.
- **⭐ Combined-pattern problems (the real medium/hard bar):** work through [`company-questions/combined-pattern-problems.md`](company-questions/combined-pattern-problems.md) — real questions that fuse 2–3 patterns (LRU, Word Search II, Alien Dictionary, Trapping Rain Water, Min Window…). For each: name **every** pattern in play + the fusing insight *before* coding. Own **Tier 1 + the ★ design set**.
- **Real company questions:** the tutor pulls high-frequency, recent questions for your target from [`company-questions/`](company-questions/) (Google default; re-weight for OpenAI/Anthropic — they favor **design/implementation**, see [companies-overview](company-questions/companies-overview.md)).
- **Now-arriving patterns:** Intervals (6) · Greedy (8) · **Randomized & Design** (reservoir sampling, Fisher-Yates, weighted pick, Insert-Delete-GetRandom — Google favorites, see [playbook §19](patterns/pattern-playbook.md)).
- **Keep drilling 2-D DP** (it's been running since Week 2 — now push the hard ones: Edit Distance, Regex Matching, Burst Balloons).
- Remaining stretch NC150: **Math & Geometry (8)**, **Bit Manipulation (7)**.
- Re-solve 10 previously-hard problems cold (spaced repetition sweep).

### AI/ML (Track B) — SOTA + your edge
- **2026 edge (plays to your applied-LLM strength):** RAG architecture, fine-tuning (LoRA/PEFT), context-window & KV-cache, LLM inference optimization, **agentic workflows**, evaluation methodology.
- Implement an ML primitive in **pure Python** from scratch (logistic regression / k-means / attention) — a known Google ask.
- Full concept-bank retrieval sweep.

### System Design (Track C) — AI-infra (the frontier-lab bridge)
- ⭐ [`ai-infra-system-design.md`](system-design/ai-infra-system-design.md): **Batch inference API for a GPU cluster**, **LLM serving**, **Design the Claude chat service**, **distributed rate limiter**. These are the **OpenAI/Anthropic signature** — classic systems abstracted onto AI workloads. Bring the [scaling/serving math](ml-concepts/concept-bank.md).
- ML cases: **RAG/LLM-serving system**, **search ranking**, **ad CTR prediction**.
- Emphasis (2026): cost, latency, guardrails, monitoring, feedback loops, data/label pipelines.

### Full Mocks (the point of Week 4)
Run the full Google loop, spaced across the week:
1. Coding round 1 (2 problems, 45 min)
2. Coding round 2 (2 problems, 45 min)
3. **ML deep-dive** (concepts + implement-in-Python)
4. **ML system design** (45 min)
5. **Behavioral / Googliness** (see [`mock-interviews/`](mock-interviews/))

Debrief each against the rubric; feed weak spots back into the review queue.

**Week 4 exit check → interview-ready:** 🟢 on all ~18 patterns, ML concept bank fluent, 5+ ML-system-design cases delivered cleanly, 6+ mocks passed, behavioral stories (STAR) polished.

---

## After Week 4 — Maintenance mode
- 3–5 spaced-repetition problems/day + 1 mock every 2–3 days.
- Refresh the review queue; the tutor keeps you sharp until interviews land.
- Reuse this whole system for every other company — say "Tutor me" and it adapts.
