# HLD Chapter 1: Single Server → 3-Tier (User Signup & Profile)

> Folder: `instagram/03-hld/`
> Scope: only the signup + profile-read/update flow built in `02-lld/01-user-service-lld.md`, on top of the `Users` table from `01-database-design/01-users-table.md`.
> This is the *first* rung of the scaling ladder (100 → 1,000 users). Load balancers, read replicas, Redis, CDN each get introduced only once the specific problem they solve actually shows up — not preemptively.

---

## Step 1: The Simplest Possible Architecture (100 users)

```mermaid
flowchart LR
    Client[Mobile / Web Client] -->|HTTPS| Server[Single App Server<br/>ASP.NET Core API]
    Server -->|TCP| DB[(SQL Server<br/>Users table)]
```

One process, one database, running on one machine (or one VM). `UserController` → `UserService` → `SqlUserRepository` → `Users` table, exactly as built in the LLD chapter, deployed as a single ASP.NET Core process talking to a single SQL Server instance, possibly even on the same box.

**Why start here, and why is this actually fine at 100 users?**

Because at 100 users, the entire `Users` table fits in RAM, every query is a fast indexed lookup, and total request volume is maybe a few requests per second. **Every distributed-systems problem we're about to introduce (replication lag, cache invalidation, partition tolerance) is a solution to a scale problem that does not exist yet at this size.** Introducing them now would be pure complexity tax with zero benefit — the same discipline as not adding CQRS in the LLD chapter before it's earned.

**What does exist even at this stage, and must not be skipped:**

- **HTTPS**, always, not "add later" — credentials and PII (email, phone) transit this connection from day one.
- **Parameterized queries** (from the LLD chapter) — SQL injection isn't a "scale" problem, it's a correctness/security problem that exists at 1 user just as much as at 1 billion.
- **The `Users` table design itself** (Snowflake IDs, soft delete, filtered unique indexes) — these cost nothing extra to have right from the start and are exactly the things that are brutally expensive to retrofit later (as flagged repeatedly in the DB chapter). **This is the core lesson of this rung: some decisions are cheap now and expensive later (schema shape, key types) — get those right immediately. Other decisions are expensive now and unnecessary later (horizontal scaling infra) — defer those.** Learning to tell these two categories apart is most of what "architectural judgment" actually is.

---

## Step 2: What Breaks First, and Why (100 → 10,000 users)

At 100 users, one process handles everything: serving HTTP, running business logic, and — implicitly — being a single point of failure. Let's trace exactly what breaks as usage grows, in the order it actually breaks, not the order a diagram usually lists components.

### Break #1: The app server process itself is a single point of failure

If that one process crashes (unhandled exception, OOM, a bad deploy), **100% of users are down**, including the ability to sign up or view any profile. At 100 users this might be tolerable (you get paged, you restart it in 2 minutes). At 10,000 users, with real traffic during your restart window, this is now a real incident with real user impact.

**Why not fix this by "just being more careful with deploys"?** Because process crashes aren't only caused by bad deploys — hardware failure, OS-level issues, memory leaks under load, and traffic spikes causing OOM are all inevitable at any real scale. You cannot code your way out of a single machine eventually failing; you need **redundancy**, not just better code.

### Break #2: One physical machine has a hard ceiling on concurrent connections and CPU

`SqlUserRepository` opens a DB connection per request (pooled, but pooled *within* one process). One app server process, no matter how well-written, has a ceiling on concurrent request handling — thread pool exhaustion, socket limits, CPU cores. At 10,000 users with realistic concurrent request patterns (signups, profile views, bio edits all happening simultaneously), a single instance starts queuing requests, and latency climbs.

### The fix for both: horizontal scaling + a Load Balancer

```mermaid
flowchart LR
    Client[Clients] -->|HTTPS| LB[Load Balancer]
    LB --> App1[App Server 1]
    LB --> App2[App Server 2]
    LB --> App3[App Server 3]
    App1 --> DB[(SQL Server<br/>Users table)]
    App2 --> DB
    App3 --> DB
```

