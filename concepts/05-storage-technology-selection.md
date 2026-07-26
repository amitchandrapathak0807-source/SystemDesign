# Concepts Reference 5: Choosing the Right Storage Technology

> Folder: `concepts/`
> This file answers: given a piece of data, which storage technology actually fits its access pattern — and why "just use Postgres for everything" or "just use whatever's trendy" are both wrong defaults.
> This expands on the decision table sketched in `instagram/03-hld/Chapter20.md` with the underlying reasoning, not just the category labels.

---

## The one question that decides everything

Before naming a technology, answer: **for this specific piece of data, what is the query pattern, the consistency requirement, and the scale?** Every storage technology is a bet on a specific combination of these three. Picking technology first and forcing your data into it is backwards — this is the same discipline used throughout the DB chapters: identify the access pattern, THEN pick the structure.

---

## 1. Relational (SQL Server, PostgreSQL, MySQL)

**What it's actually optimized for:** data with real relationships that must stay consistent (foreign keys enforced), transactions that must be atomic across multiple rows/tables, and queries that aren't fully known in advance (ad-hoc joins, aggregations, filtering on arbitrary columns via indexes).

**Why it's the right default for `Users`, `Posts`, `Trips`, `Payments` (as used throughout both case studies):** these entities have real referential relationships (a post belongs to a user; a trip references a rider and a driver), need ACID guarantees for correctness-critical operations (a payment must not be partially applied), and are queried in varied, evolving ways as the product grows (you can't always predict every query shape in advance — a flexible query language matters).

