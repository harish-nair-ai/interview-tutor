# 🎤 Mock Interviews — Formats & Google Rubrics

Mocks are where knowledge becomes performance. The tutor runs these live, times you, plays interviewer (asks follow-ups, applies pressure), then debriefs against the rubric and feeds weak spots into the [review queue](../review-queue.md).

**Score each dimension /4:** 1 = fail · 2 = below bar · 3 = **hire bar** · 4 = strong hire. Target **3+** everywhere by end of Week 4.

---

## The Google AI/ML loop (what we simulate)
1. **Coding rounds × ~3** (assume 3 until the recruiter says otherwise) — **usually ONE problem that morphs**, 45 min: the interviewer adds constraints, scales the input ("now it doesn't fit in memory", "now it's a stream"), or removes a data structure. Occasionally a second short problem. Sometimes implement an **ML primitive in numpy**. → The scored skill is **handling escalating follow-ups in dialogue**, not racing through two independent problems.
2. **ML deep-dive** — concept Q&A + derive/implement (backprop, attention, logistic regression, stable softmax — numpy allowed).
3. **ML system design** — 45 min, one case, the 6-step framework.
4. **Behavioral / Googliness** — the four axes: GCA, RRK, Leadership, Googliness (see [story-bank](../behavioral/story-bank.md)); expect **hypotheticals** too ("what would you do if…").

### 🧩 Mock mode: the morphing problem
In coding mocks the tutor **mutates the problem mid-solve** — after you land a working solution it changes the constraints and you adapt live. This trains the real Google dynamic. It also runs mocks in a **plain text buffer (no run button, no autocomplete)** from Week 2 on — you verify by **hand-tracing, not executing.**

---

## Rubric A — Coding round
| Dimension | What "hire bar" (3) looks like |
|---|---|
| **Problem solving** | Recognizes the pattern quickly; explores approaches; picks the right one with reasoning. |
| **Communication** | Thinks out loud; states approach + complexity **before** coding; asks clarifying Qs. |
| **Coding** | Clean, correct, idiomatic Python; good names; compiles in head. |
| **Complexity** | States and justifies time/space; optimizes when asked. |
| **Testing** | **Verifies by hand-tracing, not by running** (Google gives you a bare editor); walks through examples; catches edge cases (empty, single, dup, overflow, cycle) unprompted. |
| **Handling follow-ups** | Adapts gracefully when the interviewer mutates the problem (new constraint, bigger input, streaming); doesn't freeze or rewrite from scratch. |

**Auto-fails:** silent coding · jumping to code before stating approach · not testing · giving up when stuck instead of reasoning.

## Rubric B — ML deep-dive
| Dimension | Hire bar (3) |
|---|---|
| **Depth** | Explains the *why*, not just the *what* (e.g. why √d_k, why L1 sparsifies). |
| **From first principles** | Can derive backprop / attention; can implement a primitive in pure Python. |
| **Breadth** | Comfortable across fundamentals → DL → LLM/SOTA. |
| **Tradeoffs** | Reasons about when/why to choose approaches. |

## Rubric C — ML system design
| Dimension | Hire bar (3) |
|---|---|
| **Framing** | Turns vague business goal into a crisp ML objective + label definition. |
| **Structure** | Follows F-D-M-T-D-M; manages time; drives the conversation. |
| **Data & features** | Realistic sourcing, labeling, feature engineering, leakage awareness. |
| **Modeling** | Baseline→complex justified; right architecture for the constraints. |
| **Eval & production** | Offline+online metrics, A/B, serving, **monitoring/drift/feedback loops** (2026 emphasis). |
| **Tradeoffs** | Cost, latency, guardrails discussed proactively. |

## Rubric D — Behavioral / Googliness
| Dimension | Hire bar (3) |
|---|---|
| **STAR structure** | Situation-Task-Action-Result; concise; **quantified** impact. |
| **Ownership & impact** | Drove outcomes; went beyond scope; measurable results. |
| **Collaboration** | Handled conflict, influenced without authority, gave/took feedback. |
| **Ambiguity & growth** | Thrived without clear direction; learned from failure. |

**Prep 6–8 STAR stories** (from your company / agentic work) covering: biggest impact, conflict, failure/learning, ambiguity, leadership, tight deadline, disagreed-and-committed. The tutor helps you draft and tighten these.

---

## Mock cadence
- **Week 1:** 1 mini-mock (self-scored, builds the habit).
- **Week 2:** **1 full 45-min coding mock under real interview conditions** (plain buffer, timed, morphing problem). Surfacing performance-under-pressure gaps *now* changes what Weeks 3–4 drill — don't wait for Week 4 to discover them.
- **Week 3:** 1 ML system design + 1 hard DSA + first behavioral **hypothetical** drill.
- **Week 4:** full loop across the week (6+ mocks), each debriefed, weak spots re-queued.

## Debrief template (tutor fills after each mock)
```
Mock #N — <type> — <date>
Scores: [dim1: x/4] [dim2: x/4] ...
✅ Strengths:
❌ Gaps:
🔁 Re-queued to review: <items>
🎯 One thing to fix before next mock:
```
