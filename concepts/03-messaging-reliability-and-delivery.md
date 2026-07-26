# Concepts Reference 3: Messaging, Reliability Patterns, and Traffic Delivery

> Folder: `concepts/`
> This file answers: how do services talk to each other reliably when the network is unreliable, and how does traffic actually get routed from a user's device to the right server?

---

## 1. Synchronous vs. Asynchronous Communication — the first decision, before naming any specific technology

**Synchronous (request/response, e.g., REST/gRPC call)** — the caller blocks (or awaits) until the callee responds. **Why use it:** the caller genuinely needs the result before it can proceed (e.g., "is this username available" during signup — you can't show the signup form's next step without knowing). **The cost:** the caller's availability is now coupled to the callee's availability — if the callee is slow or down, the caller is blocked or fails too.

**Asynchronous (event/message-based)** — the caller publishes a fact ("user was created") and moves on; interested consumers react whenever they get to it. **Why use it:** the caller doesn't need an immediate answer, and — critically — **the caller's availability is decoupled from every consumer's availability.** If the notification service is down, user creation still succeeds; the notification simply gets sent once that service recovers.

**The actual decision rule:** ask "does the current operation need this result to proceed, right now?" If yes → synchronous. If it's a side effect that can happen slightly later without breaking the user's immediate flow → asynchronous. This single question resolves most "REST or Kafka?" debates.

---

## 2. Message Queues vs. Event Streams — two different tools, often confused

### Message Queue (e.g., RabbitMQ, SQS) — point-to-point work distribution

A message is placed on a queue; **one** consumer (among possibly several competing consumers) picks it up and processes it; once processed (acknowledged), it's removed from the queue. **Mental model: a to-do list where each item gets done exactly once, by whoever grabs it first.**

**Why use it:** background job processing where you want work distributed across a pool of workers, and once a job is done, nobody else needs to know about it — e.g., "resize this uploaded image," "send this single push notification."

### Event Stream / Log (e.g., Kafka) — publish-subscribe with durable history

A message (event) is appended to a durable, ordered log (a "topic," split into partitions); **multiple independent consumers** can each read the same event, independently, at their own pace, and the log retains events for a configured period (not removed after one consumer reads it). **Mental model: a newspaper archive — many different readers can read the same edition, each keeping their own bookmark of how far they've read.**

**Why use it over a queue:** when the SAME event needs to trigger independent reactions in multiple, decoupled services — e.g., "user created" needs to trigger email verification (Notification Service), analytics tracking (Analytics Service), and feed initialization (Feed Service) — all independently, without the publisher knowing any of them exist. A queue's "one consumer takes it and it's gone" model can't do this; a stream's "many independent readers, each with their own offset" model is built for exactly this. This is also the mechanism behind the Outbox/CDC pattern from the Consistency file — the durable, replayable log is what lets a new consumer be added later and still catch up on history it missed.

**Ordering guarantee, and its real cost:** Kafka guarantees ordering *within a partition*, not across the whole topic. If you need all events for a given entity (e.g., one user's events) processed in order, you must key the event by that entity ID so all its events land on the same partition — **this is a real design decision with a real trade-off**: too few partitions limits parallelism (fewer partitions = fewer consumers can work in parallel); too many partitions, keyed too granularly, can create imbalanced load if one key is much "hotter" than others (the same hotspot problem as range-based sharding).

---

## 3. Delivery Guarantees — what "reliable" actually means, precisely

Distributed messaging systems offer one of three guarantees, and conflating them is a common, costly mistake:

- **At-most-once** — a message might be lost, but never processed twice. (Fire-and-forget, no retry.)
- **At-least-once** — a message will never be lost, but might be processed more than once (the producer or consumer retries after a timeout, not knowing if the first attempt actually succeeded). **This is what almost all real systems actually provide** — Kafka, SQS, RabbitMQ with acknowledgments all default to this.
- **Exactly-once** — genuinely difficult to guarantee end-to-end across independent systems; where it's offered (e.g., Kafka's transactional producer/consumer APIs within Kafka-to-Kafka pipelines), it comes with real complexity and performance cost, and typically only holds *within* that specific system's boundary, not across arbitrary external side effects (like "send an email exactly once").

**The practical answer, used throughout this course:** design for **at-least-once delivery** (the realistic, achievable guarantee) **plus idempotency at the consumer** (from the Consistency file) — this combination achieves the effect of exactly-once processing without needing the transport layer to solve an extremely hard problem.

---

## 4. Dead Letter Queue (DLQ) — what happens when a message keeps failing