**Where it breaks down:** horizontal write scaling is hard (sharding is a real operational burden, as covered in the Caching/Scaling file) — a relational database is not the right choice for data whose write volume is extreme and whose relationships are minimal (this is exactly why Uber's live location data was moved OUT of the relational store in the HLD chapter).

---

## 2. Key-Value / In-Memory Stores (Redis, Memcached)

**What it's optimized for:** extremely fast reads/writes of data addressed by a single key, held in memory. Redis specifically extends beyond plain key-value with rich data structures (sorted sets, hashes, geospatial commands, pub/sub) that map directly onto common problems without needing to build that logic in application code.

**Why it's the right choice for caching, sessions, counters, presence ("who's online"), and — as shown in the Uber HLD chapter — live geospatial data specifically:** the access pattern is "give me this exact thing, fast," durability requirements are relaxed (data is either a disposable cache of a durable source, or inherently short-lived like a location ping), and in-memory access is what delivers the sub-millisecond latency these use cases need.

**Where it breaks down:** it is not a system of record for data that must survive a crash without loss and must support complex relational queries — using Redis as your ONLY store for `Payments` would be a serious mistake; using it as the primary store for ephemeral, self-correcting data (like a location ping that updates every few seconds) is a deliberate, justified choice, not a shortcut.

---

## 3. Document Databases (MongoDB, DynamoDB in document mode)

**What it's optimized for:** data that's naturally hierarchical/nested and typically read/written as a whole unit, where the schema varies between records or evolves frequently, and where you're willing to trade strict relational integrity for flexibility and horizontal write scalability.

**When this is genuinely the better choice over relational:** a product catalog where different product categories have wildly different attribute sets (a book has an ISBN and page count; a TV has screen size and resolution) — forcing this into a rigid relational schema means either a huge sparse table or an awkward EAV (Entity-Attribute-Value) pattern; a document store lets each record's shape vary naturally. Also strong for data that's always accessed as a complete object with no need for cross-object joins (a fully-formed "order" document containing its line items inline, if line items are never queried independently of their parent order).

**Where it breaks down:** when you frequently need to query/join ACROSS documents in ways not anticipated by how you nested the data, or when strict, enforced relationships (real foreign key integrity) matter more than flexibility — document stores generally push referential integrity enforcement into application code instead of the database engine, which is a real cost, not a neutral trade.

---

## 4. Wide-Column Stores (Cassandra, HBase, Bigtable)

**What it's optimized for:** massive write throughput, horizontal scalability across many commodity nodes with no single leader bottleneck (typically leaderless/multi-leader replication, per the Consistency file), and read patterns that are known in advance and modeled directly into the table's key structure (you design the table around the query, not the other way around — a significant mental shift from relational modeling).

**Why this class of database exists at all, given relational databases can also be sharded:** Cassandra-style databases are built from the ground up assuming multi-node distribution and eventual consistency (BASE, not ACID) as the DEFAULT, not an afterthought bolted onto a fundamentally single-node design — this makes them dramatically better suited to write-heavy, massive-scale time-series-like data (sensor readings, activity feeds, message history at extreme scale) where a relational database's sharding story starts to strain.

**Where it breaks down:** ad-hoc queries not matching the pre-modeled access pattern are often outright impossible or extremely inefficient (there's typically no general-purpose query planner doing arbitrary joins) — you must know your query patterns up front and design the schema around them, which is a real constraint, not just a learning curve.

---

## 5. Graph Databases (Neo4j, Amazon Neptune)

**What it's optimized for:** data where the RELATIONSHIPS between entities are the primary thing being queried, especially multi-hop relationships ("friends of friends who also follow this hashtag") — relational databases CAN model this (via junction tables and joins) but performance degrades badly as hop-count increases (each additional hop is another join); graph databases are built to traverse relationships natively and efficiently regardless of hop depth.

**Why this matters for a social platform specifically:** Instagram's `Followers` table (from the Instagram DB chapter) works fine for "who does this user follow" (one hop), but a query like "suggest people you might know" (friends-of-friends, weighted by mutual connections) is exactly the multi-hop pattern where a dedicated graph database or graph-processing layer becomes worth the added operational complexity, once that specific feature's query pattern demands it — not from day one.

**Where it breaks down:** not a general-purpose transactional store — you wouldn't put `Payments` or `Users`' core profile data here; it's typically used ALONGSIDE a relational store, purpose-built for the specific relationship-heavy queries, fed by events from the primary system of record (same CDC/event-driven pattern from the Consistency file).

---

## 6. Search Engines (Elasticsearch, OpenSearch)

**What it's optimized for:** full-text search (relevance ranking, fuzzy matching, typo tolerance), faceted filtering, and autocomplete — none of which a relational database's B-tree indexes are built for. A relational `LIKE '%query%'` search is a full table scan in disguise and has no concept of relevance ranking at all.

**Why it explicitly does NOT own business data (as flagged directly in Chapter20.md):** a search engine is fundamentally an **index**, not a system of record — it's optimized for read-side query flexibility (search relevance) at the cost of weaker consistency and transactional guarantees than a relational database offers. **The correct architecture:** the relational database (or whichever store owns the entity) remains the source of truth; a search index is populated as a downstream, eventually-consistent copy (via CDC or events, per the Consistency file) — meaning a search result can be briefly stale relative to the source of truth, which is an acceptable trade for search's specific value (finding things by relevance) and is exactly the reasoning behind Chapter20.md's note that Search "does NOT own business tables."

---

## 7. Object Storage (S3, Azure Blob Storage)

**What it's optimized for:** large, immutable binary files (images, videos, backups) at very low cost per GB, with high durability (often 99.999999999% — "11 nines" — via automatic multi-copy/erasure-coded replication), accessed by key, NOT by complex query.

**Why binary files never belong inside a relational database (a rule stated directly in both the Instagram and general references):** relational databases are optimized for row-level transactional access and indexing structured, queryable columns — storing multi-megabyte binary blobs inline bloats the database's storage engine, slows backups (now moving huge binary payloads, not just structured data), and provides zero benefit since you never query INTO the contents of an image via SQL. The correct pattern (used in the Instagram `Media` table): the database stores only METADATA (a `StoragePath` pointing to the object storage location, dimensions, checksums) — the actual bytes live in object storage, typically served to users via a CDN in front of it (per the Messaging/Delivery file) rather than directly.

---

## 8. Time-Series Databases (InfluxDB, TimescaleDB, Prometheus's storage engine)

**What it's optimized for:** data that's fundamentally a sequence of timestamped measurements (metrics, sensor readings, IoT data), with query patterns centered on time-range aggregation ("average CPU usage per 5-minute bucket over the last 24 hours") and typically write-once, rarely-updated data with a defined retention/rollup policy (raw data kept briefly, aggregated summaries kept longer).

**Why a dedicated time-series store beats a general relational table for this shape:** it's built-in behavior to automatically downsample old data (rollup) and expire it (retention) — doing this manually via scheduled jobs against a relational table is exactly the kind of operational burden a purpose-built engine removes, and its storage format (columnar, compressed by time-adjacent similarity) is dramatically more space-efficient for this specific access pattern than a general-purpose row store.

---

## 9. Event Log (Kafka) — worth naming explicitly as NOT a database, despite sometimes being used data-store-like

As flagged directly in Chapter20.md: Kafka is fundamentally an **event log**, not a queryable database — data is retained for a configured duration and read sequentially by consumers tracking their own offset, not queried by arbitrary predicate (`WHERE`). Some architectures do use Kafka (with compacted topics) as a lightweight source-of-truth for specific narrow use cases (e.g., the latest state of a key), but this is a specialized pattern, not a general substitute for a real database — full treatment of its actual role (event streaming, Outbox/CDC transport) is in the Messaging/Reliability file.

---

## Decision Framework — putting it together

For any given entity/data, work through these questions in order:

1. **Does this data have real relationships that must stay consistent, and does it need transactional (ACID) guarantees?** → Relational.
2. **Is the access pattern "fetch by exact key, extremely fast, tolerant of some staleness/loss"?** → Key-value/in-memory (Redis).
3. **Does the data's shape vary a lot between records, or is it always read/written as one nested unit?** → Document store.
4. **Is write volume extreme, at a scale where even sharded relational struggles, with well-known query patterns?** → Wide-column store.
5. **Is the PRIMARY query pattern multi-hop relationship traversal?** → Graph database (usually alongside, not instead of, a relational store).
6. **Does this need full-text search or relevance ranking?** → Search engine, fed from the real source of truth.
7. **Is this a large, immutable binary file?** → Object storage, metadata only in the database.
8. **Is this a timestamped measurement with time-range aggregation as the main query?** → Time-series database.
9. **Does this need to notify multiple independent, decoupled consumers of a fact?** → Event log (Kafka) — not a database at all.

**The meta-lesson, tying back to the very first Instagram chapter:** none of these are "better" in the abstract — each is a bet on a specific access pattern, consistency need, and scale profile. A real system (as shown in the Instagram/Uber "Complete Data Architecture" diagrams) uses SEVERAL of these simultaneously, each for the specific slice of data whose actual requirements it matches — the skill isn't memorizing which technology is "best," it's correctly diagnosing each entity's real requirements and routing it accordingly.

---

## Summary

- Every storage technology is a bet on a specific combination of query pattern, consistency need, and scale — pick by diagnosing the data, not by trend or habit.
- Relational databases remain the right default for data with real relationships and correctness-critical transactions.
- Redis/key-value stores win when the access pattern is "exact key, extremely fast, tolerant of staleness."
- Document stores win when schema varies per record or data is always accessed as one nested unit.
- Wide-column stores win at write scales where even sharded relational databases struggle, with pre-known query patterns.
- Graph databases win specifically for multi-hop relationship queries, usually alongside a relational source of truth.
- Search engines are downstream indexes fed from a real system of record, never the system of record themselves.
- Object storage holds binary files; databases hold only metadata pointing to them.
- Real systems combine several of these — the skill is correct diagnosis per entity, not picking one technology for everything.

## Interview Questions

**Basic:** Why shouldn't you store images directly in a SQL database?
**Intermediate:** When would you choose a document database over a relational one, concretely?
**Senior:** Design the data flow that keeps an Elasticsearch index in sync with a relational source of truth, and explain the consistency trade-off involved.
**Staff:** A feature needs "friends of friends" suggestions at scale. Argue for or against introducing a graph database versus solving it with the existing relational store.
**Principal:** Given a completely new entity with unknown future query patterns, walk through how you'd decide its storage technology today versus deferring the decision, and what signals would tell you it's time to revisit.
