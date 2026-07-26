# LLD Chapter 1: Driver Matching Service — Classes, Interfaces, Strategy Pattern (C#)

> Folder: `uber/02-lld/`
> Builds on `Users`/`DriverProfiles` from `01-database-design/01-users-and-drivers-tables.md`.
> Scope: given a rider's pickup location, find and assign an eligible nearby driver. Trip lifecycle (accept/start/complete) is out of scope until `Trips` exists in the DB track — this chapter is purely "who do we offer this ride to."

---

## Step 1: State the Problem

Instagram's LLD chapter was fundamentally CRUD: create a user, read a profile, update a bio. Uber's matching problem is a different *kind* of problem entirely:

> "Given a rider requesting a trip at location (lat, lng), find the best available driver among potentially thousands of candidates, within roughly 1–2 seconds, where 'best' balances proximity, driver rating, and platform-level goals (fairness, surge balancing) — and the answer must remain correct even if two riders request near-simultaneously and could theoretically both be matched to the same driver."

**Why is this hard, specifically at the code-design level (not the infra level yet — that's the HLD chapter)?**

1. **It's a ranking/selection problem, not a lookup.** There's no single "correct" driver — there's a *best* driver by some scoring function, and that function needs to change over time (Uber has changed matching algorithms many times — factoring in ETA, driver idle time for fairness, cancellation-likelihood prediction, etc.). If we hardcode "closest driver wins" into the service, every algorithm change becomes a rewrite of the whole service instead of swapping one component.
2. **A driver can only be assigned once.** Two concurrent matching attempts must not both succeed in offering the same driver a ride at the same instant — this is a concurrency/race-condition problem embedded in ordinary business logic, not just a database detail.
3. **The set of "nearby candidates" itself requires a fundamentally different query primitive** than anything in the Instagram LLD chapter — but I'm deliberately treating the geospatial query as a black box behind an interface here, because *how* it's implemented (in-memory geohash grid vs. a dedicated geospatial service) is an HLD/infra decision, not a service-layer concern. This separation is itself the lesson: **the matching service should not need to know whether "find nearby drivers" is answered by a SQL query, a Redis GEO command, or a dedicated microservice** — it just depends on an interface.

---

## Step 2: The Naive Implementation

```csharp
public class MatchingController : ControllerBase
{
    [HttpPost("match")]
    public IActionResult FindDriver(double lat, double lng)
    {
        var drivers = _db.Query(
            $"SELECT * FROM DriverLocations WHERE Lat BETWEEN {lat-0.05} AND {lat+0.05}");

        var closest = drivers.OrderBy(d => Distance(d, lat, lng)).First();
        _db.Execute($"UPDATE DriverLocations SET Status='Assigned' WHERE DriverId={closest.Id}");
        return Ok(closest);
    }
}
```

Why this fails, and — importantly — which failures are *new* compared to Instagram's naive controller, versus which are the same class of mistake repeated:

1. **SQL injection, controller-doing-data-access** — same class of mistake as Instagram's naive controller. Not repeating that reasoning here; it still applies.
2. **NEW: read-then-write race condition with real-world consequences.** Between the `SELECT` (find closest driver) and the `UPDATE` (mark assigned), another concurrent request for a nearby rider could run the exact same `SELECT`, get the *same* closest driver, and also try to assign them. Without a concurrency guard, **two riders get matched to one driver** — this is the Uber-specific equivalent of Instagram's username race condition, except the consequence is a driver showing up confused with two ride requests instead of a duplicate-username error message. Same root cause (TOCTOU), dramatically higher-stakes outcome.
3. **NEW: the ranking logic (`OrderBy(Distance)`) is hardcoded and untestable in isolation.** You cannot swap in a smarter algorithm (factor in driver rating, idle-fairness, predicted cancellation) without rewriting the controller. This is the seam that needs a **Strategy pattern** — Instagram's LLD chapter never needed one because there was no interchangeable *algorithm*, just interchangeable *storage* (hence Repository there, Strategy here).

---

## Step 3: Layered Design — Repository (for candidates) + Strategy (for ranking) + a Concurrency-Safe Assignment Step

```mermaid
classDiagram
    class MatchingController {
        +RequestMatch(MatchRequest) IActionResult
    }
    class IMatchingService {
        <<interface>>
        +FindAndAssignDriverAsync(MatchRequest) Task~MatchResult~
    }
    class MatchingService {
        -INearbyDriverRepository nearbyDriverRepository
        -IDriverRankingStrategy rankingStrategy
        -IDriverAssignmentRepository assignmentRepository
        +FindAndAssignDriverAsync(MatchRequest) Task~MatchResult~
    }
    class INearbyDriverRepository {
        <<interface>>
        +FindEligibleNearbyAsync(GeoPoint origin, double radiusKm) Task~List~CandidateDriver~~
    }
    class IDriverRankingStrategy {
        <<interface>>
        +Rank(List~CandidateDriver~ candidates, MatchRequest request) List~CandidateDriver~
    }
    class ClosestFirstStrategy {
        +Rank(...) List~CandidateDriver~
    }
    class FairnessWeightedStrategy {
        +Rank(...) List~CandidateDriver~
    }
    class IDriverAssignmentRepository {
        <<interface>>
        +TryAssignAsync(long driverId, long tripRequestId) Task~bool~
    }

    MatchingController --> IMatchingService
    MatchingService ..|> IMatchingService
    MatchingService --> INearbyDriverRepository
    MatchingService --> IDriverRankingStrategy
    MatchingService --> IDriverAssignmentRepository
    IDriverRankingStrategy <|.. ClosestFirstStrategy
    IDriverRankingStrategy <|.. FairnessWeightedStrategy
```

**Why introduce the Strategy pattern here when the Instagram LLD chapter explicitly avoided extra abstraction?**

This is not a contradiction — it's the same underlying rule applied to different evidence. Instagram Chapter 1 said: don't add abstraction you don't have evidence you need yet (no CQRS, no generic repository) — Uber's matching algorithm, by contrast, is **known from the business domain itself** to change over time (Uber has publicly iterated on matching algorithms repeatedly — factoring in ETA vs. straight-line distance, driver idle-time fairness, cancellation-probability prediction). When you have concrete, foreseeable evidence that a piece of logic will be swapped/extended (not hypothetically — this is the actual, known shape of the domain), that's exactly when Strategy earns its cost. **The rule was never "avoid abstraction" — it was "avoid abstraction without evidence." Here, the evidence is the nature of the business problem itself.**

---

## The Concurrency-Safe Assignment — the actual hard part

```csharp
public interface IDriverAssignmentRepository
{
    // Atomically transitions a driver from Available -> Assigned, ONLY if still Available.
    // Returns false if another concurrent request already claimed this driver.
    Task<bool> TryAssignAsync(long driverId, long tripRequestId, CancellationToken ct = default);
}

public sealed class SqlDriverAssignmentRepository : IDriverAssignmentRepository
{
    private readonly IDbConnectionFactory _connectionFactory;

    public async Task<bool> TryAssignAsync(long driverId, long tripRequestId, CancellationToken ct = default)
    {
        // The WHERE clause is the entire safety mechanism here.
        const string sql = """
            UPDATE DriverLocations
            SET Status = 'Assigned', CurrentTripRequestId = @TripRequestId, UpdatedAt = SYSUTCDATETIME()
            WHERE DriverId = @DriverId AND Status = 'Available'
            """;

        await using var conn = await _connectionFactory.OpenAsync(ct);
        var rowsAffected = await conn.ExecuteAsync(sql, new { DriverId = driverId, TripRequestId = tripRequestId });

        return rowsAffected == 1; // 0 means someone else already grabbed this driver first
    }
}
```

```csharp
public sealed class MatchingService : IMatchingService
{
    private readonly INearbyDriverRepository _nearbyDriverRepository;
    private readonly IDriverRankingStrategy _rankingStrategy;
    private readonly IDriverAssignmentRepository _assignmentRepository;

    public MatchingService(
        INearbyDriverRepository nearbyDriverRepository,
        IDriverRankingStrategy rankingStrategy,
        IDriverAssignmentRepository assignmentRepository)
    {
        _nearbyDriverRepository = nearbyDriverRepository;
        _rankingStrategy = rankingStrategy;
        _assignmentRepository = assignmentRepository;
    }

    public async Task<MatchResult> FindAndAssignDriverAsync(MatchRequest request, CancellationToken ct = default)
    {
        var candidates = await _nearbyDriverRepository.FindEligibleNearbyAsync(request.Origin, radiusKm: 3.0, ct);
        if (candidates.Count == 0)
            return MatchResult.NoDriversAvailable();

        var ranked = _rankingStrategy.Rank(candidates, request);

        // Walk the ranked list, trying each candidate in order, until one assignment succeeds.
        foreach (var candidate in ranked)
        {
            var assigned = await _assignmentRepository.TryAssignAsync(candidate.DriverId, request.TripRequestId, ct);
            if (assigned)
                return MatchResult.Success(candidate);

            // This candidate was claimed by a concurrent request between our read and our write.
            // Not an error — just move to the next-best candidate. This loop IS the race-condition fix.
        }

        return MatchResult.NoDriversAvailable(); // every candidate in range got claimed first
    }
}
```

**Why does `TryAssignAsync` use a conditional `UPDATE ... WHERE Status = 'Available'` instead of a `SELECT` followed by an `UPDATE`, or an explicit application-level lock?**

This is the single most important mechanism in this chapter, so I want to be precise about *why* it works. The conditional `UPDATE` makes the **check-and-set atomic at the database engine level** — the row-level lock the database takes internally during the `UPDATE` statement means no other transaction can concurrently read-and-modify that exact row between the check (`Status = 'Available'`) and the set (`Status = 'Assigned'`). This is fundamentally different from doing a `SELECT` to check status in application code, then issuing a separate `UPDATE` — that pattern has the exact TOCTOU race condition the naive controller had. **A single atomic conditional statement is almost always cheaper and safer than an application-level lock (e.g., a distributed lock via Redis) for this kind of check-and-set — reach for a distributed lock only when the operation genuinely can't be expressed as one atomic statement.** This is the same underlying idea as Instagram's `RowVersion` optimistic-concurrency check, applied here as the *primary* correctness mechanism rather than a secondary safeguard, because the stakes (double-booking a driver) are categorically higher than a lost bio edit.

**Why does `MatchingService` loop through *multiple* ranked candidates instead of just trying the top one and giving up?**

Because "the top candidate was already claimed" is an **expected, routine outcome** under real concurrent load in a busy city, not an exceptional failure. If the service gave up after one failed assignment attempt, riders would see spurious "no drivers available" errors during exactly the highest-demand moments (when contention is highest) — the worst possible time for that failure mode. Falling through the ranked list turns a race condition from a user-facing failure into an invisible, self-healing retry.

---

## The Ranking Strategy Interface

```csharp
public interface IDriverRankingStrategy
{
    List<CandidateDriver> Rank(List<CandidateDriver> candidates, MatchRequest request);
}

public sealed class ClosestFirstStrategy : IDriverRankingStrategy
{
    public List<CandidateDriver> Rank(List<CandidateDriver> candidates, MatchRequest request)
        => candidates.OrderBy(c => GeoDistance.Haversine(c.Location, request.Origin)).ToList();
}

public sealed class FairnessWeightedStrategy : IDriverRankingStrategy
{
    // Balances proximity against how long a driver has been idle, so ride volume
    // isn't monopolized by drivers sitting in the single busiest micro-location.
    public List<CandidateDriver> Rank(List<CandidateDriver> candidates, MatchRequest request)
        => candidates
            .OrderBy(c => Score(c, request))
            .ToList();

    private static double Score(CandidateDriver c, MatchRequest request)
    {
        var distanceKm = GeoDistance.Haversine(c.Location, request.Origin);
        var idlePenalty = Math.Max(0, 5 - c.IdleMinutes) * 0.1; // less idle time = small penalty
        return distanceKm + idlePenalty;
    }
}
```

**Why is the ranking strategy chosen via dependency injection (swappable at wire-up time) instead of, say, a config flag checked inside one method?**

Because Uber runs **different matching strategies in different markets simultaneously** (a strategy tuned for dense urban cores behaves badly in sparse suburban areas) and needs to A/B test new strategies against a live baseline. A single method with an `if (useNewAlgorithm)` branch means both algorithms' code paths live permanently entangled in one method, growing more tangled with every new variant. Strategy-as-injected-dependency means the *decision* of which strategy to use (by city, by experiment cohort) lives in configuration/wiring, completely separate from each algorithm's own implementation — each strategy class can be reasoned about, tested, and deleted independently.

---

## Why This Is Testable — and why the concurrency behavior specifically needs a test

```csharp
[Fact]
public async Task FindAndAssignDriverAsync_falls_through_to_next_candidate_when_first_is_already_claimed()
{
    var repo = new FakeNearbyDriverRepository(candidates: new[] { DriverA, DriverB });
    var assignmentRepo = new FakeAssignmentRepository();
    assignmentRepo.PreClaim(DriverA.DriverId); // simulate: another request grabbed DriverA a moment ago

    var service = new MatchingService(repo, new ClosestFirstStrategy(), assignmentRepo);
    var result = await service.FindAndAssignDriverAsync(new MatchRequest(TripRequestId: 1, Origin: SomePoint));

    Assert.True(result.IsSuccess);
    Assert.Equal(DriverB.DriverId, result.AssignedDriver!.DriverId); // fell through correctly
}
```

This test is only possible cheaply because `IDriverAssignmentRepository` is an interface — `FakeAssignmentRepository.PreClaim` simulates the exact race condition (a driver claimed between read and write) *deterministically*, without needing to actually spin up concurrent threads against a real database to reproduce a timing-dependent bug. **This is the concrete payoff of interface-based design for concurrency logic specifically: race conditions are notoriously hard to reproduce with real concurrency in a test, but trivial to simulate deterministically through a fake.**

---

## Summary

- Uber's matching problem is a ranking/selection problem under concurrency, not CRUD — this changes which patterns earn their keep (Strategy, here; not needed in Instagram's LLD).
- The geospatial "find nearby" query is deliberately hidden behind `INearbyDriverRepository` — its implementation is an HLD/infra decision, not a service-layer concern.
- The double-booking race condition is solved with an atomic conditional `UPDATE`, not an application-level lock — prefer DB-level atomicity when the operation can be expressed as one statement.
- `MatchingService` falls through a ranked list on assignment failure because "candidate already claimed" is routine under real load, not exceptional.
- Strategy-as-injected-dependency exists here specifically because the business domain has known, foreseeable algorithm variation (by market, by experiment) — the same evidence-based bar from Instagram's LLD chapter, just met by different evidence.

