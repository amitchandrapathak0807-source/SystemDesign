# Concepts Reference 2: Caching, Replication, Partitioning, and Sharding

> Folder: `concepts/`
> This file answers: once one database instance isn't enough — for speed OR for size — what are the actual mechanisms for fixing that, and what does each one cost you?

---

## 1. Caching — the mechanisms, not just "add Redis"

### Why caching works at all

A cache trades **storage cost + staleness risk** for **latency + reduced load on the source of truth**. It only helps when the same data is read repeatedly relative to how often it changes — the ratio of reads-per-write for a piece of data is the single number that tells you whether caching it is worthwhile. A value read once and never again gains nothing from caching; a value read a million times between writes (a celebrity's profile) gains enormously.

### The four caching patterns, and when each is correct

**Cache-Aside (a.k.a. Lazy Loading)** — the application checks the cache first; on a miss, reads from the database, then writes the result into the cache for next time.
```
Read: check cache → miss → read DB → populate cache → return
Write: write DB → invalidate (delete) the cache key
```
**Why this is the most common default:** the cache only ever holds data that's actually been requested (no wasted cache space on unused data), and a cache outage just means more DB load, not incorrect behavior (the app falls back to the DB transparently). **The risk it introduces:** a brief window between the DB write and the cache invalidation where a concurrent reader could populate the cache with the stale pre-write value — usually mitigated with a short TTL as a safety net, since perfect prevention requires more coordination than it's worth for most use cases.

**Read-Through** — same idea as cache-aside, but the cache library/proxy itself owns the "on miss, fetch from DB" logic, not the application code. Functionally similar outcome to cache-aside; the difference is architectural (where the fetch logic lives), useful when you want every consumer of the cache to get consistent miss-handling without duplicating that logic in each service.

**Write-Through** — every write goes to the cache AND the database synchronously, as one logical operation, before acknowledging success. **Why choose this over cache-aside's invalidate-on-write?** The cache is never stale immediately after a write (no invalidation race window) — good for data where "read right after write, elsewhere in the system" needs to reliably see the fresh value. **Cost:** every write now pays the latency of two systems, not one.

**Write-Back (a.k.a. Write-Behind)** — write to the cache immediately (fast), and asynchronously flush to the database later (batched, delayed). **Why and when:** extremely high write-throughput scenarios where the durability lag is acceptable — this is conceptually the same trade-off as Uber's geospatial store being the primary system of record for location (from the Uber HLD chapter): the cache/fast-store IS the source of truth briefly, durability catches up asynchronously. **The real risk:** if the cache node fails before flushing, those writes are lost — this pattern is only acceptable when that loss is genuinely tolerable for the specific data.

### Eviction policies — what happens when the cache is full

- **LRU (Least Recently Used)** — evict the item not accessed for the longest time. The default, sensible choice for most access patterns (recently accessed data tends to be accessed again — temporal locality).
- **LFU (Least Frequently Used)** — evict the item accessed the fewest times overall. Better than LRU when some items are consistently hot regardless of recency (a celebrity's profile shouldn't get evicted just because nobody happened to view it in the last 10 minutes).
- **TTL (Time To Live)** — every entry expires after a fixed duration regardless of access pattern. Necessary specifically as a staleness bound — even with perfect invalidation logic, a TTL is cheap insurance against invalidation bugs (a missed cache-invalidation call doesn't leave stale data forever, just until the TTL expires).

**In practice, production caches combine these** — e.g., LRU eviction under memory pressure, plus a TTL as a staleness safety net regardless of access pattern.

### Cache invalidation — "the hard problem," and why specifically

Phil Karlton's famous line ("there are only two hard things in computer science: cache invalidation and naming things") is hard for a concrete reason: **the cache and the source of truth are two independently-updatable copies of the same fact, and keeping them in sync requires either perfect discipline on every write path (easy to get wrong once, silently) or accepting a bounded staleness window (TTL).** The three real strategies:
1. **Invalidate-on-write** (delete or update the cache key whenever the underlying data changes) — precise, but requires every write path to remember to do it.
2. **TTL-based expiry** — simple, bounded staleness, no discipline required on write paths, but data can be stale for up to the TTL duration even when nothing's wrong.
3. **Event-driven invalidation** (a CDC stream or Outbox-published event, per the Consistency file, triggers cache invalidation as a downstream consumer) — combines precision with decoupling: the write path doesn't need to know the cache exists at all, a separate consumer handles invalidation reactively.

### What should NOT be cached — a real decision, not a leftover category

Data where staleness has a real business/safety cost and the read volume doesn't justify the risk: payment/balance data, driver eligibility right before dispatch (an expired background check must be reflected immediately, not after a TTL), anything where "briefly wrong" causes a real-world harmful action. This is the same reasoning that put `Payments`/`Trips` in the durable relational store rather than the geospatial cache in the Uber track.

---

## 2. Replication — copying data for availability and read scaling

**The problem it solves:** a single database instance is a single point of failure, and a single instance has a ceiling on how many concurrent reads it can serve.

**Leader-Follower (Primary-Replica) replication:** all writes go to one leader; the leader streams its write-ahead log to one or more followers, which apply the same changes and can serve reads.

```mermaid
flowchart LR
    App[App Servers] -->|writes| Leader[(Leader DB)]
    App -->|reads| F1[(Follower 1)]
    App -->|reads| F2[(Follower 2)]
    Leader -->|replication stream| F1
    Leader -->|replication stream| F2
```

**Why this specific shape (one leader, many followers) rather than "any node accepts writes"?** Because accepting writes on multiple nodes independently creates the possibility of **conflicting writes** (two nodes both accept a write to the same row at nearly the same time, with no inherent way to know which should win) — this is a genuinely hard problem (multi-leader/leaderless replication systems like Cassandra/DynamoDB solve it with conflict-resolution strategies such as last-write-wins or vector clocks, at the cost of real complexity). Single-leader replication sidesteps the conflict problem entirely by having one authoritative order of writes — the trade-off is that the leader is a write-throughput ceiling and, without a fast failover mechanism, a temporary availability risk if it goes down.

**Replication lag — the consistency cost of this pattern:** followers apply changes asynchronously (usually), so a follower can be milliseconds to seconds behind the leader. **This is exactly the read-your-writes problem from the Consistency file** — if a user writes to the leader then immediately reads from a lagging follower, they might not see their own change. Fixes: route a user's own post-write reads to the leader for a short window, or use replica lag monitoring to route reads only to sufficiently caught-up followers.

**Why use replicas for reads specifically, and what this does NOT fix:** replicas scale *read* throughput horizontally (add more followers, serve more concurrent reads) — they do NOT scale write throughput (still bottlenecked by the single leader) and do NOT reduce the total data size any single node must store (every follower holds a full copy). For write-throughput and total-size problems, you need partitioning/sharding (below), not more replicas.

---

## 3. Partitioning — splitting one table's data across multiple physical pieces, on one logical database

**The problem it solves:** a single table has grown so large that queries against it (even indexed ones) slow down because the index itself is huge, and maintenance operations (backups, index rebuilds) take too long against the whole table.

**Mechanism:** split rows across partitions using a partition key, e.g., `Messages` partitioned by `Month` — each month's messages live in a physically separate partition, but the database engine presents them as one logical table, and query planners can eliminate partitions that don't match a query's `WHERE` clause ("partition pruning" — a query for "messages from March" never touches the other 11 partitions).

**Why partition by `Month` for messages specifically, and what does picking the wrong key cost you?** Message queries are almost always scoped to a recent, bounded time range (a conversation history view, a search within a date range) — a time-based partition key means most real queries touch only 1-2 partitions instead of the whole table. Picking a poor partition key (e.g., partitioning by a column rarely used in `WHERE` clauses) means most queries still have to scan every partition, giving you the maintenance benefits of partitioning without the query-speed benefit — **the partition key must match your actual query patterns, exactly the same "how will this be queried" discipline used for choosing indexes.**

**Important distinction from sharding:** partitioning still lives within **one database server/instance's storage** (or a tightly coupled cluster) — it solves the "table too big to manage efficiently" problem, not the "one server's total capacity is exceeded" problem. That's sharding.

---

## 4. Sharding — splitting data across independent database SERVERS

**The problem it solves:** the *entire dataset* (or write throughput) has outgrown what any single database server can hold or handle, regardless of how well-indexed or partitioned that one server's data is. This was the explicit trigger named in the Instagram DB chapter: `Users` at 2 billion rows, ~400GB+ before indexes — no single server comfortably holds and serves that with acceptable performance.

**Mechanism:** rows are distributed across multiple independent database servers (shards) based on a **shard key**, and the application (or a routing layer) must know which shard holds a given row before querying.

```mermaid
flowchart TB
    App[App Servers] --> Router{Shard Router<br/>based on UserId}
    Router --> S1[(Shard 1<br/>UserId 1-500M)]
    Router --> S2[(Shard 2<br/>UserId 500M-1B)]
    Router --> S3[(Shard 3<br/>UserId 1B-1.5B)]
```

### Sharding strategies — and the real trade-off each one makes

- **Range-based sharding** (e.g., `UserId 1-500M` → Shard 1) — simple to reason about, but creates **hotspots**: if IDs are roughly sequential and correlate with signup time, the newest shard receives disproportionately more write traffic (all new signups) while older shards sit relatively idle.
- **Hash-based sharding** (`hash(UserId) % numShards`) — spreads writes evenly across shards, avoiding hotspots. **Cost:** range queries ("give me all users who signed up in March") become impossible to answer efficiently — a query like that would have to fan out to every shard, since sequential IDs are no longer co-located.
- **Directory-based sharding** (a lookup service maps each key to its shard explicitly) — most flexible (can rebalance individual keys without a full resharding operation), but introduces a new dependency (the directory service) as a potential bottleneck/single point of failure, and an extra network hop on every query.

**Why the Instagram/Uber Snowflake-ID design (from both DB chapters) matters here specifically:** embedding the shard ID directly inside the generated ID means routing is a pure computation (extract bits from the ID) — no directory lookup needed, avoiding that entire class of extra dependency. This is precisely why that ID design choice was flagged as important early, not just a nice-to-have.

### Resharding — the operational nightmare sharding creates, and why it's named explicitly here

Once data is sharded by a fixed scheme (e.g., hash mod N shards), **adding a new shard later requires moving a large fraction of existing data to rebalance** — with `hash % N`, changing N reshuffles almost everything. **Consistent hashing** is the standard mitigation: it maps both shards and keys onto a ring/hash space such that adding or removing one shard only requires moving the keys that specifically fall in the affected range, not a global reshuffle. This is worth knowing by name specifically because "how do you add a shard without downtime" is a very common Staff-level follow-up question.

### Cross-shard queries and joins — what you lose

Once `Users` is sharded, a query like "find all users who share a mutual friend" or any join spanning rows that might live on different shards becomes fundamentally harder — you either fan out to every shard and merge results in the application (slow, complex), or you denormalize/duplicate data so the query can be answered from one shard alone (the Feed-precomputation pattern is exactly this kind of trade). **This is the real cost of sharding, and it's why sharding is a last resort — reached only after replication and partitioning are insufficient — not a default starting architecture**, echoing the "don't build billion-user architecture on day one" principle.

---

## Summary

- Caching trades staleness risk and storage for latency and reduced source-of-truth load — the read-to-write ratio of the specific data tells you if it's worth it.
- The four caching patterns (aside, read-through, write-through, write-back) each make a different latency/consistency/complexity trade — pick based on the data's actual tolerance for staleness and write-durability lag.
- Replication scales reads and improves availability, but not write throughput or total storage — and introduces replication lag as a real consistency cost.
- Partitioning solves "one table too big to manage" within one server; sharding solves "one server too small" across many — don't reach for sharding to solve a partitioning-shaped problem.
- Shard key choice determines whether you get even load distribution (hash) or efficient range queries (range) — you generally can't have both from the same key.
- Cross-shard joins are the real cost of sharding, which is why it's the last resort in the scaling order, not the first move.

## Interview Questions

**Basic:** What's the difference between cache-aside and write-through caching?
**Intermediate:** Why doesn't adding more read replicas help with write throughput?
**Senior:** Compare range-based and hash-based sharding — when would you pick each?
**Staff:** Design a resharding strategy that avoids moving most of the dataset when adding a new shard.
**Principal:** A query needs to join data that now lives across 5 shards after a resharding. Propose two different fixes and name the trade-off each one makes.