If a consumer repeatedly fails to process a message (a bug, malformed data, a downstream dependency that's permanently down for this specific record), retrying forever either wastes resources or **blocks the whole queue/partition behind one poison message** (especially in ordered-partition systems like Kafka, where a stuck message can block everything behind it on that partition). **Solution:** after N retry attempts, move the message to a separate Dead Letter Queue instead of retrying indefinitely — this unblocks normal processing, and the DLQ becomes a place for engineers to inspect, fix, and manually replay failed messages once the root cause is understood. **Why this matters at the design level, not just ops:** any consumer design that retries "forever" on failure is a latent availability bug waiting to surface in production — DLQ is the explicit, named answer to "what's your plan when a message can never succeed?"

---

## 5. Resilience Patterns — protecting a system from a failing dependency

### Retry (with backoff)

Simple retries are correct for **transient** failures (a momentary network blip) but dangerous if done naively: retrying immediately, repeatedly, against a struggling downstream service **adds more load exactly when it can least handle it** — potentially turning a brief slowdown into a full outage (a "retry storm"). **Exponential backoff** (wait progressively longer between retries: 1s, 2s, 4s, 8s...) plus **jitter** (randomizing the exact wait slightly, so many clients retrying after the same failure don't all retry in synchronized bursts) is the standard fix.

### Circuit Breaker

Tracks failure rate to a specific dependency; once failures exceed a threshold, the breaker **"opens"** — subsequent calls fail immediately (without even attempting the network call) for a cooldown period, then the breaker moves to **"half-open"** and allows a small number of test calls through to check if the dependency has recovered, before fully "closing" again.

**Why this is a different, complementary mechanism to retry, not a replacement for it:** retry handles "this one call might transiently fail, try again"; circuit breaker handles "this dependency is *currently* broken, stop hammering it and fail fast instead" — retrying against an already-down dependency is exactly the retry-storm problem above, and a circuit breaker is what prevents a struggling downstream service from being kept down by a flood of well-intentioned retries from upstream callers. **The concrete payoff:** the calling service fails fast (milliseconds, immediate error) instead of every caller hanging for a full timeout duration against a dependency that's definitely not going to respond — this protects the CALLER's own latency and thread/connection pool from being exhausted waiting on a doomed dependency.

### Bulkhead

Isolates resources (thread pools, connection pools) per dependency, so that one slow/failing dependency can't exhaust resources needed to call other, healthy dependencies. Named after ship bulkheads — a hull breach in one compartment doesn't sink the whole ship. **Concretely:** if `PaymentService` calls both `FraudCheckService` and `NotificationService` using the SAME thread pool, a slow `FraudCheckService` can exhaust all threads waiting on it, leaving none available to call `NotificationService` even though it's perfectly healthy. Separate, bounded thread/connection pools per dependency prevent this cross-contamination.

### Timeouts — the most-forgotten, most load-bearing pattern of all

Every network call needs an explicit timeout. Without one, a caller can hang indefinitely waiting on a dependency that will never respond, which — combined with no bulkhead — is exactly how one failing dependency cascades into exhausting an entire caller's capacity and taking down a service that has nothing structurally wrong with it. **Retry, circuit breaker, and bulkhead all assume timeouts exist** — none of them work without a bounded "how long do I wait before giving up" in the first place.

---

## 6. Load Balancing — routing traffic across many servers

**Layer 4 (Transport layer)** — routes based on IP/port only, doesn't inspect the actual HTTP request. Faster (less to inspect), but can't make routing decisions based on request content (URL path, headers, cookies).

**Layer 7 (Application layer)** — inspects the actual HTTP request (path, headers, cookies) and can route accordingly (e.g., `/api/*` to one service, `/media/*` to another; or route based on a session cookie for sticky sessions). More flexible, slightly more overhead per request.

**Algorithms:**
- **Round robin** — cycle through servers in order. Simple, works well when all servers and all requests are roughly equal in cost.
- **Least connections** — route to whichever server currently has the fewest active connections. Better when request processing time varies significantly (a server stuck on a few slow requests won't keep receiving new ones).
- **Weighted** (round robin or least-connections) — some servers get proportionally more traffic, useful when server capacity is heterogeneous (mixed instance sizes) or during a gradual rollout (canary deployment gets a small weight initially).
- **Consistent hashing** (route based on a hash of some request attribute, e.g., user ID) — ensures the same user consistently reaches the same server, useful for sticky-session scenarios or maximizing per-server cache hit rate (if server-local caching is used, though as noted in the Instagram HLD chapter, statelessness is generally preferred over server-affinity).

**Health checks** are what make load balancing actually protect availability (not just distribute load) — this was the specific mechanism named in the Instagram HLD chapter as the reason a Load Balancer improves availability, not just throughput.

---

## 7. API Gateway — the front door for microservices

A single entry point that sits in front of many backend services, handling cross-cutting concerns ONCE instead of in every service: authentication/token validation, rate limiting, request routing to the correct backend service, response aggregation (combining calls to multiple services into one client-facing response), and often TLS termination.

**Why centralize these concerns instead of each service handling its own auth/rate-limiting?** Consistency (one place to get security policy right, instead of N places to potentially get it wrong) and reduced duplication — but the trade-off is the gateway itself becomes a critical, highly-available piece of infrastructure (if it goes down, everything behind it is unreachable), and it can become a bottleneck or a single team's operational burden if not scaled and owned carefully.

---

## 8. Rate Limiting — protecting a system from too much traffic (intentional or not)

**Why it's needed:** protects against abusive clients (scraping, brute-force login attempts), protects against a legitimate client's bug (a retry loop gone wrong), and protects shared infrastructure from being overwhelmed by one noisy consumer at the expense of others.

**Algorithms, and the real difference between them:**
- **Fixed window** — count requests in a fixed time window (e.g., 100/minute, resetting exactly on the minute). Simple, but allows a burst of 200 requests right at the window boundary (100 at 0:59, 100 at 1:00) — a real gap in the guarantee.
- **Sliding window** — counts requests in a rolling window ending "now," avoiding the boundary-burst problem, at the cost of needing to track more granular request timestamps (more memory/computation).
- **Token bucket** — a bucket holds tokens, refilled at a steady rate; each request consumes a token, requests are rejected when the bucket is empty. **Why this is often preferred:** it naturally allows brief bursts (up to the bucket's capacity) while still enforcing a steady-state average rate — closer to how real traffic actually behaves (bursty, not perfectly uniform) than fixed/sliding window.
- **Leaky bucket** — requests are queued and processed at a constant, steady rate regardless of arrival burstiness — smooths bursts out entirely rather than allowing them, useful when the downstream system genuinely cannot handle bursts at all (must be fed at a fixed rate).

---

## 9. CDN (Content Delivery Network) — moving static content physically closer to users

**The problem it solves:** a user in Mumbai requesting an image stored on a server in Virginia pays the full round-trip network latency of that physical distance, every single time, for content that doesn't even change per-request. A CDN caches that content on edge servers geographically distributed close to users, so the Mumbai user's request is served from a nearby edge node instead of crossing the globe.

**What belongs on a CDN, and why:** content that's the same for every user and changes infrequently — images, videos, JS/CSS bundles, and (with appropriate short TTLs) even some API responses that are identical across users. **What does NOT belong on a CDN:** personalized, frequently-changing, or sensitive-per-request data (a user's private feed, account balance) — caching that at an edge node either serves the wrong user's data to someone else (a genuine security bug class if cache keys aren't scoped correctly) or provides no benefit since it's rarely re-requested identically.

**Cache invalidation on a CDN** faces the exact same hard problem named in the Caching section, made harder by physical distribution (an invalidation now has to propagate to potentially hundreds of edge locations) — this is why CDN-cached assets are frequently versioned by filename/hash (`app.a3f9c1.js`) rather than invalidated in place: a new version gets a new URL, so there's nothing to invalidate, only a new cache entry to populate on first request, and the old one simply expires naturally via TTL.

---

## Summary

- Choose sync vs. async by asking whether the current operation needs the result to proceed right now.
- Queues distribute work to one consumer each; streams let many independent consumers each read the full event history at their own pace — pick based on whether one or many parties need to react.
- At-least-once delivery plus consumer-side idempotency is the practical, achievable substitute for genuinely hard end-to-end exactly-once guarantees.
- DLQ, retry-with-backoff, circuit breaker, bulkhead, and timeouts are complementary, not redundant — each protects against a different specific failure mode, and most assume timeouts exist as a foundation.
- Load balancer algorithm choice depends on request-cost uniformity; health checks are what convert load balancing into an availability mechanism, not just a distribution one.
- Rate limiting algorithm choice depends on whether bursts should be allowed (token bucket) or smoothed away entirely (leaky bucket).
- CDNs help content that's identical across users and infrequently changing; versioned URLs sidestep the cache-invalidation problem entirely for such assets.

## Interview Questions

**Basic:** What's the difference between a message queue and an event stream?
**Intermediate:** Why does a circuit breaker exist if retries with backoff already handle transient failures?
**Senior:** Design a rate limiter for a public API using the token bucket algorithm, including how you'd handle a distributed (multi-instance) rate limiter.
**Staff:** A downstream payment service is timing out intermittently. Walk through which resilience patterns you'd apply, in what order, and why each one alone is insufficient.
**Principal:** Design the ordering guarantee strategy for a Kafka-based order-processing pipeline where all events for one order must be processed in order, without creating a hotspot on any single partition.
