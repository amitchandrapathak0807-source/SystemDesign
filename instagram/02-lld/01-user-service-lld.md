# LLD Chapter 1: User Service — Classes, Interfaces, Repository (C#)

> Folder: `instagram/02-lld/`
> Builds directly on the `Users` table from `instagram/01-database-design/01-users-table.md`.
> Scope: only signup + profile read/update for the `Users` entity. Auth (login/session) is deliberately out of scope until `UserCredentials` exists (DB Chapter 2) — LLD for auth comes after that table is designed, so the code mirrors the data model instead of inventing ahead of it.

---

## Step 1: State the Problem

We have a `Users` table. Now: what does the *application layer* around it look like, so that:

- The database schema (BIGINT Snowflake IDs, soft delete, filtered unique indexes) doesn't leak into every controller as raw SQL.
- Business rules ("username must be 3–30 chars, lowercase-normalized", "can't reuse a deleted user's username while another account still holds it") live in one place, not copy-pasted across every endpoint that touches a user.
- The code is testable without a real database.

**Why is this hard?** It isn't, technically — this is the "easy" layer. The risk here isn't complexity, it's **premature complexity**: junior/mid engineers reach for CQRS, MediatR, generic repositories, and five layers of abstraction for what is fundamentally "read a row, write a row." I'm going to build the minimum structure that earns its keep, and explicitly call out what we're *not* doing yet and why.

---

## Step 2: The Naive Implementation

```csharp
public class UserController : ControllerBase
{
    private readonly SqlConnection _db;

    [HttpPost("users")]
    public IActionResult CreateUser(string username, string email)
    {
        using var cmd = new SqlCommand(
            $"INSERT INTO Users (UserId, Username, Email) VALUES ({SnowflakeId.New()}, '{username}', '{email}')",
            _db);
        cmd.ExecuteNonQuery();
        return Ok();
    }
}
```

Why this breaks, immediately, as a design reviewer would flag it:

1. **SQL injection** — string-interpolated SQL. This is an OWASP Top 10 vulnerability, not a style nitpick. `username = "x'); DROP TABLE Users;--"` is catastrophic. Always parameterize.
2. **No validation** — nothing stops `username = ""` or a 500-character string hitting a `VARCHAR(30)` column (truncation or a raw DB exception leaking schema details to the client).
3. **Controller doing data access** — the moment you need this same "create user" logic from a background job (e.g., bulk import) or a gRPC endpoint, you either duplicate this code or the controller becomes an unreusable god-class.
4. **No abstraction over storage** — you cannot unit-test `CreateUser` without a live SQL Server connection. Every test becomes an integration test, which means your test suite is slow and requires infrastructure to run at all.

---

## Step 3: Layered Design (Repository + Service, and why *these* two layers, not five)

```mermaid
classDiagram
    class UserController {
        +CreateUser(CreateUserRequest) IActionResult
        +GetProfile(long userId) IActionResult
        +UpdateBio(long userId, UpdateBioRequest) IActionResult
    }
    class IUserService {
        <<interface>>
        +CreateUserAsync(CreateUserCommand) Task~UserDto~
        +GetProfileAsync(long userId) Task~UserDto~
        +UpdateBioAsync(long userId, string bio, byte[] rowVersion) Task
    }
    class UserService {
        -IUserRepository repository
        -IUsernameValidator validator
        -ISnowflakeIdGenerator idGenerator
        +CreateUserAsync(CreateUserCommand) Task~UserDto~
        +GetProfileAsync(long userId) Task~UserDto~
        +UpdateBioAsync(long userId, string bio, byte[] rowVersion) Task
    }
    class IUserRepository {
        <<interface>>
        +GetByIdAsync(long userId) Task~User~
        +GetByUsernameAsync(string username) Task~User~
        +InsertAsync(User user) Task
        +UpdateAsync(User user) Task
        +ExistsByUsernameAsync(string username) Task~bool~
    }
    class SqlUserRepository {
        -IDbConnectionFactory connectionFactory
        +GetByIdAsync(long userId) Task~User~
        +GetByUsernameAsync(string username) Task~User~
        +InsertAsync(User user) Task
        +UpdateAsync(User user) Task
        +ExistsByUsernameAsync(string username) Task~bool~
    }
    class User {
        +long UserId
        +string Username
        +string Email
        +string FullName
        +string Bio
        +bool IsPrivate
        +UserStatus Status
        +DateTime CreatedAt
        +DateTime UpdatedAt
        +byte[] RowVersion
    }

    UserController --> IUserService
    UserService ..|> IUserService
    UserService --> IUserRepository
    SqlUserRepository ..|> IUserRepository
    SqlUserRepository --> User
```

