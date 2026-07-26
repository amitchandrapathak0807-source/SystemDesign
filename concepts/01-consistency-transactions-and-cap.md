# Concepts Reference 1: Consistency, Transactions, and the CAP Theorem

> Folder: `concepts/` — system-agnostic reference material. Referenced from both `instagram/` and `uber/` tracks wherever a chapter says "full treatment in the Concepts reference."
> This file answers: when multiple copies of data exist across machines, what guarantees can you actually make about what a reader sees, and what happens when the network breaks?

---

## 1. ACID — what a single database transaction promises you

ACID is not a checklist, it's four separate guarantees, and knowing which one is doing the work in a given bug report is the actual skill.

- **Atomicity** — a transaction either fully happens or fully doesn't. If you debit one account and credit another, and the process crashes between the two statements, atomicity guarantees you never end up with money debited but not credited. Mechanically: the database journals the change and only makes it visible after a `COMMIT`; a crash mid-transaction triggers rollback on restart.
- **Consistency** (the "C" in ACID, NOT the same "consistency" as in CAP — this is a genuinely different concept and the name collision confuses people constantly) — a transaction moves the database from one valid state to another, respecting all constraints (foreign keys, unique indexes, check constraints). This is *your* schema's rules being enforced, not a distributed-systems property.
- **Isolation** — concurrent transactions don't see each other's uncommitted changes. This has *levels* (below), because full isolation is expensive and most workloads don't need it.
- **Durability** — once committed, data survives a crash. Mechanically: write-ahead log flushed to disk before acknowledging the commit.

### Isolation levels — why this is a real trade-off, not just "pick the strictest"

| Level | Prevents | Allows | Cost |
|---|---|---|---|
| Read Uncommitted | Nothing | Dirty reads (see uncommitted data from another transaction) | Cheapest, rarely used |
| Read Committed | Dirty reads | Non-repeatable reads (same query, different result, within one transaction) | SQL Server/PostgreSQL default |
| Repeatable Read | Dirty + non-repeatable reads | Phantom reads (new rows matching your `WHERE` appear on re-query) | MySQL/InnoDB default |
| Serializable | Everything | Nothing — transactions behave as if run one at a time | Most expensive: heavy locking or retry-on-conflict |

**Why not just always use Serializable?** Because it either locks broadly (blocking concurrent transactions, hurting throughput) or, in optimistic implementations, aborts and retries transactions under contention — both cost real latency and throughput. **The rule: pick the loosest isolation level that still prevents the specific anomaly your business logic actually cares about.** A dashboard read doesn't need Serializable. A financial ledger transfer often does, or uses explicit row locking (`SELECT ... FOR UPDATE`) instead of blanket Serializable everywhere.

---

## 2. BASE — the alternative philosophy for distributed systems

ACID assumes one database, one machine (or a tightly-coordinated cluster acting like one). Once data is genuinely distributed across independent nodes, enforcing full ACID across all of them requires expensive coordination (see 2PC below) that kills availability and latency. **BASE** is the pragmatic alternative used by most large-scale distributed stores (Cassandra, DynamoDB, and — as seen in the Uber track — the geospatial store):

- **Basically Available** — the system responds (maybe with stale data) rather than refusing to answer.
- **Soft state** — the state of the system may change over time even without new input (as replicas converge).
- **Eventual consistency** — if no new writes occur, all replicas will *eventually* converge to the same value.

**Why choose BASE over ACID for a given piece of data?** Not because it's "modern" — because the *business* can tolerate temporary staleness for that specific data, in exchange for higher availability and lower latency under partition. This is exactly the reasoning used in the Uber HLD chapter for live driver location: a location read that's 2 seconds stale is fine; the trade for that leniency is a system that never blocks on cross-node coordination.

---

## 3. CAP Theorem — what you're actually forced to choose between

