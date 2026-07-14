# ⏰ Daily Schedule — Time-Blocked

Your rhythm: **early-morning deep-work (your peak)** + **evening consolidation**, with **long weekend blocks**. Total ~4–5 hrs weekdays, ~6–8 hrs weekends.

The morning block is for your hardest, freshest thinking (new patterns, DP, building models). Evenings are for review, easier problems, and video. This ordering matters — don't waste your sharpest hours on passive video.

---

## Weekday template (~4.5 hrs)

| Time | Block | What |
|---|---|---|
| **06:00–06:20** | ☀️ Warm-up + **recognition sprint** | (a) Answer today's due R/M cards from [`review-queue.md`](review-queue.md) out loud. (b) **5-min recognition sprint:** 3–5 cold problem statements sampled across *all* patterns so far — name pattern + approach + complexity in ≤60s each, **no coding**. This is the highest-leverage 5 min of the day. |
| **06:20–07:30** | 🧠 **Deep-work 1 (DSA new)** | **Cold micro-attempt first** (5–10 min, no stakes) → tutor teaches into the gap (intuition → triggers) → one worked example → **contrast pair** (the pattern vs a look-alike that isn't). Peak focus. |
| **07:30–08:00** | ☕ Break / commute | Passive: let it consolidate. |
| **08:00–08:45** | 🔁 **Deep-work 2 (MIXED solve)** | **Interleaved block:** 1 problem from today's pattern + 1 **unlabeled** problem from a *prior* pattern. Cold, no labels. Paste solutions for grading. (Mixing is what makes "unlabeled" real — don't solve a block that's all one pattern.) |
| *— workday —* | | |
| **19:30–20:30** | 🎥 **AI/ML block** | Karpathy **predict-then-verify** (pause before each step, predict, then watch) or concept-bank **"derive it"** cards. Weekly closed-book rebuild checkpoint. |
| **20:30–21:15** | 🏗️ **System Design block** | **Attempt-first:** blind 15–20 min attempt (out loud, framework skeleton) → *then* read the reference → write a diff list. Reading is feedback, not prep. |
| **21:15–21:30** | 📝 Wrap | Tutor updates [`progress-tracker.md`](progress-tracker.md) + schedules tomorrow's review cards. |

**Flex rule:** if a morning pattern is hard, steal the evening System Design slot for more DSA. DSA is the highest-weight track.

---

## Weekend template (~7 hrs, split AM/PM)

| Time | Block | What |
|---|---|---|
| **07:00–07:15** | ☀️ Warm-up | Review-queue sweep (bigger — the week's backlog). |
| **07:15–09:15** | 🧠 **DSA deep-work** | **Fully-mixed timed batch** (6 problems drawn across *all* patterns to date, unlabeled, interview conditions, 25–30 min each). Mixed > blocked — this forges the *recognition* skill, not just execution. (Only the week DP is introduced gets one blocked batch.) |
| **09:15–10:00** | ☕ Long break | Real rest. |
| **10:00–12:00** | 🤖 **AI/ML build** | Full Karpathy code-along (micrograd / makemore / GPT) — build it end to end, not just watch. |
| *— afternoon rest —* | | |
| **16:00–17:30** | 🏗️ **System Design deep-dive** | One full case, timed, whiteboard-style, delivered out loud. |
| **17:30–18:30** | 🎤 **Weekly MOCK** | Full mock interview with the tutor + debrief against rubric. |
| **18:30–18:45** | 📝 Wrap | Update tracker; tutor sets next week's focus + schedules email quizzes. |

---

## Rules of engagement

1. **Warm-up is non-negotiable.** 15 min of retrieval every morning is worth more than an extra hour of new material.
2. **Attempt, then reveal, then re-attempt.** The learning is in the *genuine attempt* + a *rich reveal* + a *spaced re-attempt* — not in prolonged flailing. Give any problem a real go (~10 min recognition), but once you're circling with no new idea, that's an impasse: take the full worked reveal, self-explain every step, write the one-line miss ("cue I chased vs cue I missed"), and let the tutor re-queue a twin in 2–3 days. The re-attempt is where recognition sticks.
3. **Narrate first, code second.** Say the approach + complexity out loud before typing. This is exactly what the interviewer scores.
4. **From Week 2, practice in a bare buffer.** All timed/mock solves go in a plain text editor — **no run button, no autocomplete, no linter** (that's the real Google setup). Verify by **hand-tracing**, not by executing. A candidate who only ever validates by running will ship off-by-ones under pressure.
5. **Teach-back weekly.** Write a short explainer on the week's hardest concept from memory.
6. **Honesty in the tracker.** Mark 🔴 when shaky. The tutor re-queues 🔴 items aggressively.
7. **Spaced repetition happens in-session:** every "Tutor me" opens with a retrieval warm-up from the review queue. (Optional between-session email quizzes can be wired up later — say "set up email quizzes" — but they need a git-repo/cloud setup; the in-session warm-up is the primary engine.)
8. **One buffer half-day per week.** Keep a weekend half-day unscheduled as slack. This plan has zero fat — one sick day cascades otherwise. If you're on track, use the buffer for extra mocks.

> Miss a day? Don't "catch up" by cramming. Tell the tutor — it re-plans and re-queues. Consistency > heroics.