**Why exactly two layers (Controller → Service → Repository) and not more?**

- **Repository** exists to answer one question: *"how do I isolate SQL from everything else?"* It hides connection management, parameterization, and mapping rows → objects. This is the layer you swap in tests (fake/in-memory repository) and the layer you'd swap if you migrated storage engines later.
- **Service** exists to answer: *"where do business rules live?"* Username normalization, uniqueness checks, "you can't set an empty bio vs null bio" — these are domain rules, not SQL concerns and not HTTP concerns. They belong here, not in the controller, not in the repository.
- I am **not** introducing CQRS, MediatR, Unit-of-Work, or a generic `IRepository<T>` here. Those solve problems we don't have yet: CQRS earns its cost when read and write models genuinely diverge (they will, once feed-reads are denormalized — that's a later LLD chapter once Posts/Feed exist). A generic repository trades a small amount of duplication for a leaky abstraction that inevitably needs entity-specific query methods anyway (`GetByUsernameAsync` isn't generic). Don't pay for flexibility you don't need yet — this is the same discipline as not sharding `Users` before you have sharding-scale problems.

---

## The Domain Model

```csharp
public enum UserStatus : byte
{
    Active = 1,
    Suspended = 2,
    Deactivated = 3
}

public sealed class User
{
    public long UserId { get; private set; }
    public string Username { get; private set; }
    public string? Email { get; private set; }
    public string? PhoneNumber { get; private set; }
    public string? FullName { get; private set; }
    public string? Bio { get; private set; }
    public long? ProfileMediaId { get; private set; }
    public bool IsPrivate { get; private set; }
    public bool IsVerified { get; private set; }
    public UserStatus Status { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime UpdatedAt { get; private set; }
    public byte[] RowVersion { get; private set; } = Array.Empty<byte>();

    // Private constructor: forces creation through the factory method below,
    // so an invalid User (e.g. bad username) can never exist in memory.
    private User() { }

    public static User Create(long userId, string username, string? email)
    {
        UsernameValidator.EnsureValid(username); // throws DomainException if invalid

        return new User
        {
            UserId = userId,
            Username = username.ToLowerInvariant(), // normalize: usernames are case-insensitive
            Email = email,
            Status = UserStatus.Active,
            CreatedAt = DateTime.UtcNow,
            UpdatedAt = DateTime.UtcNow
        };
    }

    public void UpdateBio(string? bio)
    {
        if (bio is { Length: > 500 })
            throw new DomainException("Bio cannot exceed 500 characters.");

        Bio = bio;
        UpdatedAt = DateTime.UtcNow;
    }

    public void Suspend()
    {
        if (Status == UserStatus.Suspended) return; // idempotent
        Status = UserStatus.Suspended;
        UpdatedAt = DateTime.UtcNow;
    }
}
```

**Why a private constructor + static factory (`Create`), instead of public settable properties?**

This is the difference between an **anemic domain model** (a bag of public getters/setters that anyone can mutate into an invalid state) and a model that **enforces its own invariants**. If `Username` has a public setter, nothing stops `user.Username = "AB"` (too short) or `user.Username = "robert'); drop table--"` from being set three layers away from where you validated it. By forcing construction through `Create()` and mutation through named methods (`UpdateBio`, `Suspend`), **the object cannot exist in an invalid state, ever, regardless of which code path touches it.** This is the core idea behind Domain-Driven Design's "always-valid entity" pattern — I'm not naming-dropping DDD to sound sophisticated, I'm showing you the concrete bug class (invalid state via a stray property set) that it prevents.

---

## Repository Interface and SQL Implementation

```csharp
public interface IUserRepository
{
    Task<User?> GetByIdAsync(long userId, CancellationToken ct = default);
    Task<User?> GetByUsernameAsync(string username, CancellationToken ct = default);
    Task<bool> ExistsByUsernameAsync(string username, CancellationToken ct = default);
    Task InsertAsync(User user, CancellationToken ct = default);
    Task UpdateAsync(User user, CancellationToken ct = default); // must check RowVersion
}
```

```csharp
public sealed class SqlUserRepository : IUserRepository
{
    private readonly IDbConnectionFactory _connectionFactory;

    public SqlUserRepository(IDbConnectionFactory connectionFactory)
        => _connectionFactory = connectionFactory;

    public async Task<User?> GetByUsernameAsync(string username, CancellationToken ct = default)
    {
        const string sql = """
            SELECT UserId, Username, Email, FullName, Bio, ProfileMediaId,
                   IsPrivate, IsVerified, Status, CreatedAt, UpdatedAt, RowVersion
            FROM Users
            WHERE Username = @Username AND DeletedAt IS NULL
            """;

        await using var conn = await _connectionFactory.OpenAsync(ct);
        var row = await conn.QuerySingleOrDefaultAsync(sql, new { Username = username.ToLowerInvariant() });
        return row is null ? null : UserMapper.ToDomain(row);
    }

    public async Task InsertAsync(User user, CancellationToken ct = default)
    {
        const string sql = """
            INSERT INTO Users (UserId, Username, Email, PhoneNumber, FullName, Bio,
                                IsPrivate, IsVerified, Status, CreatedAt, UpdatedAt)
            VALUES (@UserId, @Username, @Email, @PhoneNumber, @FullName, @Bio,
                    @IsPrivate, @IsVerified, @Status, @CreatedAt, @UpdatedAt)
            """;

        await using var conn = await _connectionFactory.OpenAsync(ct);
        try
        {
            await conn.ExecuteAsync(sql, UserMapper.ToParameters(user));
        }
        catch (SqlException ex) when (ex.Number is 2601 or 2627) // unique constraint violation
        {
            // Translate a low-level DB error into a domain-meaningful exception.
            // The service layer (and ultimately the API) should never see raw SqlException numbers.
            throw new DuplicateUsernameException(user.Username, ex);
        }
    }

    public async Task UpdateAsync(User user, CancellationToken ct = default)
    {
        const string sql = """
            UPDATE Users
            SET Bio = @Bio, FullName = @FullName, UpdatedAt = @UpdatedAt
            WHERE UserId = @UserId AND RowVersion = @RowVersion AND DeletedAt IS NULL
            """;

        await using var conn = await _connectionFactory.OpenAsync(ct);
        var rowsAffected = await conn.ExecuteAsync(sql, UserMapper.ToParameters(user));

        if (rowsAffected == 0)
            // Either the user doesn't exist / was deleted, or RowVersion mismatched (concurrent edit).
            throw new ConcurrencyConflictException(user.UserId);
    }
}
```

**Why translate `SqlException` into `DuplicateUsernameException` here, in the repository, and not higher up?**

Because the repository is the only layer that knows this is a *SQL Server error code*. If the service layer had to know that "2601 or 2627 means duplicate key," you've leaked a persistence-technology detail into business logic — and if you ever migrate to PostgreSQL, every service method that catches `SqlException` breaks. The repository's job includes **translating infrastructure failures into domain-meaningful exceptions.** This is the Adapter pattern, applied to error handling, not just to method calls.

**Why does `UpdateAsync` check `rowsAffected == 0` and throw?**

This is the `RowVersion` optimistic-concurrency check from the DB chapter, made real in code: the `WHERE RowVersion = @RowVersion` clause means the `UPDATE` silently matches zero rows if someone else modified the user in between your read and your write. Silently returning success here would be a **lost update bug** — the caller thinks their change was saved, but it wasn't. Throwing forces the caller (the service, then the API) to surface a real "someone else changed this, please retry" response instead of lying to the user.

---

## The Service Layer

```csharp
public sealed class UserService : IUserService
{
    private readonly IUserRepository _repository;
    private readonly ISnowflakeIdGenerator _idGenerator;

    public UserService(IUserRepository repository, ISnowflakeIdGenerator idGenerator)
    {
        _repository = repository;
        _idGenerator = idGenerator;
    }

    public async Task<UserDto> CreateUserAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        if (await _repository.ExistsByUsernameAsync(command.Username, ct))
            throw new DuplicateUsernameException(command.Username);

        var user = User.Create(_idGenerator.NextId(), command.Username, command.Email);
        await _repository.InsertAsync(user, ct);

        return UserDto.FromDomain(user);
    }

    public async Task UpdateBioAsync(long userId, string? bio, byte[] rowVersion, CancellationToken ct = default)
    {
        var user = await _repository.GetByIdAsync(userId, ct)
            ?? throw new UserNotFoundException(userId);

        user.UpdateBio(bio); // domain validates length; throws DomainException if invalid
        await _repository.UpdateAsync(user, ct); // enforces RowVersion match
    }
}
```

**Why check `ExistsByUsernameAsync` in the service AND rely on the DB unique index AND catch the duplicate-key exception in the repository — isn't that redundant?**

This is deliberate, not redundant — it's a classic **TOCTOU (time-of-check to time-of-use) race condition**, and understanding why both layers exist is a genuinely senior-level insight:

- The `ExistsByUsernameAsync` check in the service gives a **fast, cheap, good-UX rejection** for the overwhelmingly common case (someone picks a taken username) — no wasted `INSERT` attempt, and you can return a clean validation error before touching a write path.
- But between that check and the actual `INSERT`, another concurrent request could insert the *same* username (two people racing to claim `@amitp` in the same millisecond). The service-level check alone has a race window.
- The **database unique index is the actual source of truth for correctness** — it's the only thing that's atomic. The `catch (SqlException ...)` in the repository is what correctly handles the rare race that the service-level check missed.

**Rule: application-level checks are for good UX and cheap rejection; database constraints are for correctness. Never rely on an application-level check alone for a uniqueness guarantee — always back it with a DB constraint.**

---

## Dependency Injection Wiring

```csharp
services.AddScoped<IUserRepository, SqlUserRepository>();
services.AddScoped<IUserService, UserService>();
services.AddSingleton<ISnowflakeIdGenerator, SnowflakeIdGenerator>(); // stateful counter, one per process
```

**Why `AddSingleton` for the ID generator but `AddScoped` for everything else?**

The Snowflake generator holds mutable state (the per-millisecond sequence counter) that must be shared and thread-safely incremented across *all* requests in the process — a new instance per request would defeat the "monotonic-ish, collision-free" guarantee. The repository and service, by contrast, are stateless per request (they don't hold request-specific mutable fields), so `Scoped` (one instance per HTTP request) is correct and avoids any risk of accidentally leaking request-specific state across requests, which `Singleton` on those would risk if someone later added a field carelessly.

---

## Why This Is Testable (and why that mattered enough to design around)

```csharp
[Fact]
public async Task CreateUserAsync_throws_when_username_taken()
{
    var repo = new FakeUserRepository(existingUsernames: new[] { "amitp" });
    var service = new UserService(repo, new FakeIdGenerator());

    await Assert.ThrowsAsync<DuplicateUsernameException>(
        () => service.CreateUserAsync(new CreateUserCommand("amitp", "a@b.com")));
}
```

`FakeUserRepository` is an in-memory `IUserRepository` implementation — no SQL Server, no Docker container, no network call. This test runs in microseconds. Because `UserService` depends on the **interface** `IUserRepository`, not on `SqlUserRepository` directly (constructor injection of an abstraction — the "D" in SOLID), this test is possible at all. If `UserService` `new`'d up a `SqlUserRepository` internally, every test would be an integration test, and your CI suite would take minutes instead of seconds. This is the concrete, non-abstract payoff of the interface — not "good practice" as a slogan.

---

## Summary

- Controller → Service → Repository, and no more layers than that, because we don't yet have problems (diverging read/write models, multiple storage backends) that justify more.
- The `User` domain object enforces its own invariants via a private constructor + factory/mutator methods — it cannot exist in an invalid state.
- Duplicate-username protection is two-layered on purpose: app-level check for UX, DB constraint for correctness, repository-level exception translation to bridge the two.
- `RowVersion` concurrency checks are made real via a `WHERE RowVersion = @RowVersion` clause and a `rowsAffected == 0` check.
- Testability is a *design consequence* of depending on interfaces, not an afterthought.

## Key Takeaways

1. Don't introduce CQRS/MediatR/generic repositories before you have the problem they solve.
2. Anemic models (public setters) let invalid state exist; factory methods + private setters prevent it.
3. Always back an application-level uniqueness check with a database constraint — the DB is the only atomic source of truth.
4. Translate infrastructure exceptions into domain exceptions at the repository boundary, not upstream.
5. Constructor-injected interfaces are what make unit tests possible without infrastructure.

## Common Mistakes

- Doing data access directly in controllers.
- Public setters on domain entities, allowing invalid state from anywhere in the codebase.
- Trusting an application-level "does this exist" check as sufficient for uniqueness (TOCTOU race).
- Swallowing `RowVersion` mismatches instead of surfacing a concurrency conflict.
- Reaching for a generic `IRepository<T>` before entity-specific query needs make it awkward anyway.

## Interview Questions

**Basic:** Why put a repository layer between the service and the database?
**Intermediate:** Why does `UserService` depend on `IUserRepository` instead of `SqlUserRepository` directly?
**Senior:** Explain the TOCTOU race in username uniqueness checking and how this design handles it.
**Staff:** When would you introduce CQRS for this service, and what concretely changes?
**Principal:** Critique this design — where would it break down at 10,000 requests/sec on `CreateUserAsync`?

## Hands-on Exercise

Implement `FakeUserRepository` (in-memory `Dictionary<long, User>`) and write three more unit tests: successful creation, bio update success, and bio update with a stale `RowVersion` throwing `ConcurrencyConflictException`.

## Design Challenge

`UpdateBioAsync` currently does a read-then-write (`GetByIdAsync` then `UpdateAsync`) — two round trips. Design a single-round-trip alternative and explain the trade-off it introduces (hint: what do you lose in terms of returning a meaningful error to the caller?).

## Real-World Production Scenario

`CreateUserAsync` is called 5,000 times/sec during a viral growth spike, and `ExistsByUsernameAsync` (a `SELECT` against `Users`) is now a hot-path bottleneck. What would you change first, and why — cache the check, add a read replica, or something else? (Full answer once caching is introduced in the HLD track.)

## How Meta Would Solve It

At Meta's scale, this exact layering (repository/service split, always-valid domain entities, optimistic concurrency) still holds conceptually, but `SqlUserRepository` would talk to a sharded storage layer (TAO-like graph store) behind an internal RPC service, not a single SQL Server directly — the *shape* of this LLD doesn't change, only what sits behind `IUserRepository`. This is exactly why depending on the interface, not the concrete class, matters: swapping the implementation later doesn't touch `UserService` at all.

## Preview of Next Chapter

`02-lld/02-auth-service-lld.md` — once `UserCredentials` exists in the DB track, we design password hashing, login flow, and session/token issuance as their own service, deliberately kept separate from `UserService`.
