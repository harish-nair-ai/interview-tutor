# 🧩 DSA Pattern Playbook

The whole game: **recognize the pattern fast, then execute a template you own.** ~19 patterns cover the vast majority of interview problems. Learn the *trigger* (what in the problem statement screams this pattern) and the *template*, and unseen problems become solvable.

> The tutor teaches each pattern **intuition-first** and live. This file is your **recognition cheatsheet + reference** — skim it before a session, quiz yourself with it after.

**How to read each entry:** `Trigger` = what makes you reach for it · `Idea` = the core mechanic · `Complexity` = typical · `Gotchas` = where people fail · `Problems` = curated set.

---

## 1. Arrays & Hashing / Frequency Counting
- **Trigger:** "count / find duplicates / group by / seen-before / does X exist" → think hash map/set.
- **Idea:** Trade space for time. A hash map turns O(n²) lookups into O(n).
- **Complexity:** O(n) time, O(n) space.
- **Gotchas:** Hash collisions in theory only; watch mutable keys; order not guaranteed.
- **Problems:** Two Sum · Contains Duplicate · Valid Anagram · Group Anagrams · Top K Frequent · Product Except Self · Valid Sudoku · Encode/Decode Strings · Longest Consecutive Sequence.

## 2. Two Pointers
- **Trigger:** "pair/triplet that sums to X", "palindrome", "remove in place", converge from both ends. Often (not always) on **sorted** input.
- **Idea:** Two indices moving toward each other (or same direction) to avoid nested loops.
- **Why it works (the real invariant — this is the Google follow-up):** converging pointers are valid when you can make a **discard argument** — moving one pointer *provably* cannot skip a better answer (a monotonicity/exchange argument). Sortedness is one special case, but Container With Most Water and Trapping Rain Water use the discard argument on **unsorted** data (move the smaller wall — it can never be the bottleneck again).
- **Complexity:** O(n) for the plain two-pointer scan; **O(n²) for 3Sum** (outer loop + inner two-pointer). Don't claim O(n) for the whole family.
- **Gotchas:** off-by-one at the crossover; duplicate skipping in 3Sum; be ready to *justify* the discard argument, not just assert "it's sorted."
- **Problems:** Valid Palindrome · Two Sum II · 3Sum (O(n²)) · Container With Most Water · Trapping Rain Water.

## 3. Sliding Window
- **Trigger:** "longest/shortest/max/min **contiguous** subarray/substring satisfying a condition."
- **Idea:** Expand `right` to grow the window; shrink `left` when the condition breaks. Each element enters/leaves once.
- **Complexity:** O(n) time.
- **Gotchas:** Fixed vs variable window; what to store (count map vs sum); when to update the answer (on valid vs on shrink).
- **⚠️ When the template BREAKS (Google trap):** the expand/shrink template requires the window predicate to be **monotone under expansion** (growing the window only pushes it further past the threshold). With **negative numbers** or non-monotone conditions the shrink step is *unsound* — e.g. "shortest subarray with sum ≥ K" with negatives (LC 862) needs a **monotonic deque over prefix sums**, not this template (see [gold-standard Q1](../gold-standard-answers.md)). Two other listed problems don't use the shrink template at all: **Sliding Window Maximum** (monotonic deque) and **Best Time to Buy/Sell Stock** (min-tracking scan). Know which is which.
- **Problems:** Best Time to Buy/Sell Stock (scan) · Longest Substring Without Repeating · Longest Repeating Char Replacement · Permutation in String · Minimum Window Substring · Sliding Window Maximum (deque).

## 4. Stack / Monotonic Stack
- **Trigger:** "matching pairs / nesting / undo / next-greater-or-smaller / evaluate expression."
- **Idea:** LIFO. Monotonic stack keeps elements in increasing/decreasing order; pop when the new element violates it → reveals the "next greater/smaller."
- **Complexity:** O(n) amortized (each element pushed/popped once).
- **Gotchas:** Store indices (not values) when you need distances; decide push-then-check vs check-then-push.
- **Problems:** Valid Parentheses · Min Stack · Evaluate RPN · Generate Parentheses · Daily Temperatures · Car Fleet · Largest Rectangle in Histogram.

## 5. Binary Search / Modified Binary Search
- **Trigger:** **Sorted** input, OR "find the min/max value that satisfies a monotonic condition" (binary search on the answer).
- **Idea:** Halve the search space each step. The key skill is defining the predicate that's monotonic.
- **Complexity:** O(log n).
- **Gotchas:** `lo <= hi` vs `lo < hi`; which half to discard; rotated-array casework. (`mid = lo + (hi-lo)//2` overflow-safety is a **C++/Java** concern — Python ints don't overflow, so don't cite it as your reason in a Python interview; know *why* it matters instead.)
- **Problems:** Binary Search · Search 2D Matrix · Koko Eating Bananas · Search Rotated Sorted Array · Find Min in Rotated · Time-Based Key-Value Store · Median of Two Sorted Arrays.

