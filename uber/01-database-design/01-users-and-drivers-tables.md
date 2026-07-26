# Chapter 1: What Is Uber Actually Solving? (Business Problem → `Users` / `Drivers` Tables)

> Folder: `uber/01-database-design/`
> This chapter designs the identity layer: `Users` (riders) and `DriverProfiles` (drivers), and — most importantly — the reasoning for why they are NOT the same table shape as Instagram's `Users`, despite looking superficially similar.
> Next file: `02-vehicles-table.md`, then `03-trips-table.md` (the real heart of Uber's data model).

---

## Step 1: State the Problem

**The business problem, in one sentence:**

> "Find a nearby available driver for a rider who wants to go from A to B, agree on a price, track the trip in real time, and settle payment — reliably, in seconds, at any location on Earth."

### Why is this hard? (And why it's a *different kind* of hard than Instagram)

Instagram's hard problem was **read amplification** — one write (a post), millions of reads (the feed). Uber's hard problem is close to the opposite:

1. **Write-heavy, not read-heavy.** Every active driver's phone pings location every 3–5 seconds. At 5 million concurrent drivers, that's roughly **1–1.5 million location writes per second**, continuously, forever. There is no equivalent "write once, read a million times" shortcut here — this data is written constantly and read only briefly (for matching), then effectively discarded.
2. **Correctness has a physical-world consequence.** If Instagram double-shows a like, nobody is harmed. If Uber double-books a driver for two trips at once, a real person is left stranded on a street corner. **State transitions (trip lifecycle) must be strictly consistent even under concurrent requests** — this pushes us toward transactional guarantees and pessimistic locking in specific narrow places, which is the opposite instinct from Instagram's "eventual consistency is fine for a like counter."
3. **Geospatial proximity is a first-class query, not an afterthought.** "Which drivers are within 3km of this rider, right now?" is not something a normal B-tree index answers well — this is the first time in this course we need a fundamentally different indexing structure (geospatial index), not just "add an index on a column."
4. **Time-sensitivity changes the cost of being wrong.** A stale Instagram feed item is a minor UX issue. A stale driver location (from 30 seconds ago) sent to a rider means the ETA is wrong and the driver may have already left the area — this is a **freshness-over-durability** trade-off we've never had to make yet.

**Why can't we just reuse Instagram's `Users` table shape?** Because Instagram's `Users` table was optimized around "read on every page view, write rarely." Uber's driver data has a component that's read rarely (name, license, vehicle) and a component that's **written constantly and read only for seconds at a time** (live location). Jamming both into one row means every location ping (1M+/sec) is a write to the *same row* that also holds slow-changing profile data — this creates lock contention and bloats a row that should be tiny and hot. This is the same "separate by access pattern and growth rate" principle from Instagram, just producing a very different split.

---

## Step 2: Identify the Core Business Entities

| Entity | Independent identity? | Why it's a table |
|---|---|---|
| **User** (rider) | Yes | Person requesting trips — identity, payment methods, home/work addresses |
| **DriverProfile** | Yes, but linked to a User | A driver IS a user with additional attributes (license, background check, rating) — not a wholly separate person concept |
| **Vehicle** | Yes | A driver can own/drive multiple vehicles over time; a vehicle has its own compliance lifecycle (inspection, insurance) independent of the driver |
| **DriverLocation** | Yes — deliberately separate from DriverProfile | Extremely high write frequency, ephemeral, needs geospatial indexing — wrong access pattern to live in `DriverProfile` |
| **Trip** | Yes | The core transactional entity — a state machine from request to completion |
| **TripLocationHistory** | Yes | The breadcrumb trail of a trip in progress — append-only, time-series shaped |
| **Payment** | Yes | Financial transaction, needs its own audit/compliance treatment (much like Instagram's auth split) |

**Chapter 1 scope: `Users` and `DriverProfile` only** — establishing the rider/driver identity model. `Vehicles`, `DriverLocation` (the geospatial-indexed hot table), and `Trips` (the state machine) each get their own chapter, because each introduces a genuinely new concept that deserves full attention rather than being rushed alongside identity.

---

## Step 3: The Naive Solution (and why it breaks — differently than Instagram's did)

```sql
CREATE TABLE Users (
    Id INT PRIMARY KEY IDENTITY,
    Name VARCHAR(100),
    Phone VARCHAR(20),
    IsDriver BIT,
    CarModel VARCHAR(50),
    LicenseNumber VARCHAR(50),
    CurrentLat FLOAT,
    CurrentLng FLOAT
);
```

This is the naive design, and it fails for reasons that are *specific to Uber's problem shape*, not just a rehash of Instagram's `INT`/no-hashing mistakes (those apply here too, but I want you to see the NEW failure modes):

### `IsDriver BIT` — the same "boolean forces a false binary" mistake, but worse here

A person can be a rider today and become a driver next month, *while remaining a rider* (most drivers also use Uber as a rider). `IsDriver BIT` on the `Users` table implies mutual exclusivity that doesn't exist in reality. Worse: driver-specific columns (`CarModel`, `LicenseNumber`) are `NULL` for the ~95%+ of rows that are riders-only — this is **column sparsity**, wasting space and signaling that these columns belong in a *separate, optional* table, not the base identity table. This is a stronger, more concrete version of the lesson from Instagram's auth split: **when a subset of rows needs a cluster of additional fields that don't apply to the majority, that cluster is a separate table related by foreign key, not nullable columns bolted onto the base entity.**

### `CurrentLat FLOAT, CurrentLng FLOAT` directly on `Users` — the single worst mistake in this schema

This is the mistake I most want you to internalize, because it's specific to systems with a real-time physical component (Uber, Lyft, DoorDash, Pokémon GO, fleet tracking — this pattern recurs constantly in system design interviews):

1. **Write frequency mismatch.** If a driver's location updates every 3–5 seconds, and this column lives on the same row as `Name`, `Phone`, `LicenseNumber`, then **every location ping is an `UPDATE` against the exact same row that holds rarely-changing identity data.** At scale, this means the row is under near-constant write lock contention — a profile read (`SELECT * FROM Users WHERE Id=@id` to show the driver's name in the app) can block behind a location-update transaction, or vice versa, depending on isolation level. You've coupled a **low-latency, extremely hot, ephemeral** data stream to a **cold, rarely-touched** identity record.
2. **Wrong indexing structure entirely.** `WHERE CurrentLat BETWEEN x1 AND x2 AND CurrentLng BETWEEN y1 AND y2` on plain `FLOAT` columns, even with B-tree indexes on each column individually, **cannot efficiently answer "find all drivers within 3km"** — a B-tree index on `Lat` and a separate one on `Lng` each narrow the search on one dimension, but combining them still requires scanning a large intermediate set and doesn't understand that "3km away" isn't a simple rectangular range (Earth is a sphere, and proximity is radial, not axis-aligned). This needs a genuinely different index type — a **geospatial index** (e.g., a quadtree, R-tree, or geohash-based structure) that understands 2D proximity natively. We will design this properly in `04-driver-location-table.md`; I'm flagging it here so you don't miss *why* it's flagged as broken even before we solve it.
3. **No history.** Overwriting `CurrentLat`/`CurrentLng` in place destroys the trip's breadcrumb trail — you lose the ability to reconstruct "what route did the driver actually take," which you need for fare calculation disputes, safety incident investigation, and ETA-accuracy model training. This tells you location data actually has **two** different needs: "where is this driver RIGHT NOW" (needs to be fast, fresh, and overwritten) and "where has this trip been" (needs to be append-only history). Two different tables, two different chapters.

### `LicenseNumber VARCHAR(50)` sitting in plaintext next to `Name`/`Phone`

This is PII with an even higher compliance bar than a password hash was for Instagram — driver's license numbers, background check results, and tax IDs (for driver payouts) are regulated data (varies by jurisdiction, but treat as "handle like financial/government ID data" by default). Exactly like Instagram's auth split, this is a signal that **driver compliance/verification data belongs in its own restricted-access table**, not inline with basic profile fields that get read on every trip-matching call.

---

## Step 4: The Redesigned Identity Tables

### `Users` — base identity, shared by every person on the platform (rider or driver)

```sql
CREATE TABLE Users (
    UserId              BIGINT          NOT NULL PRIMARY KEY,   -- Snowflake-style, same reasoning as Instagram Ch.1
    Phone                VARCHAR(20)     NOT NULL,               -- Uber's primary identity anchor, not email
    Email                VARCHAR(255)    NULL,
    FullName             NVARCHAR(100)   NOT NULL,
    DefaultPaymentMethodId BIGINT        NULL,                  -- FK to Payments table (later chapter)
    RiderRating           DECIMAL(3,2)   NOT NULL DEFAULT 5.00, -- as a rider, distinct from driver rating
    Status                TINYINT         NOT NULL DEFAULT 1,    -- 1=Active, 2=Suspended, 3=Deactivated
    CreatedAt             DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt             DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    DeletedAt              DATETIME2       NULL,
    RowVersion             ROWVERSION      NOT NULL
);

CREATE UNIQUE INDEX UX_Users_Phone ON Users(Phone) WHERE DeletedAt IS NULL;
CREATE UNIQUE INDEX UX_Users_Email ON Users(Email) WHERE DeletedAt IS NULL AND Email IS NOT NULL;
```

**Why `Phone` is the primary unique anchor here, not `Email` (a reversal from Instagram)?**

Instagram's identity anchor was `Username` (a chosen public handle) with `Email` as secondary. Uber has no public handle concept at all — riders and drivers never see each other's identity beyond a first name and a photo. Uber's real-world operational needs (SMS verification for trust/safety, phone-based two-factor for account recovery, phone as the fallback contact channel between rider and driver during a trip) make **phone number the true anchor of identity**, with email secondary/optional. This is a good example of a rule from Instagram Chapter 1 — "pick the identity anchor based on how the business actually uses it" — producing a *different* concrete answer for a different business.

**Why is `RiderRating` on this table, but not a `DriverRating`?**

Every `User` can act as a rider (rating drivers, being rated as a rider), but only *some* users are also drivers. Following the "cluster of additional fields → separate table" rule established above, `DriverRating` (along with everything else driver-specific) belongs on `DriverProfiles`, not here — even though it might feel inconsistent at first glance to have "rating" split across two tables. It isn't inconsistent — it's the same entity (a person) wearing two different roles, each with its own reputation score, because a passenger's driving-adjacent trustworthiness signal (are they polite, do they cancel a lot) is a genuinely different measurement than a driver's (are they safe, on time, professional).

### `DriverProfiles` — the driver-specific extension, one-to-one with `Users`

```sql
CREATE TABLE DriverProfiles (
    UserId                  BIGINT          NOT NULL PRIMARY KEY,  -- same value as Users.UserId (shared PK = enforces 1:1)
    LicenseNumberEncrypted   VARBINARY(256)  NOT NULL,              -- encrypted at rest, not plaintext
    LicenseExpiryDate         DATE            NOT NULL,
    BackgroundCheckStatus     TINYINT         NOT NULL DEFAULT 0,   -- 0=Pending,1=Passed,2=Failed,3=Expired
    BackgroundCheckDate       DATE            NULL,
    DriverRating               DECIMAL(3,2)   NOT NULL DEFAULT 5.00,
    TotalTripsCompleted         INT             NOT NULL DEFAULT 0,
    OnboardingStatus            TINYINT         NOT NULL DEFAULT 0,  -- 0=Incomplete,1=UnderReview,2=Approved,3=Rejected
    IsCurrentlyEligible          BIT             NOT NULL DEFAULT 0, -- computed/cached: passed checks AND vehicle valid AND not suspended
    ApprovedAt                    DATETIME2       NULL,
    CreatedAt                     DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt                     DATETIME2       NOT NULL DEFAULT SYSUTCDATETIME(),
    RowVersion                     ROWVERSION      NOT NULL,

    CONSTRAINT FK_DriverProfiles_Users FOREIGN KEY (UserId) REFERENCES Users(UserId)
);
```

**Why is `UserId` both the primary key AND a foreign key here, instead of a separate `DriverProfileId`?**

This is a deliberate modeling choice called **shared primary key** for a true 1:1 relationship. Because a driver profile cannot exist without a user, and a user has *at most one* driver profile, giving `DriverProfiles` its own independent surrogate key (`DriverProfileId BIGINT IDENTITY`) would allow an invalid state: two driver profiles for one user, enforceable only by adding a separate unique constraint on `UserId` anyway. Reusing `UserId` as the PK makes "at most one driver profile per user" structurally guaranteed by the primary key itself — one less constraint to remember, one less way to get it wrong. **Rule: when relationship cardinality is strictly 1:1 and the child cannot outlive the parent, prefer a shared primary key over an independent surrogate + unique FK.**

**Why `LicenseNumberEncrypted VARBINARY(256)` instead of a plain string, and why does this differ from how Instagram handled `PasswordHash`?**

Two genuinely different cryptographic needs, and conflating them is a common mistake:

- A **password** should be *hashed* (one-way, irreversible) — the system never needs to recover the original password, only verify a match. Hence Instagram's `PasswordHash`.
- A **license number** is PII the business sometimes has a legitimate, auditable need to *recover* (e.g., responding to a regulator or law-enforcement request, verifying against a renewed license). This requires reversible **encryption**, not hashing — hence `VARBINARY` holding ciphertext, decrypted only through a controlled path (application-level encryption service with tightly scoped access, key management via a vault/KMS — full treatment in the Security chapter). **This is the distinction to internalize: hash what you only need to verify; encrypt what you sometimes need to recover.**

**Why `IsCurrentlyEligible BIT` as a cached/computed flag, when it's derivable from other columns?**

This looks like it violates normalization (it's redundant — derivable from `BackgroundCheckStatus`, `LicenseExpiryDate`, vehicle validity, and suspension status). It's an intentional, named exception: **every driver-matching query in the entire system needs to filter "is this driver even eligible to receive a trip request" — and that query happens on the hottest path in the whole platform** (every matching attempt, potentially thousands of times per second in a busy city). Computing eligibility live by joining 3–4 tables on every matching attempt is wasteful when eligibility changes rarely (license renewal, background recheck) compared to how often it's read (every single dispatch attempt). This is **deliberate denormalization for a specific, named hot path**, kept correct by recomputing it via a background job/trigger whenever an underlying input changes — not by trusting every write path to remember to update it. (We'll build the actual recomputation mechanism when we cover eventing/CDC in a later chapter — flagged here as the seam.)

---

## Entity Diagram So Far

```mermaid
erDiagram
    Users ||--o| DriverProfiles : "UserId (shared PK)"
    Users {
        BIGINT UserId PK
        VARCHAR Phone UK
        VARCHAR Email UK
        NVARCHAR FullName
        BIGINT DefaultPaymentMethodId FK
        DECIMAL RiderRating
        TINYINT Status
        DATETIME2 CreatedAt
        DATETIME2 UpdatedAt
        DATETIME2 DeletedAt
    }
    DriverProfiles {
        BIGINT UserId PK_FK
        VARBINARY LicenseNumberEncrypted
        DATE LicenseExpiryDate
        TINYINT BackgroundCheckStatus
        DECIMAL DriverRating
        INT TotalTripsCompleted
        TINYINT OnboardingStatus
        BIT IsCurrentlyEligible
        DATETIME2 ApprovedAt
    }
```

---

## Sample Data

**Users**

| UserId | Phone | FullName | RiderRating | Status |
|---|---|---|---|---|
| 7331240001 | +1-415-555-0142 | Amit Pathak | 4.92 | 1 (Active) |
| 7331240002 | +1-415-555-0198 | Rosa Alvarez | 4.85 | 1 (Active) |

**DriverProfiles** (only Rosa is also a driver)

| UserId | BackgroundCheckStatus | DriverRating | TotalTripsCompleted | IsCurrentlyEligible |
|---|---|---|---|---|
| 7331240002 | 1 (Passed) | 4.97 | 3,204 | 1 |

*(Amit has no row in `DriverProfiles` — he's rider-only. If he applies to drive next month, we `INSERT` one row here; nothing about `Users` changes.)*

---

## Summary

- Uber's core problem is real-time, write-heavy, physically-consequential matching — a different shape than Instagram's read-heavy content distribution, and that difference drives every schema decision from here on.
- Rider and driver are **roles on one identity**, not two people — modeled as a base `Users` table plus an optional 1:1 `DriverProfiles` extension via shared primary key.
- Live location was deliberately kept OUT of both tables — it belongs in a separate, geospatially-indexed, high-write table (next chapters).
- Sensitive driver compliance data (license) uses encryption (reversible), not hashing (irreversible) — a different tool than Instagram's password handling, for a different reason.
- `IsCurrentlyEligible` is a deliberately denormalized, named exception to normalization — justified by a specific, extremely hot read path.

## Key Takeaways

1. Identify the business's *actual* identity anchor (phone vs. username vs. email) instead of defaulting to one.
2. A cluster of role-specific nullable columns is a signal to split into a related table, not a sign to add more nullable columns.
3. Shared primary keys correctly model strict 1:1, child-cannot-outlive-parent relationships.
4. Hash for verify-only secrets; encrypt for sometimes-recoverable PII.
5. Denormalize deliberately and by name, for a specific hot path — never accidentally.

## Common Mistakes

- Storing live GPS coordinates directly on a slow-changing identity table.
- Using `IsDriver BIT` instead of a proper role-extension table.
- Hashing data that legitimately needs to be recovered later (license numbers), or encrypting data that should only ever be verified (passwords).
- Giving a strict 1:1 child table its own independent surrogate key "for consistency," reintroducing a bug class (duplicate profiles) that a shared PK would have prevented for free.

## Interview Questions

**Basic:** Why is phone number the identity anchor for Uber instead of email?
**Intermediate:** Why does live driver location not belong on `DriverProfiles`?
**Senior:** Explain the difference between hashing and encrypting PII, with an example of when each is correct.
**Staff:** Justify `IsCurrentlyEligible` as a denormalized column — what's the recomputation strategy, and what happens if it goes stale?
**Principal:** A regulator requests all driver license numbers for a compliance audit. Walk through how this schema supports that request without ever exposing plaintext license numbers to application logs.

## Hands-on Exercise

Write the `INSERT` statements to onboard Amit as a driver next month: what changes in `Users`, what gets inserted into `DriverProfiles`, and what should `IsCurrentlyEligible` be set to immediately after insert (and why)?

## Design Challenge

A driver can drive for both Uber's rideshare product AND Uber Eats delivery. Does `DriverProfiles` need to change, or does this belong in a new table? Justify using the same "separate by access pattern and role" reasoning used above.

## Real-World Production Scenario

A driver's background check expires and `BackgroundCheckStatus` flips to `Expired`, but `IsCurrentlyEligible` wasn't recomputed due to a bug in the background job. The driver keeps receiving trip requests for 6 hours. Diagnose the failure class (this is a cache/denormalization invalidation bug) and propose a safeguard (hint: what would a periodic reconciliation job check?).

## How Meta Would Solve It

Not Meta's domain, but the equivalent-scale answer (Uber's actual public engineering writing) confirms this exact shape: identity and driver-eligibility state are kept in fast, strongly-consistent stores, while location is handled by an entirely separate, purpose-built system (see the HLD track's dispatch chapter) — validating the split made in this chapter.

## Preview of Next Chapter

`02-vehicles-table.md` — vehicles as their own entity (a driver can have multiple vehicles over time; a vehicle has independent compliance lifecycle), then `03-trips-table.md` — the trip state machine, which is the true center of gravity of Uber's data model.