## Key Takeaways

1. Reach for Strategy when you have concrete evidence of algorithm variation, not preemptively.
2. Prefer an atomic conditional `UPDATE` over a distributed lock whenever the operation can be expressed as one statement.
3. Design fallback/retry behavior (fall through ranked candidates) around what's *routine* under real concurrent load, not just the happy path.
4. Keep the geospatial query behind an interface so the service layer is agnostic to how "nearby" is computed.
5. Race conditions are testable deterministically through fakes — don't rely on reproducing real thread timing in tests.

## Common Mistakes

- Read-then-write driver assignment without an atomic guard, causing double-booking under load.
- Giving up after the top-ranked candidate is unavailable instead of falling through.
- Hardcoding the ranking algorithm directly in the service, making A/B testing and per-market tuning impossible.
- Leaking the geospatial implementation detail (SQL vs. Redis GEO vs. custom index) into the service layer's interface.

## Interview Questions

**Basic:** Why can't a plain `SELECT` then `UPDATE` safely assign a driver?
**Intermediate:** Why does the matching service fall through multiple candidates instead of retrying just the top one?
**Senior:** Compare an atomic conditional `UPDATE` against a Redis-based distributed lock for this exact problem — when would you actually need the lock instead?
**Staff:** Design the `MatchRequest`/`CandidateDriver` DTOs such that a new ranking factor (e.g., predicted cancellation probability) can be added without changing `IDriverRankingStrategy`'s signature.
**Principal:** At what request volume does the ranked-candidate-loop pattern itself become a bottleneck (e.g., 50 riders concurrently requesting in the same dense area, contending over the same 10 available drivers)? Propose a fix.