## 6. Prefix Sum
- **Trigger:** "sum/count over many subarray ranges", "subarray sums to K", "running total."
- **Idea:** Precompute cumulative sums so any range = prefix[j] − prefix[i]. Pair with a hash map for "count subarrays = K."
- **Complexity:** O(n) build, O(1) per query.
- **Problems:** Range Sum Query · Subarray Sum Equals K · Contiguous Array · Product of Array Except Self (variant).

## 7. Linked List (Fast & Slow Pointers, In-place Reversal)
- **Trigger:** "cycle detection", "find middle", "reorder/reverse a list", "nth from end", "no extra space."
- **Idea:** Fast/slow pointers (Floyd) for cycles & middle; careful pointer rewiring for in-place reversal; dummy head to simplify edge cases.
- **Complexity:** O(n) time, O(1) space.
- **Gotchas:** Losing the `next` pointer during reversal; null checks; dummy node saves you.
- **Problems:** Reverse Linked List · Merge Two Sorted Lists · Linked List Cycle · Reorder List · Remove Nth From End · Copy List w/ Random Pointer · Add Two Numbers · LRU Cache · Merge K Sorted Lists · Reverse Nodes in k-Group.

## 8. Trees — DFS/BFS Traversal
- **Trigger:** Anything tree/BST-shaped; "path", "depth", "level", "ancestor", "validate", "serialize."
- **Idea:** DFS (recursion) for path/subtree questions; BFS (queue) for level-order/shortest. BST → inorder gives sorted order.
- **Complexity:** O(n) time, O(h) space (recursion stack).
- **Gotchas:** Base case (null); what you return up vs pass down; BST invariant uses value *bounds*, not just parent compare.
- **Problems:** Invert Tree · Max Depth · Diameter · Balanced · Same Tree · Subtree · LCA (BST) · Level Order · Right Side View · Count Good Nodes · Validate BST · Kth Smallest BST · Build Tree from Pre/Inorder · Path Sum III · Serialize/Deserialize.

## 9. Tries (Prefix Search)
- **Trigger:** "prefix", "autocomplete", "dictionary of words", "search with wildcards."
- **Idea:** Tree of characters; each node = one char, marks word-ends. O(L) lookup independent of dictionary size.
- **Complexity:** O(L) per op (L = word length).
- **Problems:** Implement Trie · Design Add & Search Words (wildcard) · Word Search II (Trie + backtracking).

## 10. Heap / Priority Queue / Top-K
- **Trigger:** "top/smallest/largest K", "median of a stream", "merge K sorted", "schedule by priority."
- **Idea:** Min-heap of size K → K largest; max-heap → K smallest. Two heaps → running median.
- **Complexity:** O(n log k).
- **Gotchas:** Python `heapq` is a min-heap (negate for max-heap); tuple ordering for ties.
- **Problems:** Kth Largest Element · K Closest Points · Top K Frequent · Task Scheduler · Design Twitter · Find Median from Data Stream · Merge K Sorted Lists.

## 11. Backtracking
- **Trigger:** "all combinations/permutations/subsets", "generate every valid …", constraint satisfaction (N-Queens, Sudoku).
- **Idea:** Build a candidate incrementally; recurse; **undo the choice** (backtrack) and try the next. Prune invalid branches early.
- **Complexity:** Exponential — that's expected; pruning is the art.
- **Gotchas:** Forgetting to undo state; duplicate handling (sort + skip); when to copy the path.
- **Problems:** Subsets · Combination Sum · Permutations · Subsets II · Combination Sum II · Word Search · Palindrome Partitioning · Letter Combinations · N-Queens.

