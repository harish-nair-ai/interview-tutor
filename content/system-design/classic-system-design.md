# 🏛️ Classic (Distributed Systems) System Design

**Why this exists:** the ML-only track wasn't enough. Real loops for the roles you want include **classic distributed-systems design** — mandatory at Google L5+, and the backbone of what Anthropic/OpenAI abstract into their AI-infra questions. The ML design round itself now pushes into infrastructure (feature pipelines, serving, A/B under the hood), so this feeds that too.

Use the [generic framework](framework.md#part-1--generic-system-design-framework-45-min) (Requirements → Estimation → High-level → Deep dive → Bottlenecks). **2026 rule: cost, monitoring, and failure modes are explicit scoring criteria — volunteer them, don't wait to be asked.**

---

## Building blocks you must own cold

| Block | Know | Common trap |
|---|---|---|
| **Load balancing** | L4 vs L7, round-robin/least-conn/consistent-hash, health checks | Sticky sessions vs statelessness |
| **Caching** | Where (client/CDN/app/DB), eviction (LRU/LFU/TTL), write-through vs write-back | **Cache invalidation** + thundering herd |
| **Databases** | SQL vs NoSQL, indexing, **sharding** (by key/range/hash), **replication** (leader-follower, multi-leader), read replicas | Hot shards; cross-shard joins/transactions |
| **Consistency** | **CAP**, strong vs eventual, quorum (R+W>N), consensus (Raft/Paxos at a high level) | Claiming "strong + available + partition-tolerant" |
| **Messaging** | Queues vs streams (Kafka), pub/sub, at-least/at-most/exactly-once, backpressure, dead-letter | Ordering guarantees; idempotency |
| **Partitioning** | **Consistent hashing** (virtual nodes), why it beats mod-N | Rebalancing on node add/remove |
| **CDN / storage** | Object storage (S3), blob vs block, hot/cold tiers | Serving large media |
| **Concurrency** | Locks, optimistic vs pessimistic, idempotency keys, rate limiting | Race conditions, double-processing |
| **Observability** | Metrics/logs/traces, SLIs/SLOs, alerting | Ignoring failure modes (2026 red flag) |

**Estimation numbers (memorize):** L1 ~1ns · RAM ~100ns · SSD read ~100µs · datacenter RTT ~0.5ms · disk seek ~10ms · cross-continent ~150ms. 1 day ≈ 86.4k s. Peak QPS ≈ 2–3× average.

---

## The canonical case library (real, high-frequency — 2026)

Seven families interviewers draw from: **classic distributed · social/real-time · media/CDN · data pipelines · commerce · API/low-level · AI/LLM infra** (last one → [ai-infra file](ai-infra-system-design.md)). Own these:

### 1. URL Shortener (TinyURL) — *warm-up, junior-core*
- **Crux:** unique short-key generation (base62 counter vs hash vs KGS), redirect latency, read-heavy (100:1).
- **Design:** KGS pre-generates keys → cache → KV store; 301 vs 302; analytics via async queue.
- **Follow-ups:** custom aliases, expiry, collision handling, cache the hot keys.

### 2. Rate Limiter (distributed) — *asked at Anthropic too*
- **Crux:** enforce N req/window **across many servers** with low latency.
- **Algorithms:** token bucket (bursty-friendly) · leaky bucket · fixed/sliding window counter · **sliding window log**. Know tradeoffs.
- **Distributed:** centralized Redis (INCR + TTL, Lua for atomicity) vs local + sync; handle race conditions; fail-open vs fail-closed.

### 3. Chat / Messaging (WhatsApp, Messenger) — *Meta/Google favorite*
- **Crux:** real-time delivery, online/offline presence, group chat fan-out, ordering, delivery receipts.
- **Design:** persistent **WebSocket** connections + connection/session service; message queue per user; **fan-out** for groups; store-and-forward for offline; consistent hashing for connection servers.
- **Follow-ups:** end-to-end encryption, read receipts, media, "last seen," billions of users.

### 4. News Feed / Timeline — *the fan-out problem*
- **Crux:** **fan-out-on-write vs fan-out-on-read**, and the **celebrity problem** (millions of followers → hybrid: push for normal users, pull for celebrities).
- **Design:** post service → fan-out service → per-user feed cache (Redis); ranking; pagination.
- **Follow-ups:** ranking/ML injection, real-time updates, cost of write amplification.

### 5. Ride-Sharing (Uber/Lyft) — *hard, multi-service*
- **Crux:** real-time **geospatial** matching (geohash/QuadTree/S2), driver-rider pairing, ETA, surge, strict latency.
- **Design:** location service (frequent GPS updates), matching service, trip service; **geospatial index** for "nearest drivers"; dispatch via queue.
- **Follow-ups:** consistency of driver state, payment, ETAs, hot cities.

### 6. Video Streaming (YouTube/Netflix) — *media/CDN*
- **Crux:** upload → **transcoding pipeline** (multiple resolutions) → **CDN** delivery; adaptive bitrate; massive storage.
- **Design:** upload service → queue → transcoding workers → object storage → CDN; metadata DB; view counts (approximate/async).
- **Follow-ups:** recommendations (→ ML), live streaming, thumbnails, popular-video caching.

### 7. Web Crawler + Indexing — *asked at Anthropic/OpenAI*
- **Crux:** BFS frontier at scale, politeness (robots.txt, rate per domain), dedup (seen URLs — bloom filter), distributed workers, freshness.
- **Design:** URL frontier (priority + politeness queues) → fetchers → parser → dedup → storage → indexer; **concurrency** and coordination central.
- **Follow-ups:** trap detection, re-crawl scheduling, distributed dedup at scale.

### 8. Distributed Key-Value / Cache Store — *fundamentals check*
- **Crux:** partitioning (**consistent hashing**), replication, quorum consistency, failure handling.
- **Design:** Dynamo-style: consistent hashing ring + virtual nodes, N/R/W quorum, vector clocks / last-write-wins, gossip, hinted handoff.

### 9. Notification System / Typeahead / Distributed Job Scheduler — *common variants*
- **Notifications:** multi-channel (push/SMS/email), fan-out, dedup, rate limiting, retries, user prefs.
- **Typeahead:** **Trie** + top-K + caching + prefix sharding.
- **Scheduler:** durable queue, at-least-once, idempotency, leader election, cron at scale.

---

## Per-company classic-SD flavor (from real experiences)
- **Google (L5+):** mandatory SDI; expects clean framework, scale reasoning, deep-dive on 1–2 components. L4: simplified (APIs, DBs, queues, LBs) if it appears at all.
- **Meta:** feed (fan-out/celebrity), chat, real-time systems; fast-paced, product-flavored.
- **Amazon:** scalability + reliability + tie to Leadership Principles; often a service you'd actually build.
- **Anthropic/OpenAI:** classic systems **abstracted into AI infra** → [ai-infra file](ai-infra-system-design.md). Concurrency/multithreading recur across rounds.

## 🎯 Practice protocol
Do each **timed (45 min), out loud, whiteboard-style**: Requirements → Estimation → High-level → Deep-dive (they pick) → Bottlenecks + **cost/monitoring/failure modes**. Debrief against the [rubric](../mock-interviews/rubrics.md). Own cases 1–8; skim 9.