## Hands-on Exercise

Implement `FakeNearbyDriverRepository` and `FakeAssignmentRepository`, then write a test proving that when ALL candidates are pre-claimed, `FindAndAssignDriverAsync` returns `NoDriversAvailable` rather than throwing.

## Design Challenge

Two riders in the same dense area both request a ride within 50ms of each other, and both matching attempts pull the *same* top-5 candidate list. Trace through the code above and confirm whether both requests can succeed without double-booking anyone — identify exactly which line guarantees this.

## Real-World Production Scenario

During a major event (concert letting out), 200 riders request rides within 30 seconds in a 1km radius with only 15 available drivers. Most `FindAndAssignDriverAsync` calls will exhaust their entire candidate list and return `NoDriversAvailable`. Is that a bug or correct behavior? What should the product experience be for the 185 riders who don't get matched (hint: this is a queueing/surge-pricing problem, previewed for a later HLD chapter).

## How Meta Would Solve It

Not Meta's domain — but Uber's own published engineering work confirms this exact shape: matching is decomposed into a candidate-retrieval step (geospatial, infra-heavy) and a scoring/ranking step (business-logic-heavy, frequently iterated), with atomic assignment as a distinct, carefully isolated final step. The three-way split in this chapter (Repository / Strategy / atomic assignment) mirrors that separation of concerns directly.

## Preview of Next Chapter

`02-lld/02-trip-state-machine-lld.md` — once a driver is assigned, modeling the trip lifecycle (Requested → Accepted → EnRoute → InProgress → Completed/Cancelled) as an explicit state machine, and why letting invalid transitions be *representable* in code is the same class of bug as Instagram's anemic domain model, with higher stakes.
