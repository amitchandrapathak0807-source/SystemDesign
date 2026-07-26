# Chapter 1: What Is Instagram Actually Solving? (Business Problem → `Users` Table)

> Folder: `instagram/01-database-design/`
> This chapter designs ONLY the `Users` table, completely, with full first-principles reasoning.
> Next file in this series: `02-user-credentials-table.md` (auth split), then `03-media-table.md`, then Posts.

---

## Step 1: State the Problem

**The business problem, in one sentence:**

> "Let people capture a moment, share it instantly with others, and let others react to it — at a speed and scale where 'instantly' still means instantly for 2 billion people."

Strip away filters, Reels, Stories, DMs, Shopping — all of that is layered on top of one atomic capability: **a person publishes a piece of content, and other people see it and react.**

### Why is this hard?

Photo storage alone is not hard — file systems have solved that since the 1970s. Instagram is hard because of three compounding forces:

1. **Identity at scale** — you need to know *who* is posting, and that identity has to be cheap to verify billions of times a day.
2. **Fan-out** — one post from a celebrity with 400M followers needs to reach 400M feeds. That's a *distribution* problem, not a storage problem.
3. **Read-heavy skew** — Instagram is written once, read thousands of times. A popular post might get 10M reads in the first hour. The database design has to be shaped by this asymmetry from table #1, not bolted on later.

### Why can't we just store everything in one table?

Because a single table conflates concerns that grow at different rates and need different guarantees. A `Users` row changes maybe 5 times in a lifetime. A `Posts` row is written once and read millions of times. "Who liked this post" is an append-only, unboundedly growing fact. Jam these together and you can't independently scale, index, or shard them.

**Core principle: separate entities by their access pattern and growth rate, not just by their real-world noun.**

### What happens at 2 billion users?

A `Users` table alone, at 2B rows, even at ~200 bytes/row, is 400GB — before indexes, before posts, before the social graph (O(n × avg_followers), potentially hundreds of billions of edges). This means: **you must think about partitioning/sharding from the schema design stage**, even if you don't implement it on day one. Every table in this series will flag: "this column exists because it will become your shard key later."

---

## Step 2: Identify the Core Business Entities

Discipline: **nouns become tables, verbs become either columns or their own tables** (if the verb needs a timestamp, a many-to-many relationship, or independent growth).

| Entity | Independent identity? | Why it's a table |
|---|---|---|
| **User** | Yes | A person needs identity that persists across every action |
| **Post** | Yes | A unit of content, owned by exactly one user |
| **Media** | Yes (separate from Post) | A post can have multiple media items (carousel); different storage/CDN concerns |
| **Comment** | Yes | Text tied to a post, own timeline |
| **Like** | Verb, but needs its own table at scale | "User X liked Post Y at time Z" — a fact, many-to-many |
| **Follow** | Verb-as-table | "User X follows User Y" — the social graph itself |

**Chapter 1 scope: `Users` table only.** Comments, Likes, Follows, Stories, Messages, Notifications each get their own deep-dive in later files.

---

## Step 3: The Naive Solution (and why it breaks)

```sql
CREATE TABLE Users (
    Id INT PRIMARY KEY IDENTITY,
    Username VARCHAR(50),
    Email VARCHAR(100),
    Password VARCHAR(50),
    Bio VARCHAR(500),
    ProfilePic VARCHAR(255)
);
```

This "works" for a demo. Let's interrogate it line by line like a design review.

### `Id INT PRIMARY KEY IDENTITY` — why this breaks

- `INT` in SQL Server tops out at **2,147,483,647**. Instagram has 2B+ monthly active users, and total registered accounts (incl. deleted/spam/bots) is higher. You WILL overflow this. **Fix:** `BIGINT`. Cheap now, catastrophic (full table + all FK rewrites) later. **Rule: any table that could plausibly reach billions of rows gets `BIGINT` (or a non-numeric surrogate) from day one.**

### Auto-increment IDs — why they fail at scale

- Sequential IDs are centrally coordinated by one DB instance. Once `Users` is sharded across multiple DB servers, two shards can't both safely hand out ID `5000001` without coordination — a bottleneck and single point of failure.
- Sequential IDs **leak business information**: if my `UserId` is 40,000,001 and yours is 40,000,050, you now know ~50 users signed up between us, revealing growth rate. (Real, documented issue with early Twitter/Instagram numeric IDs.)
- Sequential IDs are **enumerable** — an attacker can iterate `/users/1`, `/users/2`, ... and scrape the entire user base.

### `BIGINT` vs `UUID` — the honest trade-off

