# 🧬 Combined-Pattern Problems — where the real interview lives

Single-pattern problems teach the mechanic. **Real medium/hard interview questions fuse 2–3 patterns** — and recognizing *which* patterns to combine is the actual senior-level skill. This catalog "hashes" the highest-value multi-pattern problems: each is indexed by the **patterns it combines**, the **insight that fuses them**, and **which companies actually ask it** (real frequency data, 6-month bucket; labs from all-time).

> **How the tutor uses this:** once you're solid on the individual patterns (Weeks 1–2), this becomes the Week 3–4 core. The tutor gives you one cold, then you must **name all the patterns in play** before solving. That decomposition *is* the interview.

Legend for company tags: freq% in that company's data. **★** = appears at your target labs (OpenAI/Anthropic) or is design-flavored (lab-relevant).

---

## Tier 1 — Universal, must-own (asked everywhere, high frequency)

| Problem | Patterns fused | The fusing insight | Asked at (freq) |
|---|---|---|---|
| **LRU Cache** ★ | Hash map + Doubly linked list | O(1) get/put needs *both*: map for lookup, DLL for recency order | Apple 100, NVIDIA 100, TikTok 100, Amazon 87, Microsoft/LinkedIn 75, Meta/Uber 62, Google 50 |
| **Merge K Sorted Lists** | Heap + Linked list (+ divide & conquer) | Min-heap of K heads, or pairwise D&C | NVIDIA 87, Amazon 75, Meta/MS/Apple/Uber 62, LinkedIn/TikTok 50, Google 37 |
| **Number of Islands** (+ variants) | DFS/BFS + Matrix (+ Union-Find) | Grid as implicit graph; flood-fill or union components | Apple/TikTok 87, Amazon/Meta/MS/NVIDIA 75, Google/Uber 62 |
| **Trapping Rain Water** ★ | Two pointers **or** DP **or** Monotonic stack | Same problem, 3 pattern lenses — know the tradeoffs | Amazon/TikTok 87, MS 75, Google/Meta/Apple/NVIDIA 62, **OpenAI 50** |
| **Find Median from Data Stream** | Two heaps (max-heap + min-heap) | Balance halves so medians sit at the tops | 50 across Amazon/Meta/MS/Apple/NVIDIA/TikTok, Google 37 |
| **Course Schedule II** | Graph + Topological sort (BFS Kahn / DFS) | Dependency ordering + cycle detection | TikTok 87, Apple 75, Amazon/MS/NVIDIA/Uber/LinkedIn 50, Google/Meta 37 |

## Tier 2 — Sliding-window & stack fusions (Google/Meta favorites)

| Problem | Patterns fused | Insight | Asked at (freq) |
|---|---|---|---|
| **Minimum Window Substring** | Sliding window + Hash-map freq counting | Variable window + "have vs need" count | TikTok 75, MS/Uber 62, Amazon/Meta/LinkedIn 50, Google/Apple 25 |
| **Sliding Window Maximum** | Sliding window + Monotonic deque | Window template **breaks** → deque holds candidates | NVIDIA 62, Amazon/MS/Uber/TikTok 50, Google/Meta/Apple 37 |
| **Largest Rectangle in Histogram** | Monotonic stack (+ the trick for area) | Stack of increasing bars; pop resolves widths | Google/Amazon/Uber/TikTok 50, Meta/MS/LinkedIn 37 |
| **Basic Calculator (I/II)** ★ | Stack + Parsing/state machine | Operator precedence via stack; sign handling | Uber 62, TikTok 50, Google/Amazon/Meta/MS/Apple 37 |

## Tier 3 — Graph fusions (advanced, senior-signal)