## 12. Graphs — BFS/DFS, Matrix, Union-Find, Topological Sort
- **Trigger:** "grid/islands", "connected components", "dependencies/ordering", "can you reach", "shortest steps (unweighted)."
- **Idea:** Model as nodes+edges. BFS = shortest unweighted path/level. DFS = reachability/components. Union-Find = dynamic connectivity. Topo sort = ordering with prerequisites (Kahn's or DFS).
- **Complexity:** O(V + E).
- **Gotchas:** `visited` set to avoid infinite loops; grid boundary checks; cycle detection differs for directed vs undirected.
- **Problems:** Number of Islands · Clone Graph · Max Area of Island · Pacific Atlantic · Surrounded Regions · Rotting Oranges · Walls and Gates · Course Schedule I/II (topo) · Redundant Connection (union-find) · Number of Connected Components · Graph Valid Tree · Word Ladder.

## 13. Shortest Path (Dijkstra / Weighted)
- **Trigger:** "minimum cost/time/effort", "weighted edges", "cheapest path."
- **Idea:** Dijkstra = BFS with a min-heap by cumulative cost (non-negative weights). Bellman-Ford for ≤K stops / negative edges.
- **Complexity:** O(E log V).
- **Problems:** Network Delay Time · Cheapest Flights Within K Stops · Path with Minimum Effort · Swim in Rising Water · Min Cost to Connect Points (MST).

## 14. Dynamic Programming — 1-D
- **Trigger:** "count the ways", "min/max to reach", "can you partition", overlapping subproblems, optimal substructure. Often after a greedy attempt fails.
- **Idea:** Define **state** (what does dp[i] mean?), **transition** (how does dp[i] depend on earlier?), **base case**. Top-down (memo) or bottom-up (table).
- **Complexity:** O(n) states × O(transition).
- **Gotchas:** Getting the state definition wrong is the #1 failure — *always say it out loud first.*
- **Problems:** Climbing Stairs · House Robber I/II · Coin Change · Longest Increasing Subsequence · Word Break · Decode Ways · Partition Equal Subset Sum · Max Product Subarray · Jump Game.

## 15. Dynamic Programming — 2-D
- **Trigger:** Two sequences/strings, grids, or a second dimension of state (index + capacity/remaining).
- **Idea:** dp[i][j] over two axes. Grid paths, string edit/match, knapsack.
- **Complexity:** O(m·n).
- **Gotchas:** Table initialization (first row/col); direction of iteration; space-optimizing to 1-D.
- **Problems:** Unique Paths · Longest Common Subsequence · Edit Distance · Coin Change II · Target Sum · Interleaving String · Longest Palindromic Subsequence · Regex Matching · Best Time to Buy/Sell w/ Cooldown · Distinct Subsequences.

## 16. Intervals
- **Trigger:** "meetings", "overlapping ranges", "merge", "schedule."
- **Idea:** **Sort by start** (sometimes by end). Strict overlap ⇔ **prev.end > curr.start**; whether *touching* intervals (`[1,5],[5,10]`) count is **per-problem — state your assumption out loud** (Meeting Rooms treats them as compatible; Merge Intervals usually merges them). Sweep line for counts.
- **Complexity:** O(n log n) for the sort.
- **Problems:** Insert Interval · Merge Intervals · Non-overlapping Intervals · Meeting Rooms I/II · Minimum Interval to Include Each Query.

## 17. Greedy
- **Trigger:** "maximize/minimize" where a **local** optimal choice is provably globally optimal; "fewest", "can you reach the end."
- **Idea:** Make the best immediate choice; prove the greedy-choice property (or fall back to DP).
- **Complexity:** Often O(n) or O(n log n).
- **Gotchas:** Greedy is *wrong* for many problems — if you can't argue why local⇒global, it's probably DP.
- **Problems:** Maximum Subarray (Kadane) · Jump Game I/II · Gas Station · Hand of Straights · Merge Triplets · Partition Labels · Valid Parenthesis String.

## 18. Bit Manipulation
- **Trigger:** "without extra space", "single number", "count bits", "subsets via bitmask", powers of two.
- **Idea:** XOR cancels pairs (a^a=0); `n & (n-1)` clears the lowest set bit; masks & shifts.
- **Complexity:** O(1)–O(n).
- **Problems:** Single Number · Number of 1 Bits · Counting Bits · Reverse Bits · Missing Number · Sum of Two Integers · Reverse Integer.

## 19. Randomized & Design (Google favorites — Week 4)
- **Trigger:** "with equal probability", "stream of unknown length", "shuffle", "O(1) insert/delete/getRandom", "design a structure that supports…".
- **Ideas to own:**
  - **Reservoir sampling** — pick k items uniformly from a stream you can't fully hold: keep first k, then for the i-th item replace a random slot with probability k/i. (Prove uniformity — that's the ask.)
  - **Fisher-Yates shuffle** — unbiased in-place shuffle; swap i with a random j in [i, n).
  - **Weighted random pick** — prefix sums of weights + binary search on a random draw.
  - **Design structures** — Insert/Delete/GetRandom O(1) (array + index hash map), LRU (hash map + doubly linked list), LFU (stretch).
- **Problems:** Insert Delete GetRandom O(1) · Random Pick with Weight · Shuffle an Array · Linked List Random Node · (LRU Cache — see §7).

*(Math & Geometry — Rotate Image, Spiral Matrix, Set Matrix Zeroes, Happy Number, Plus One, Pow(x,n), Multiply Strings — is a small grab-bag; covered in Week 4.)*

---

## 🎯 The 60-second recognition drill (Week 4 core exercise)
For any new problem, ask in order:
1. **Sorted / can I sort?** → two pointers / binary search.
2. **Contiguous subarray/substring + condition?** → sliding window.
3. **"All / every / generate"?** → backtracking.
4. **Count ways / min-max with overlapping subproblems?** → DP (state first!).
5. **Grid / nodes+edges / dependencies?** → graph (BFS/DFS/topo/union-find).
6. **Top-K / median / merge-K?** → heap.
7. **Next greater/smaller / matched pairs?** → (monotonic) stack.
8. **Prefix/dictionary of words?** → trie. **Ranges/meetings?** → intervals.
9. Still stuck? → hash map to trade space for time, or brute force then optimize.

Name the pattern, state complexity, *then* code. That sequence is exactly what the interviewer scores.