| | `BIGINT` (DB auto-increment) | `UUID`/`GUID` (v4 random) |
|---|---|---|
| Size | 8 bytes | 16 bytes (2x storage across billions of rows × many FK columns) |
| Index locality | Sequential → new rows cluster at end of B-tree → cheap inserts | Random → scatters across index → page splits, fragmentation, poor insert perf at scale |
| Distributed generation | Needs coordination (or a Snowflake-style generator) | Generated anywhere, no coordination |
| Enumerable/guessable | Yes (leaks growth data) | No (128-bit random space) |
| Human-debuggable | Yes | Painful |

**The real industry answer (what Instagram actually did): neither.** They use a **distributed, sortable 64-bit ID generator** — the "Snowflake ID" pattern (Twitter open-sourced it; Instagram published their own variant on their engineering blog).

Typical shape:

```
[ 41 bits: timestamp (ms since custom epoch) ][ 13 bits: shard/machine ID ][ 10 bits: per-shard sequence ]
```

Why this shape wins:
- Fits in a `BIGINT` (8 bytes) — no storage penalty vs plain auto-increment.
- Generated independently per shard, no central coordinator (each shard embeds its own shard ID) — solves distributed generation.
- High bits are a timestamp → IDs are roughly time-sortable → B-tree inserts stay append-mostly (good index locality), unlike random UUIDs.
- **Embeds the shard ID inside the ID itself** — so once `Users` is sharded, a lookup can be routed to the correct shard just by inspecting the ID, no separate lookup table needed. This is the single biggest reason Instagram chose this scheme. (We'll build the actual generator in the sharding chapter — for now just internalize *why* the column is `BIGINT`, not vanilla `IDENTITY`.)

**Decision:** `UserId BIGINT`, populated by an application-level Snowflake-style generator (not native `IDENTITY`).

### `Username VARCHAR(50)` — needs more than just a column

- Must be **unique** (`instagram.com/amitp`) → `UNIQUE` constraint → SQL Server auto-creates a unique non-clustered index. Not optional — without it, uniqueness enforcement requires a full table scan on every insert.
- Username lookup (`WHERE Username = 'amitp'`) is one of the **most frequent queries in the entire system** — every profile view, @mention, login-by-username. This isn't just "add unique constraint," it's "this column is a first-class hot lookup path." (Revisited when we introduce Redis caching.)

### `Email VARCHAR(100)` and `Password VARCHAR(50)` — two separate mistakes

- **Never store a password.** Store a hash (bcrypt/Argon2), ~60 bytes, e.g. `$2b$12$...`. `VARCHAR(50)` would truncate a real bcrypt hash. Rename to `PasswordHash`, size `VARCHAR(255)`.
- This column is exactly the signal that **authentication should not live in this table at all.** At scale, identity/authentication (credentials, sessions, MFA, OAuth-linked accounts) is split from profile data (bio, avatar, follower counts) — different security posture, different access pattern, different compliance surface. Full design in `02-user-credentials-table.md`.
- `Email` should also be unique for login/reset, but **nullable** (Instagram allows phone-only signup). SQL Server's unique index treats multiple `NULL`s as distinct — exactly the semantic we want.

### `Bio VARCHAR(500)` and `ProfilePic VARCHAR(255)`

- `Bio` is correctly inline — small, bounded, always fetched with the profile. Good example of correct denormalization: no reason to split out a 1:1 value that's always read together.
- `ProfilePic` as a bare string works for v1, but it's really a pointer to a **Media** entity (same CDN/storage/thumbnail pipeline as post images and story images). Recognize this seam now — becomes `ProfileMediaId FK` once `Media` is designed (`03-media-table.md`).

---

## Step 4: The Redesigned `Users` Table

Scope: identity + profile only. Not auth internals (separate table, next). Not follower counts (derived/aggregated data — a caching/denormalization topic for later).

```sql
CREATE TABLE Users (
    UserId              BIGINT          NOT NULL PRIMARY KEY,   -- Snowflake-style, app-generated
    Username             VARCHAR(30)     NOT NULL,               -- ASCII only, so VARCHAR not NVARCHAR
    Email                 VARCHAR(255)    NULL,
    PhoneNumber           VARCHAR(20)     NULL,
    FullName              NVARCHAR(100)   NULL,                  -- Unicode: free text
    Bio                   NVARCHAR(500)   NULL,                  -- Unicode: free text, emoji
    ProfileMediaId         BIGINT          NULL,                  -- FK to Media table (Ch. 3)
    IsPrivate              BIT             NOT NULL DEFAULT 0,
    IsVerified             BIT             NOT NULL DEFAULT 0,
    Status                 TINYINT         NOT NULL DEFAULT 1,    -- 1=Active, 2=Suspended, 3=Deactivated
    CreatedAt              DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt              DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    DeletedAt              DATETIME2       NULL,                  -- soft delete
    RowVersion             ROWVERSION      NOT NULL               -- optimistic concurrency
);

CREATE UNIQUE INDEX UX_Users_Username ON Users(Username)    WHERE DeletedAt IS NULL;
CREATE UNIQUE INDEX UX_Users_Email    ON Users(Email)       WHERE DeletedAt IS NULL AND Email IS NOT NULL;
CREATE UNIQUE INDEX UX_Users_Phone    ON Users(PhoneNumber) WHERE DeletedAt IS NULL AND PhoneNumber IS NOT NULL;
```

### Why `Status TINYINT` instead of a boolean `IsActive`?

A boolean forces a false binary. Real systems need at least: active, suspended (by moderation), deactivated (by user, reversible) — and implicitly, deleted. Modeling this as multiple booleans (`IsActive`, `IsSuspended`, `IsDeactivated`) creates **invalid states that shouldn't exist** (what does `IsActive=1 AND IsSuspended=1` mean?). One `Status` enum-like column makes invalid states unrepresentable.

**Principle: when a real-world concept has more than two mutually exclusive states, model it as one column with an enum/lookup, not N booleans.**

### Why `DeletedAt` (soft delete) instead of a hard `DELETE`?

- **Referential integrity**: a deleted user's posts/comments/likes still exist (or need controlled cascade). Hard-deleting `Users` breaks or cascades across a dozen tables — expensive, distributed, error-prone.
- **Legal/compliance**: GDPR "right to be forgotten" requires *proof* deletion happened at a point in time. A hard `DELETE` gives no audit trail. (Full treatment in the Security chapter — soft-delete + a separate scrubbing job is the real answer.)
- **Product reality**: Instagram lets you reactivate a deactivated account — impossible after a hard delete.
- **Cost of the choice**: every query needs `WHERE DeletedAt IS NULL`. Forget it once and deleted users show up in search. This is why the unique indexes above are **filtered** (`WHERE DeletedAt IS NULL`) — so a deleted user's username can be reused, matching real product behavior.

### Why both `CreatedAt` and `UpdatedAt`?

`CreatedAt` is immutable audit data (cohort analysis, fraud signals, "member since"). `UpdatedAt` is a **cache-invalidation / conflict-resolution signal** — when Redis caching is introduced later, "is my cached copy stale" is answered by comparing `UpdatedAt`. Different purposes → not merged.

### Why `ROWVERSION` (optimistic concurrency token)?

Two devices editing the same profile concurrently (bio changed on phone and web near-simultaneously) — without a concurrency token, the second write silently overwrites the first, no error, user loses data with no warning. `ROWVERSION` lets the app do `UPDATE ... WHERE UserId=@id AND RowVersion=@originalVersion` and detect the conflict. A 10-second addition today prevents a hard-to-reproduce production bug later. Include it on any mutable entity.

### Why `Username VARCHAR(30)` specifically, and `VARCHAR` not `NVARCHAR`?

Instagram's real limit is 30 characters — but the reasoning matters more than the number: **bound every user-facing text field explicitly.** Unbounded `VARCHAR(MAX)` fields (a) can't be used efficiently in certain index key definitions, (b) invite abuse (10,000-character usernames), (c) force you to decide UI truncation rules anyway — decide once at the data layer, not in five client apps.

Usernames are ASCII-only (letters, numbers, periods, underscores) → `VARCHAR` is correct, saves 2x storage vs `NVARCHAR`. `FullName`/`Bio` are free text and need Unicode (emoji, non-Latin scripts) → correctly `NVARCHAR` above.

### Why is there no `PasswordHash` column here?

Deliberate — credentials belong in a separate table (`UserCredentials`), not as a "best practice" slogan, but because:

1. **Different access pattern**: `PasswordHash` is read once at login and rarely touched again, while `Bio`/`Username`/`ProfilePic` are read on every profile view, every post render, every comment. Mixing a rarely-read sensitive column into a table read millions of times a second wastes buffer-pool memory caching data nobody's reading per-request.
2. **Different security blast radius**: if `Users` (profile data) leaks via a misconfigured read replica or debug endpoint, you don't want that table to also hold the keys to authentication.
3. **Different lifecycle**: OAuth-linked accounts (Google/Apple login) have no password at all — modeling auth separately lets one user have zero, one, or multiple credential methods without nullable-column sprawl on `Users`.

Full `UserCredentials` / `UserAuthProviders` design: `02-user-credentials-table.md` (next).

---

## Entity Diagram So Far

```mermaid
erDiagram
    Users ||--o| Media : "ProfileMediaId (Ch. 3)"
    Users {
        BIGINT UserId PK
        VARCHAR Username UK
        VARCHAR Email UK
        VARCHAR PhoneNumber UK
        NVARCHAR FullName
        NVARCHAR Bio
        BIGINT ProfileMediaId FK
        BIT IsPrivate
        BIT IsVerified
        TINYINT Status
        DATETIME2 CreatedAt
        DATETIME2 UpdatedAt
        DATETIME2 DeletedAt
        ROWVERSION RowVersion
    }
```

---

## Sample Data

| UserId | Username | Email | FullName | IsPrivate | Status | CreatedAt |
|---|---|---|---|---|---|---|
| 6917529027641081856 | amitp | amit@example.com | Amit Pathak | 0 | 1 (Active) | 2026-01-15 |
| 6917529027641081857 | traveler_jane | jane@example.com | Jane Doe | 1 | 1 (Active) | 2026-02-02 |
| 6917529027641081858 | spamacct99 | NULL | NULL | 0 | 2 (Suspended) | 2026-03-10 |

*(IDs shown are illustrative Snowflake-style 64-bit values, not sequential — notice they don't reveal signup order at a glance the way `1, 2, 3` would.)*

---

## Summary

- Instagram's core problem is: publish content, distribute it, let people react — at extreme read-skew and global scale.
- Entities are separated by access pattern and growth rate, not just by real-world noun.
- `Users` needs a `BIGINT` Snowflake-style ID (not `INT`, not plain `IDENTITY`, not random `UUID`) to survive scale, distributed generation, and enumeration attacks.
- Soft delete, `Status` enum, `UpdatedAt`, and `RowVersion` are not boilerplate — each solves a specific, named failure mode.
- Authentication data is intentionally NOT in this table — it's split out for access-pattern and security-blast-radius reasons.

## Key Takeaways

1. Always ask "why is this hard?" before designing anything.
2. Pick surrogate key types based on projected scale, not current scale.
3. One enum column beats N booleans when states are mutually exclusive.
4. Soft delete is a deliberate trade-off (referential integrity, compliance, reversibility) — not a default habit.
5. Separate tables by differing access pattern/security needs even when "logically" they feel like one entity.

## Common Mistakes

- Using `INT IDENTITY` for a table that will hit billions of rows.
- Storing password/auth data in the same table as frequently-read profile data.
- Modeling multi-state concepts as multiple booleans.
- Forgetting filtered unique indexes, causing "email already taken" bugs for soft-deleted users.
- Using `NVARCHAR` everywhere "to be safe," doubling storage on ASCII-only fields like `Username`.

## Interview Questions

**Basic:** Why use `BIGINT` over `INT` for a user ID?
**Intermediate:** Why not just use a GUID/UUID as the primary key?
**Senior:** Walk through the Snowflake ID structure and why each bit segment exists.
**Staff:** How does embedding shard ID in the primary key simplify future sharding?
**Principal:** Design the trade-off memo you'd write to justify soft-delete over hard-delete for a regulated (GDPR) system.

## Hands-on Exercise

Write the `CREATE TABLE` statement for `Users` from memory, including all three filtered unique indexes, without looking back at this file.

## Design Challenge

Instagram allows a username to be changed. Design how you'd handle: (a) old profile URLs briefly redirecting, (b) preventing username squatting immediately after a change. (We'll solve this properly once `UsernameHistory` is introduced.)

## Quiz (sample — expand later)

1. Why does `INT` overflow matter for a `Users` table specifically?
2. What problem does a filtered unique index solve here that a plain unique index doesn't?
3. Why is `Email` nullable but still unique?
4. Name two reasons sequential auto-increment IDs are a security concern.
5. Why does `ROWVERSION` exist on this table?

## Real-World Production Scenario

A migration ships that changes `UserId` from `INT` to `BIGINT` after the table already has 1.8B rows and 40 dependent FK tables. Estimate the operational risk and outline a zero-downtime migration strategy. (Answered in the Migrations chapter — flagged here as a preview.)

## How Meta Would Solve It

Meta-scale systems don't run this on a single SQL Server instance at all — `Users` (or its Meta-internal equivalent) lives on a horizontally sharded MySQL/TAO-style graph store, with Snowflake-style IDs enabling shard routing without a lookup service. We'll build toward this explicitly in the HLD scaling chapters (`03-hld/`), once the single-server version is fully understood and has visibly broken under load.

## Preview of Next Chapter

`02-user-credentials-table.md`: designing `UserCredentials`/`UserAuthProviders` — password hashing, OAuth-linked identities, sessions, and why login is architecturally a *different system* from "profile."