| Problem | Patterns fused | Insight | Asked at (freq) |
|---|---|---|---|
| **Alien Dictionary** | Graph build + Topo sort + String logic | Derive edges from word order, then topo | Uber 87, Meta/TikTok 50, Apple 37, Google/Amazon/MS 25 |
| **Word Search II** | Trie + DFS backtracking + Matrix | Trie prunes the grid DFS across many words | Uber/TikTok 62, Amazon/Meta/MS/Apple 25, Google 12 |
| **Word Ladder** | BFS (shortest path) + Hashing (wildcard adjacency) | Words as nodes; BFS levels = transforms | LinkedIn/TikTok 62, Amazon 50, others 37 |
| **Cheapest Flights Within K Stops** | Graph + DP / Bellman-Ford + Heap | Shortest path with a hop constraint | TikTok 62, Uber 50, Google/Amazon/Apple 37 |
| **Longest Increasing Path in Matrix** | DFS + DP memoization + Graph | Grid DAG; memoized DFS = topological DP | TikTok 62, Meta/MS/Apple/Uber 37, Google/Amazon 25 |
| **Evaluate Division** | Graph + DFS/Union-Find (weighted) | Ratios as weighted edges; path product | Uber 62, TikTok 50, Amazon 37, others 25 |
| **Accounts Merge** | Union-Find + Hash map | Connectivity over emails, then group | Amazon/MS/LinkedIn 37, others 25 |

## Tier 4 — Design + implementation (★ frontier-lab core — weight these for OpenAI/Anthropic)

| Problem | Patterns fused | Insight | Asked at (freq) |
|---|---|---|---|
| **Encode and Decode Strings** ★ | String design + Parsing | Length-prefix protocol; delimiter safety | **OpenAI 87**, Amazon/Meta/MS/TikTok 25, Google 12 |
| **Time-Based Key-Value Store** ★ | Hash map + Binary search | Per-key sorted timestamps → BS on version | **OpenAI 75, Databricks 75**, Apple/Uber 62, Amazon 50 |
| **Serialize/Deserialize Binary Tree** | BFS/DFS + Design/parsing | Encode structure + nulls; reverse it | Uber/LinkedIn 62, MS/Apple/NVIDIA/TikTok 50, Amazon 37 |
| **Insert Delete GetRandom O(1)** ★ | Hash map + Dynamic array + Randomization | Array for O(1) random, map for O(1) locate; swap-to-end delete | (design-core; see [playbook §19](../patterns/pattern-playbook.md)) |
| **LFU Cache** ★ | Hash map + Doubly linked lists + Freq buckets | LRU + frequency dimension | Microsoft/LinkedIn 50, Amazon/Apple/Uber/TikTok 37 |
| **Design Search Autocomplete** ★ | Trie + Heap + Design | Trie walk + top-K by hotness | MS/TikTok 37, others 25 |
| **Snapshot Array** ★ | Hash map + Binary search | Versioned values; BS on snapshot id | Apple/TikTok/Databricks 62, MS 25 |
| **Web Crawler (Multithreaded)** ★ | BFS/DFS + Concurrency + Hashing | Frontier + visited set + thread-safe queue | **Anthropic 100** |
| **Random Pick with Weight** | Prefix sum + Binary search | CDF via prefix sums, BS on a random draw | Meta/Uber 75, LinkedIn 62, TikTok 50, Google/Amazon 37 |
| **Split Array Largest Sum** | Binary search on answer + Greedy | BS the max-sum; greedy feasibility check | Uber 62, Google/Amazon 50, Meta/MS 37 |
| **Maximum Frequency Stack** | Stack + Hash map (freq→stack) | Bucket stacks per frequency | Apple 37, MS/Uber 25 |

---

## 🎯 The drill (Week 3–4 core)
For each problem the tutor:
1. Shows it **cold**. You have 3 min to **name every pattern in play** + the fusing insight — *before* coding.
2. You solve; graded on whether your decomposition was right, not just the final code.
3. Frequency + company tag tells you how much it matters for your targets.

**If you own Tier 1 + the ★ design set, you cover the realistic medium/hard bar at Google *and* the frontier labs.**

*(Cross-referenced against real 6-month LeetCode-tag data, snapshot May 2026. Re-pull to refresh — see [companies-overview](companies-overview.md).)*
