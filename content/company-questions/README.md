# 🎯 Real Company Questions — the "apply it for real" vertical

Patterns and canonical problems build the skill. **This vertical proves it against what companies actually ask.** The coaching loop becomes three moves:

> **1. Learn the pattern** (intuition + trigger) → **2. Solve the clean canonical problem** (teaches the mechanic) → **3. Apply it to a REAL, company-tagged question** pulled from live frequency data.

That third move is the difference between "I know sliding window" and "I recognized this *actual Google question* as sliding window in 30 seconds."

---

## 📂 What's here (real data, pulled locally)

`google/` — actual Google-tagged LeetCode questions with **frequency % and difficulty**, bucketed by recency:
| File | Contents |
|---|---|
| `thirty-days.csv` | ~125 questions asked at Google in the **last 30 days** (hottest signal) |
| `three-months.csv` | ~418 questions, last 3 months |
| `six-months.csv` | ~751 questions, last 6 months (253 Easy · 381 Medium · 116 Hard) |

Columns: `ID, URL, Title, Difficulty, Acceptance %, Frequency %`. Sorted work happens live (the tutor filters by frequency).

**Source:** [snehasishroy/leetcode-companywise-interview-questions](https://github.com/snehasishroy/leetcode-companywise-interview-questions) — snapshot **24 May 2026**. To refresh or add another company, re-run the pull (see bottom).

---

## 🔥 Google — hottest right now (last 30 days, top by frequency)

Real pull, tagged to their pattern so you see the mapping:

| Real Google question | Pattern (from [playbook](../patterns/pattern-playbook.md)) | Diff |
|---|---|---|
| Two Sum | Arrays & Hashing | Easy |
| Longest Substring Without Repeating | Sliding Window | Med |
| 3Sum | Two Pointers | Med |
| Merge Intervals | Intervals | Med |
| Meeting Rooms II | Intervals / Heap | Med |
| Longest Consecutive Sequence | Arrays & Hashing | Med |
| Best Time to Buy and Sell Stock | Sliding Window (scan) | Easy |
| Add Two Numbers | Linked List | Med |
| Spiral Matrix | Matrix / Simulation | Med |
| Koko Eating Bananas | Binary Search on answer | Med |
| Jump Game | Greedy | Med |
| Minimum Falling Path Sum | DP (2-D) | Med |
| Rotate List | Linked List | Med |

The pattern set you're already learning **is** the Google set — this is confirmation, not a new syllabus. Every hot question maps to a Core-90 pattern.

---

## 🤖 ML / AI interview questions (real, company-drawn)

For the AI/ML and system-design tracks, these repos carry real, current questions (not just DSA):

| Repo | What it gives you |
|---|---|
| [alirezadir/Machine-Learning-Interviews](https://github.com/alirezadir/Machine-Learning-Interviews) | 6 chapters (ML coding, ML fundamentals, ML system design, **Agentic AI — new 2026**, behavioral), drawn from real FAANG loops (author has Meta/Google/Amazon/Apple offers). Covers LLM internals (KV cache, GQA, RoPE, MoE), post-training (SFT/DPO/GRPO), PEFT, RAG/agents/guardrails/eval. |
| [shafaypro/CrackingMachineLearningInterview](https://github.com/shafaypro/CrackingMachineLearningInterview) | `interview_questions_2026.md` — deep-dive Q&A on agents, RAG, LLM scaling, production AI, asked by tech giants. |
| [girijesh-ai/ai-interview-codex](https://github.com/girijesh-ai/ai-interview-codex) | ML coding + system design + LLM/GenAI + DSA, algorithms from scratch, MLOps, 2026 standards. |
| [amitshekhariitbhu/machine-learning-interview-questions](https://github.com/amitshekhariitbhu/machine-learning-interview-questions) | Cheat-sheet Q&A + ML system design cases (YouTube recs, harmful-content detection). |

These cross-check and extend your [concept bank](../ml-concepts/concept-bank.md) and [system-design framework](../system-design/framework.md) with real phrasing.

---

## 🧭 How the tutor uses this vertical

When you drill a pattern, after the canonical problem the tutor:
1. Opens `company-questions/google/*.csv`, filters to that pattern's questions, **sorts by frequency**, and picks a **real, recent, high-frequency Google question**.
2. Has you **recognize the pattern in the raw question** (no hint that it's "sliding window" — that's the skill).
3. Grades your solve, then notes the frequency/recency so you know how much it matters.

For ML/system-design, the tutor pulls a real question from the ML repos and runs it through the framework.

**Priority rule:** last-30-days > 3-months > 6-months. High-frequency + recent = drill first.

---

## 🔀 Pattern × Company cross (segregated both ways)

The raw CSVs are per-company but not pattern-tagged. `by-pattern.sh` crosses them with `pattern-map.tsv` (slug → pattern, ~275 core problems) to produce **`<company>/by-pattern.md`** — that company's real questions **grouped by pattern, sorted by frequency**. So you get both axes: "OpenAI's questions" *and* "Google's graph questions."

```bash
cd company-questions
./by-pattern.sh google            # -> google/by-pattern.md (six-months bucket)
./by-pattern.sh meta thirty-days  # different recency bucket
./by-pattern.sh all               # regenerate for every company
```
Untagged long-tail problems land in a `~ Untagged` section at the bottom; the tutor tags those on the fly. (`refresh.sh` regenerates these automatically after each pull.)

> ⚠️ **`by-pattern.md` is a TUTOR-FACING selection tool — it reveals the pattern of each problem. The tutor uses it to pick problems; it is NEVER shown to the learner** (per the never-reveal-the-pattern rule — recognition must come from you).

---

## 🔄 Keep it fresh — `refresh.sh` (the aggregator)

One command pulls the latest company-tagged problems from open GitHub repos (auto-resolves the default branch, falls back across mirror repos) **and** rebuilds `interview-experiences.md` — an index of open repos with real interview write-ups, ML/AI guides, and system-design cases, annotated with each repo's last-updated date:

```bash
cd company-questions
./refresh.sh                 # refresh the default company set + experiences index
./refresh.sh openai stripe   # just these companies
./refresh.sh --no-exp        # skip the experiences index
```

Idempotent — re-run anytime (weekly, or before targeting a new company). The primary source re-snapshots every few months; re-running catches it. The repo has 200+ company folders — pass any name. **The tutor runs this automatically at the start of each week and on "give me fresh questions."**

- **`interview-experiences.md`** — auto-generated index of real-experience repos (browse for your target company; the tutor pulls specifics + cross-checks live Glassdoor/levels.fyi/Blind).