**Statement:** in a distributed system, when a **network partition (P)** occurs (some nodes can't talk to others — and at scale, this WILL happen: cable cuts, switch failures, regional outages), you must choose between:

- **Consistency (C)** — every read receives the most recent write, or an error. All nodes agree.
- **Availability (A)** — every request receives a (non-error) response, even if it might not be the most recent write.

You cannot have both during a partition. This is a proven theorem, not a guideline — during a partition, a node that can't confirm it has the latest data must choose: **answer anyway (risk staleness = choose A)**, or **refuse to answer until it can confirm (risk downtime = choose C)**.

**Common misconception to correct explicitly:** CAP is NOT "pick 2 of 3" as a permanent architecture-wide choice. Partition tolerance isn't optional in a real distributed system (partitions happen whether you want them to or not) — so the real choice is **C vs. A, and only during an actual partition.** Outside of a partition, a well-designed system can offer both. This is precisely why PACELC (below) is the more useful framework for actual design decisions.

**Concrete examples from the two case studies:**
- Uber's geospatial location store choosing **A over C**: if a node can't confirm it has the freshest location for a driver, it's better to answer with a slightly stale location than to refuse to match a rider with any driver at all.
- A banking ledger choosing **C over A**: it's better to reject a transaction than to risk a double-spend from reading a stale balance.

---

## 4. PACELC — the more complete, more useful framework

CAP only describes behavior *during a partition*. PACELC extends it: **"if Partitioned, choose Availability or Consistency; Else (normal operation, no partition), choose Latency or Consistency."**

This second half matters enormously in practice, because **partitions are rare, but the latency/consistency trade-off is happening on every single request, all the time.** A system that insists every read must go to a leader node (for strong consistency) pays a latency cost on every read, always — not just during partitions. A system that allows reads from any replica (lower latency) accepts some staleness risk, always.

**Why this reframes the earlier design decisions correctly:** Uber's geospatial store isn't just "PA" during partitions — it's "PA/EL" essentially always: available and low-latency, trading consistency both during partitions AND in normal operation, because that trade is the right one for that data continuously, not just as a partition-response strategy.

---

## 5. Consistency Models — the actual spectrum between "strong" and "eventual"

"Eventual consistency" is often used as if it's one thing. It isn't — there's a real spectrum, and picking the right point on it (not just "strong vs. eventual") is the actual design skill:

- **Strong consistency** — every read sees the latest write, globally, immediately. Requires coordination (consensus, or routing all reads to one leader).
- **Read-your-writes consistency** — a user always sees their OWN writes immediately, even if other users might briefly see stale data. (E.g., after you edit your Instagram bio, YOUR next profile view shows the update, even if it takes a few seconds to propagate to a friend viewing your profile from a different replica.) Achieved by routing a user's own reads to the same node/replica that handled their write, or via session tokens that pin reads to a sufficiently up-to-date replica.
- **Monotonic reads** — once you've seen a value, you never see an older value on a subsequent read (prevents the confusing experience of a comment "disappearing" after you already saw it, because a later read hit a lagging replica).
- **Causal consistency** — if event A causally influenced event B (e.g., a comment reply to another comment), every observer sees A before B — but unrelated events can be seen in any order.
- **Eventual consistency** — the weakest useful guarantee: given enough time with no new writes, replicas converge. No ordering or recency guarantee in the meantime.

**Why this matters for interviews at the Staff+ level:** "we'll use eventual consistency" is an incomplete answer. The strong answer names which *specific* model fits the feature — e.g., "the bio-edit flow needs read-your-writes consistency, not full strong consistency, because only the editing user needs to see their change immediately."

---

## 6. Distributed Transactions — when a single ACID transaction isn't possible

Once data ownership is split across services/databases (as established in both the Instagram and Uber tracks — one service, one database), a business operation that spans multiple services (e.g., "complete a trip" touches `Trips`, `Payments`, and driver earnings) can no longer use a single database transaction. Three real patterns solve this, each with a real trade-off:

### Two-Phase Commit (2PC)

A coordinator asks all participants to "prepare" (lock resources, promise they CAN commit), waits for all to agree, then tells everyone to "commit." **Why it's rarely used at scale:** it's blocking — if the coordinator crashes after the prepare phase, participants hold locks indefinitely waiting for a resolution, and it doesn't tolerate partition well at all (directly in tension with the Availability side of CAP). Mentioned here mainly so you can correctly explain *why* it's avoided in modern distributed architectures, not because you should reach for it.

### Saga Pattern

Break the operation into a sequence of local transactions, each in its own service, each with a defined **compensating transaction** to undo it if a later step fails. Example: "complete a trip" = (1) mark trip completed in `Trips`, (2) charge rider in `Payments`, (3) credit driver earnings. If step 3 fails, a compensating action reverses step 2 (refund) and possibly step 1 (mark trip as failed-settlement, not silently completed).

**Why choose Saga over 2PC?** No long-held locks across services, no blocking coordinator — each step commits locally and independently, which preserves availability. **The cost:** you must design a compensating action for every step, and the system is briefly in an inconsistent intermediate state (trip marked complete, payment not yet processed) — this is BASE-style eventual consistency applied to business workflows, not just data replication.

### Outbox Pattern — solving "how do I atomically update my DB AND publish an event"

A very common, specific problem: a service updates its own database AND needs to notify other services (e.g., publish a Kafka event) — but writing to the database and publishing to Kafka are two separate systems, so you can't wrap both in one transaction. If you write to the DB first and the process crashes before publishing, the event is lost silently; if you publish first and the DB write fails, other services react to something that never actually happened.

**Solution:** write the event into an `Outbox` table **in the same local database transaction** as the business data change (this part IS a normal ACID transaction, one database). A separate background process (or CDC — see below) reads unpublished rows from `Outbox` and publishes them to Kafka, marking them published after success. **Why this works:** the risky, hard-to-make-atomic step (publish to an external system) is decoupled from the atomic part (the local DB write), and the background publisher can safely retry since publishing is naturally idempotent-izable (see below).

### Change Data Capture (CDC)

Instead of a background poller reading the `Outbox` table, CDC tools (e.g., Debezium) tail the database's own write-ahead log/transaction log directly and stream every change as an event. **Why this is often preferred over polling the outbox table:** lower latency (near real-time instead of poll-interval delay), and it doesn't add polling read load to the primary database. It's also how many systems implement **cache invalidation** and **search-index updates** downstream of a primary database, without the primary service needing to know those consumers exist.

---

## 7. Idempotency — why retries are unsafe without it, and how to make them safe

In a distributed system, a client (or a retry mechanism, or the Saga/Outbox publisher above) will sometimes not know whether a request it sent actually succeeded (timeout, network blip) — and the correct, safe response to "I'm not sure if that worked" is **retry**. But retrying a non-idempotent operation (e.g., "charge the rider $12") can charge them twice.

**Idempotency key pattern:** the client generates a unique key per logical operation (e.g., a GUID for "this specific charge attempt") and sends it with the request. The server checks: "have I already processed this exact idempotency key?" — if yes, return the original result without re-executing the operation; if no, execute it and record the key with its result. This turns "at-least-once delivery" (the only guarantee most distributed messaging actually offers, as covered in the Messaging file) into an effective "exactly-once processing" outcome at the business-logic layer, without needing the transport itself to guarantee exactly-once (which is extremely hard to do generally).

---

## Summary

- ACID's four guarantees are separable — isolation level specifically is a real, tunable trade-off, not a fixed property.
- BASE trades strict consistency for availability/latency, and is the right choice specifically where the business can tolerate temporary staleness.
- CAP only describes partition-time behavior; PACELC captures the latency/consistency trade-off that's active on every single request, not just during partitions.
- "Eventual consistency" is a spectrum (read-your-writes, monotonic reads, causal, fully eventual) — name the specific model your feature actually needs.
- Cross-service transactions use Saga (compensating actions) instead of 2PC (blocking, availability-hostile) at scale; Outbox/CDC solve the "atomically update DB and publish an event" problem specifically.
- Idempotency keys are what make retries safe under at-least-once delivery guarantees.

## Interview Questions

**Basic:** What's the difference between the "C" in ACID and the "C" in CAP?
**Intermediate:** Why can't a distributed system guarantee both consistency and availability during a partition?
**Senior:** Design the Outbox pattern for a service that must update its database and publish a Kafka event atomically.
**Staff:** Explain PACELC and why it's a more complete framework than CAP for everyday design decisions (not just partition scenarios).
**Principal:** Design a Saga for a 4-step cross-service workflow, including every compensating transaction, and identify the window where the system is observably inconsistent.
