# 🏢 Company Map — real question sets & each company's *flavor*

Pulled locally from live LeetCode-tag data (snapshot 24 May 2026). Each company folder has `thirty-days / three-months / six-months / all.csv` (columns: ID, URL, Title, Difficulty, Acceptance %, Frequency %). The tutor filters these by pattern + frequency.

> **The pattern set is shared — the *emphasis* differs.** Every company draws from the same ~19 patterns you're learning. What changes is which flavors dominate. Learn the patterns once; the tutor re-weights per target company.

---

## Data richness by company (6-month bucket)

| Tier | Companies (≈ # questions) | What it means for prep |
|---|---|---|
| **Rich algo data** | Google (751) · Amazon (665) · Microsoft (433) · Meta (385) | Classic DSA loops. Frequency data is reliable — drill top-frequency by pattern. |
| **Solid data** | Apple (86) · Uber (71) · LinkedIn (52) · TikTok (42) · NVIDIA (26) | Good signal; smaller lists mean the top-frequency set is tight and worth memorizing. |
| **Sparse (design-heavy labs)** | OpenAI (15 all) · Anthropic (4) · DeepMind (1) · Stripe (11) · Databricks (31) | ⚠️ **Different game — see below.** Thin LeetCode tags ≠ easy; they interview differently. |

---

## ⭐ Frontier labs interview DIFFERENTLY (critical for your target)

The labs barely use LeetCode-Premium tagging, and the little that leaks shows a clear signal: **they favor design / implementation / practical-systems problems over algorithm puzzles.**

- **OpenAI** top tags: **Design SQL · Design Memory Allocator · Encode and Decode Strings · Flatten Nested List Iterator · Time-Based Key-Value Store · Simplify Path · Rotting Oranges.** → *implement a working thing*, often stateful/OOP, clean code under time.
- **Anthropic** top tags: **Web Crawler (Multithreaded) · Exclusive Time of Functions · Web Crawler · Find Duplicate File in System.** → *practical systems/parsing/concurrency*, not tricky DP.

**What this means for your prep (you're targeting these):**
1. Weight the **Design / implementation** patterns heavily — `LRU/LFU`, `Encode-Decode`, `Time-based KV`, `Insert-Delete-GetRandom`, autocomplete, iterators, calculators/parsers, `Web Crawler`. (See [combined-pattern catalog](combined-pattern-problems.md) — most of these are multi-pattern.)
2. Expect **"build a real component"** over "spot the trick." Clean, correct, extensible code + good API design scores.
3. The **ML/agentic depth** (your [concept bank](../ml-concepts/concept-bank.md) + [gold-standard Q6 agent-eval platform](../gold-standard-answers.md)) matters *more* at labs than raw LeetCode. Don't over-index on algorithm puzzles for these.
4. For labs, lean on the [ML question repos](README.md) + practical/design problems, not the (sparse) LeetCode frequency tables.

---

## Per-company emphasis (drill order within the shared pattern set)

| Company | Leans toward | Signature problems (real, from data) |
|---|---|---|
| **Google** | Graphs, DP, sliding window, intervals, matrix | Two Sum, Longest Substring, Merge Intervals, Meeting Rooms II, Koko, Min Falling Path Sum |
| **Amazon** | Graphs/BFS, heaps, design, trees | Trapping Rain Water (87%), LRU (87%), Merge K Lists, Number of Islands |
| **Meta** | Two pointers, BFS/DFS, intervals, "clean & fast" | Random Pick with Weight (75%), Minimum Window, Alien Dictionary |
| **Microsoft** | Trees, linked lists, strings, design | LRU, Serialize/Deserialize Tree, LFU, Min Window |
| **Apple** | Design + fundamentals | LRU (100%), Number of Islands (87%), Course Schedule II, Snapshot Array |
| **OpenAI** | **Design/implementation, stateful, OOP** | Design SQL, Memory Allocator, Encode/Decode (87%), Time-based KV |
| **Anthropic** | **Practical systems, parsing, concurrency** | Web Crawler (multithreaded), Exclusive Time, Find Duplicate File |
| **NVIDIA** | Heaps, design, core DSA | LRU (100%), Merge K Lists (87%), Sliding Window Max |
| **Uber / TikTok / LinkedIn** | Graphs, design, heaps | Alien Dictionary, Course Schedule II, Serialize Tree, Word Ladder |

*(Netflix, Airbnb, ByteDance, Stripe, Databricks folders also pulled — smaller sets; tutor reads them on demand.)*

---

## Add / refresh any company
```bash
# from interview prep/ — repo has 200+ company folders
BR=master; REPO=snehasishroy/leetcode-companywise-interview-questions
mkdir -p company-questions/<company>
for f in thirty-days three-months six-months all; do
  curl -sfL "https://raw.githubusercontent.com/$REPO/$BR/<company>/$f.csv" \
    -o "company-questions/<company>/$f.csv"
done
```
