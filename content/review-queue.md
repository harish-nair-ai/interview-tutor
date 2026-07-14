# 🔁 Spaced-Repetition Review Queue

> The tutor's memory of **what's due for re-testing and when.** Based on the forgetting curve: review right before you'd forget, at expanding intervals.

**Intervals:** after first learning → **+1 day → +3 days → +7 days → +16 days → +35 days**. A 🔴 (failed recall) resets the item to +1 day. A clean 🟢 recall advances it to the next interval.

**How it's used:**
- Each morning warm-up, the tutor pulls everything **due today** and quizzes you (retrieval, not re-reading). This is the primary spaced-repetition engine.
- (Optional: between-session email quizzes can be added later — needs a git-repo/cloud routine. Not enabled by default.)
- Items are patterns, concepts, *and* specific problems you should be able to re-solve cold.

---

## Card types (keeps reviews short so they actually get done)
- **R-card (recognition, ~2 min)** — cold problem statement → name pattern + approach + complexity. The default; feeds the daily recognition sprint.
- **M-card (mechanics, ~5 min)** — write a template/kernel cold: a DP transition, binary-search bounds, two-heap median setup, attention formula.
- **F-card (full re-solve)** — only for 🔴 items, **isomorph twins from impasses**, and the weekly sweep. Scheduled *into deep-work blocks*, not the warm-up.

Warm-ups run R/M cards. A 🟢 confidence requires an item to survive a **cold recall at ≥ +3 days** — same-day success is 🟡-pending.

## Card format
```
- [ ] <item>  |  cardtype: R|M|F  |  type: pattern|concept|problem  |  learned: YYYY-MM-DD  |  due: YYYY-MM-DD  |  interval: +Nd  |  streak: N
```

---

## 🔴 Due now / overdue
_(empty — fills as you learn)_

## 🟡 Due this week
_(empty)_

## 🟢 Scheduled (future)
_(empty)_

---

## How the tutor grades a recall card
A card passes (🟢, advance interval) only if you can, **without looking**:
- **Pattern card:** name the trigger ("when I see X, reach for Y"), state time/space complexity, and outline the template.
- **Concept card:** explain it in your own words *and* answer one "why/when" follow-up (e.g. not just "L1 gives sparsity" but *why*).
- **Problem card:** re-derive the approach and code the core in <15 min.

Otherwise it's 🔴 → resets to +1 day and goes on the standing weak-spots list.