**Why does adding more app servers solve Break #1 (single point of failure)?** Because the Load Balancer performs **health checks** — if `App2` crashes or stops responding, the LB stops routing traffic to it within seconds, and the other two instances absorb the load. Users experience, at worst, a failed retry, not a full outage. This is the actual mechanism, not "redundancy" as a buzzword — it's specifically the health-check-driven traffic rerouting that delivers the availability improvement.

**Why does this solve Break #2 (throughput ceiling)?** Because request handling capacity now scales roughly linearly with the number of app server instances (each handles a fraction of total traffic) — this is **horizontal scaling**, and it's why the app layer was deliberately designed to be **stateless** in the LLD chapter (no in-memory session data, no server-affinity requirements; `Scoped` DI lifetimes are per-request, not per-server). A stateless service is a *precondition* for this to work at all — if `UserService` cached per-user state in server memory, the Load Balancer would need "sticky sessions," which reintroduces a form of single-point-of-failure per user and complicates deployment. **This is why "keep the app layer stateless" is stated as a rule in nearly every HLD discussion — now you've seen the concrete mechanism that rule protects.**

**What does the Load Balancer actually do, mechanically?**

- Terminates (or passes through) HTTPS.
- Distributes incoming requests across healthy app servers — commonly round-robin, least-connections, or weighted, depending on the LB.
- Removes unhealthy instances from rotation via periodic health-check pings (e.g., `GET /health`).
- Becomes, itself, a component that needs redundancy at higher scale (we'll address LB-level single-point-of-failure in a later HLD chapter, once DNS/multi-region topics are relevant — flagging it now so it's not forgotten, not solving it prematurely).

### Break #3 (not yet, but named so you see it coming): the database itself

Notice the diagram above still has **one** SQL Server instance behind three app servers. At 10,000 users this is still fine — the database was never the bottleneck at this stage, the app tier was. **This is an important architectural reading skill: identify which tier is actually under load before "fixing" a tier that isn't the problem.** Scaling the database (read replicas, connection pooling tuning, eventually sharding) becomes necessary only once `Users` read/write volume itself is the constraint — that's the next chapter (`02-load-balancer-and-read-replicas.md`), because at this population size, adding a read replica would be solving a problem you don't have yet, at the cost of a new problem you would have (replication lag, "why did my just-created profile not show up on the next request").

---

## Architecture So Far: The 3-Tier Shape

```mermaid
flowchart TB
    subgraph Tier1["Presentation Tier"]
        Client[Mobile / Web Client]
    end
    subgraph Tier2["Application Tier"]
        LB[Load Balancer]
        App1[App Server 1<br/>Controller → Service → Repository]
        App2[App Server 2<br/>Controller → Service → Repository]
        App3[App Server 3<br/>Controller → Service → Repository]
    end
    subgraph Tier3["Data Tier"]
        DB[(SQL Server<br/>Users table)]
    end

    Client -->|HTTPS| LB
    LB --> App1
    LB --> App2
    LB --> App3
    App1 -->|Parameterized SQL| DB
    App2 -->|Parameterized SQL| DB
    App3 -->|Parameterized SQL| DB
```

**Why is this specifically called "3-tier" and why does the boundary matter?**

Each tier has a distinct reason to scale, fail, and deploy independently:

- **Presentation tier** (the client) — scales itself; you don't provision infrastructure for it.
- **Application tier** — stateless, horizontally scalable, holds business logic (everything built in the LLD chapter).
- **Data tier** — stateful, scales differently (harder — you can't just add more DB instances and round-robin writes to them without a consistency strategy), and is the tier we deliberately have NOT touched yet.

The value of naming these tiers explicitly is that it tells you **where a given fix belongs.** "Requests are slow" could be an app-tier problem (not enough instances) or a data-tier problem (slow query, missing index, connection pool exhaustion) — and the fix, cost, and risk profile are completely different depending on which tier is actually at fault. Conflating the tiers is how people end up adding app servers to fix a database bottleneck (no effect) or adding a cache to fix an app-tier CPU bottleneck (no effect).

---

## Sequence: What Actually Happens on Signup

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load Balancer
    participant App as App Server (any instance)
    participant Svc as UserService
    participant Repo as SqlUserRepository
    participant DB as SQL Server

    C->>LB: POST /users {username, email}
    LB->>App: routes to healthy instance
    App->>Svc: CreateUserAsync(command)
    Svc->>Repo: ExistsByUsernameAsync(username)
    Repo->>DB: SELECT 1 FROM Users WHERE Username=@u
    DB-->>Repo: not found
    Svc->>Svc: User.Create(id, username, email) — validates invariants
    Svc->>Repo: InsertAsync(user)
    Repo->>DB: INSERT INTO Users (...)
    DB-->>Repo: unique index enforces atomicity
    Repo-->>Svc: success
    Svc-->>App: UserDto
    App-->>LB: 201 Created
    LB-->>C: 201 Created
```

This is worth walking through once end-to-end so the HLD boxes and the LLD classes stop feeling like two separate worlds — every box in the flowchart above is a real class you already wrote in the LLD chapter, and every arrow is a real network hop or SQL call with a real latency cost.

---

## Summary

- At small scale, distributed-systems machinery (caching, replicas, queues) is pure cost with no benefit — the first real fix is horizontal app-tier scaling behind a Load Balancer, not adding more infrastructure kinds.
- The Load Balancer solves two distinct problems mechanically: availability (health-check-driven failover) and throughput (distributing load across instances) — know which one you're arguing for when you propose it.
- Horizontal scaling of the app tier requires statelessness as a precondition — this is why the LLD design avoided in-memory session/request state.
- The database tier is deliberately left untouched in this chapter — scaling it prematurely trades a nonexistent problem for a real one (replication lag, staleness).
- 3-tier separation exists so you can correctly diagnose *which* tier is actually the bottleneck before spending effort "fixing" one that isn't.

## Key Takeaways

1. Match infrastructure investment to the actual current failure mode, not the failure mode you'll have someday.
2. Statelessness in the app tier is what makes horizontal scaling and load balancing possible at all.
3. A Load Balancer's health checks are the actual mechanism behind "redundancy," not a magic word.
4. Diagnose bottlenecks by tier before choosing a fix.
5. Schema/key decisions are cheap-now-expensive-later; scaling infra is expensive-now-unnecessary-later — tell these apart.

## Common Mistakes

- Adding Redis/Kafka/read replicas before any evidence the database or app tier is actually the bottleneck.
- Introducing server-side session state, which silently breaks horizontal scaling later (forces sticky sessions).
- Treating the Load Balancer as solving availability and throughput "generically" without knowing which mechanism (health check vs. distribution) is doing the work in a given failure scenario.
- Scaling the wrong tier because "add more servers" feels like the default fix for "things are slow."

## Interview Questions

**Basic:** What does a Load Balancer actually do, mechanically, to improve availability?
**Intermediate:** Why must the app tier be stateless for horizontal scaling to work?
**Senior:** A single app server is healthy but slow. Is this an app-tier or data-tier problem, and how do you tell?
**Staff:** At what concrete signal (metric, not vibes) would you introduce a read replica for `Users`?
**Principal:** Design the health-check contract (`/health`) for the app tier — what should it actually check, and what happens if it checks too much or too little?

## Hands-on Exercise

Sketch the deployment topology if `App2` crashes mid-request during a `CreateUser` call. Trace what the client experiences (timeout? error? silent retry?) and identify which component is responsible for recovering gracefully.

## Design Challenge

The Load Balancer itself is now a single point of failure in this diagram. Without yet introducing multi-region/DNS concepts, propose the simplest fix for LB redundancy at this scale.

## Real-World Production Scenario

A deploy of a new app server version goes out, but the SQL Server connection string was misconfigured. `App3` starts, fails every DB call, but still passes a naive `/health` endpoint that only checks "is the process running." Explain why this is dangerous and redesign `/health` to catch it.

## How Meta Would Solve It

At this scale, Meta's actual infrastructure is wildly more elaborate than this diagram (their own load balancing layer, service mesh, etc.) — but the *reasoning* is identical: don't provision more than the current bottleneck requires, keep the app tier stateless, and diagnose by tier. The 3-tier shape shown here is the seed of everything more complex that follows.

## Preview of Next Chapter

`03-hld/02-load-balancer-and-read-replicas.md` — what happens at 100,000+ users when the *data* tier becomes the bottleneck: read replicas, replication lag, and why "just add a replica" introduces the first real consistency trade-off in this system.
