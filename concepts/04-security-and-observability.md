# Concepts Reference 4: Security Fundamentals and Observability

> Folder: `concepts/`
> This file answers: how do you know a request is who it claims to be and is allowed to do what it's asking, and — separately — how do you know what your system is actually doing in production, especially when it's misbehaving?

---

## Part A: Security

### 1. Authentication (AuthN) vs. Authorization (AuthZ) — a distinction worth being precise about

- **Authentication** answers "who are you?" — verifying identity (password check, token validation).
- **Authorization** answers "are you allowed to do this?" — checking permissions, given an already-established identity.

**Why conflating these is a real bug source:** a system that only checks "is this a valid logged-in user" (AuthN) but forgets to check "is THIS user allowed to edit THIS specific resource" (AuthZ) is exactly the class of bug behind IDOR (Insecure Direct Object Reference) vulnerabilities — e.g., a logged-in user editing `PATCH /posts/12345` where post 12345 belongs to someone else, because the endpoint verified the token but never checked ownership.

### 2. Password Handling — hashing, and why "encrypting" a password is the wrong tool

Passwords must be **hashed**, not encrypted (this distinction was raised in both the Instagram and Uber DB chapters — worth stating the general rule explicitly here): hashing is one-way and irreversible, which is exactly right for a value the system only ever needs to *verify*, never *recover*. **Why not a fast, generic hash like SHA-256?** Because SHA-256 is *designed to be fast* — which is precisely wrong for password hashing, since a fast hash lets an attacker who steals your password-hash database try billions of guesses per second (a brute-force/dictionary attack). Purpose-built password hashing algorithms (**bcrypt, Argon2, scrypt**) are deliberately slow and tunable (a "work factor" you increase over time as hardware gets faster), specifically to make brute-forcing computationally expensive even with stolen hashes. They also incorporate a **salt** (random data unique per password) automatically, which defeats **rainbow table attacks** (precomputed hash lookup tables) — without a salt, two users with the same password would have identical hashes, both instantly crackable via a shared precomputed table.

### 3. Session-Based Auth vs. Token-Based Auth (JWT)

**Session-based:** after login, the server creates a session record (server-side state) and gives the client an opaque session ID (usually in a cookie). Every subsequent request, the server looks up the session ID to retrieve identity/permissions. **Trade-off:** simple to revoke instantly (delete the session record), but requires server-side state — which conflicts directly with the "stateless app tier" principle from the Instagram HLD chapter (a session lookup needs to hit a shared store, e.g. Redis, from any app server instance, adding a dependency and a network hop to every authenticated request).

**Token-based (JWT — JSON Web Token):** after login, the server issues a signed token containing the claims (user ID, roles, expiry) directly, cryptographically signed so it can't be tampered with. The client sends this token on every request; **any** server can verify it independently, using only the signing key — no shared session store lookup needed. **Why this fits a stateless, horizontally-scaled architecture well:** verification is a local cryptographic operation (fast, no network hop, no shared-state dependency). **The real cost, and the one every interview should probe:** a JWT **cannot be revoked before its expiry** without adding back some form of server-side state (a blocklist of revoked token IDs) — which partially reintroduces the exact statefulness JWTs were chosen to avoid. This is why JWTs are typically issued with **short expiry** (minutes) paired with a separate, longer-lived **refresh token** (which CAN be revoked server-side, since refresh is a less frequent operation where a lookup cost is acceptable) — balancing statelessness for the common case (frequent, low-stakes verification) against revocability for the rare case (a compromised account needing immediate lockout).

### 4. OAuth 2.0 — delegated authorization, not authentication (a very common point of confusion)

OAuth's actual purpose: letting a user grant a third-party application LIMITED access to their data on another service, WITHOUT sharing their password with that third party — e.g., letting a photo-printing app access your Google Photos without ever seeing your Google password. The core flow: the third-party app redirects the user to the resource owner (Google) to log in and approve a specific scope of access; Google then issues an **access token**, scoped and time-limited, directly to the third-party app.

**Why "Login with Google" isn't strictly OAuth, and the distinction matters:** using OAuth to establish "who this user is" for your own app (rather than to access a third party's resources on the user's behalf) is really an **authentication** use case layered on top of OAuth's authorization machinery — this is what **OpenID Connect (OIDC)** formalizes: it's built directly on top of OAuth 2.0, adding a standardized identity token (an ID token, itself a JWT) specifically for the "who is this user" question, alongside OAuth's original "what can this app access" question. Knowing this distinction is a genuine signal of depth in an interview — many engineers use the terms interchangeably without realizing OIDC is the actual authentication layer.

### 5. Encryption — at rest and in transit, and why both are needed (neither substitutes for the other)

- **Encryption in transit** (TLS/HTTPS) protects data while it moves across a network from interception (a man-in-the-middle attacker on the same network). It does NOT protect data sitting on a disk.
- **Encryption at rest** protects data stored on disk (database files, backups, object storage) from being read if the physical storage medium or a backup is stolen/improperly accessed. It does NOT protect data in flight.

**Why you need both, concretely:** TLS alone doesn't stop someone who steals a database backup file from reading it; encryption-at-rest alone doesn't stop someone intercepting unencrypted traffic on the wire between your app server and database. This is exactly why the Uber DB chapter encrypted `LicenseNumberEncrypted` at the column level (defense specifically for the at-rest case) in addition to the platform's baseline TLS everywhere (the in-transit case) — layered, not redundant.

### 6. Common Web Vulnerabilities — the ones that show up constantly in system design interviews

- **SQL Injection** — untrusted input concatenated directly into a SQL query, letting an attacker inject their own SQL. **Fix:** parameterized queries / prepared statements, always — this was the very first mistake flagged in both LLD chapters' naive controllers, deliberately, because it's the most common real-world vulnerability class in CRUD-heavy systems.
- **XSS (Cross-Site Scripting)** — untrusted input rendered into a page as raw HTML/JS, letting an attacker's script execute in another user's browser (e.g., a comment containing `<script>` that steals the viewer's session cookie). **Fix:** escape/sanitize user-generated content on output, use Content-Security-Policy headers, and prefer frameworks that auto-escape by default.
- **CSRF (Cross-Site Request Forgery)** — an attacker's site tricks a logged-in user's browser into submitting a request to YOUR site (using the user's own valid session cookie, sent automatically by the browser) to perform an action the user didn't intend. **Fix:** CSRF tokens (a per-session secret value the legitimate frontend includes in state-changing requests, which an attacker's site can't know) and `SameSite` cookie attributes.
- **CORS (Cross-Origin Resource Sharing)** — technically a *browser security feature*, not a vulnerability itself, but frequently misconfigured INTO one: a server responding with an overly permissive `Access-Control-Allow-Origin: *` on endpoints that return sensitive, user-specific data effectively opts out of the browser's same-origin protection, letting any website's JS read that data on behalf of a logged-in user.

### 7. Least Privilege and Secret Management

**Principle of least privilege:** every component (a service, a database user, an employee's access) should have the *minimum* access required to do its job, nothing more. **Why this matters architecturally, not just as an audit checkbox:** it bounds the blast radius of any single compromise — if `FeedService`'s database credentials only grant read access to `Feed`-related tables (not write access to `Payments`), a vulnerability in `FeedService` cannot be leveraged into a financial data breach.

**Secret management:** credentials, API keys, and encryption keys must never live in source code or plain config files checked into version control (a secret in git history is compromised forever, even if later removed, since history persists). Purpose-built secret managers (e.g., a vault/KMS) store secrets encrypted, control access via the same least-privilege principle, support rotation (changing a secret without a code deploy), and provide an audit trail of what accessed which secret, when.

### 8. RBAC vs. ABAC — two models for authorization decisions

- **RBAC (Role-Based Access Control)** — permissions are attached to roles (e.g., "Admin," "Moderator"), and users are assigned roles. Simple to reason about and audit ("who can delete a post?" → "anyone with the Moderator role").
- **ABAC (Attribute-Based Access Control)** — permissions are computed dynamically from attributes of the user, resource, and context (e.g., "a user can edit a post if they are its author OR if they are a moderator for that post's specific region, AND it's within 24 hours of posting"). **Why reach for ABAC over RBAC:** when authorization rules genuinely depend on relationships and context that a fixed role can't express cleanly — the cost is that ABAC rules are harder to audit at a glance ("who can do X" no longer has a simple answer, it depends on evaluating a policy against specific data).

---

## Part B: Observability

### 9. Logs, Metrics, and Traces — the three pillars, and what each one is actually for

These are often listed together as if interchangeable; they answer fundamentally different questions and none substitutes for the others:

- **Logs** — discrete, timestamped events with detail ("user 7331240001 failed login: invalid password, at 10:42:03.221"). **Best for:** understanding exactly what happened in one specific request/incident, after the fact. **Weakness:** expensive to query in aggregate across millions of events ("what's my average login latency?" is a terrible question to answer by scanning logs).
- **Metrics** — numeric measurements aggregated over time (request count, error rate, p99 latency, CPU usage), typically stored as time series. **Best for:** spotting trends, setting alerts, understanding system health at a glance ("has error rate spiked in the last 5 minutes?"). **Weakness:** aggregated by nature — a metric telling you "error rate is 2%" doesn't tell you WHICH requests failed or why.
- **Traces** — the path of a single request as it flows through multiple services, showing where time was spent at each hop. **Best for:** diagnosing latency in a distributed system — "this request took 800ms; 750ms of that was one specific downstream call to the Payment Service." **Weakness:** high volume/cost if you trace every single request at 100% sampling — production systems typically sample a percentage of traces, plus always-trace-on-error.

**Why you need all three, concretely:** a metric alert tells you latency spiked (the "what"); a trace for a slow request during that window tells you WHICH service in the call chain caused it (the "where"); the logs from that specific service at that specific time tell you WHY (the actual error/exception). Each pillar narrows the investigation the previous one couldn't.

**OpenTelemetry** is worth naming specifically as the emerging vendor-neutral standard for instrumenting code to emit all three (logs, metrics, traces) in a consistent way, so the underlying backend (Prometheus, Jaeger, Application Insights, etc.) can be swapped without re-instrumenting application code — the same "depend on an interface, not a concrete implementation" principle from the LLD chapters, applied to observability tooling.

### 10. SLI, SLO, and SLA — turning "is the system healthy" into a measurable, agreed contract

- **SLI (Service Level Indicator)** — an actual measured metric (e.g., "percentage of requests served in under 200ms").
- **SLO (Service Level Objective)** — an internal target for that SLI (e.g., "99.9% of requests under 200ms, measured over a rolling 30 days"). This is a goal a team holds itself to.
- **SLA (Service Level Agreement)** — an SLO turned into an external, often contractual promise to customers, typically with consequences (service credits, penalties) if missed.

**Why the distinction matters practically:** SLOs are usually set stricter than SLAs on purpose — this gap is your **error budget**: the difference between "we promised 99.9% externally" and "we target 99.95% internally" gives the team room to take calculated risk (ship a risky change, run a costly experiment) without breaching the actual customer-facing commitment. **Error budget** as a concept reframes reliability work concretely: if you've exhausted your error budget for the period, the team's priority shifts to reliability work over new features, by an agreed-upon rule rather than a subjective argument.

### 11. Health Checks — a deceptively simple but easy-to-get-wrong mechanism

Raised directly in the Instagram HLD chapter's Real-World Production Scenario: a naive health check ("is the process running?") can report healthy while the service is actually unable to do its job (e.g., its database connection is broken). **A good health check verifies the specific dependencies that request-handling actually needs** — but this has its own trade-off: a health check that verifies too much (checks every downstream dependency, including ones not strictly required to serve most requests) can cause a healthy instance to be pulled from rotation because of an unrelated, non-critical dependency being briefly down, needlessly reducing capacity during an incident that didn't even affect this instance's core function. **The right granularity: check what THIS instance genuinely needs to serve traffic correctly, no more, no less** — and distinguish "liveness" (is the process alive, should it be restarted if not) from "readiness" (is it currently able to serve traffic, should it be removed from load balancer rotation if not) as two separate checks with two separate consequences.

### 12. Alerting — the discipline of turning metrics into actionable pages

**Why alerting is a design problem, not just an ops afterthought:** an alert that fires too often for non-actionable conditions trains engineers to ignore it (alert fatigue) — the single most common way a real incident gets missed is that the alert that would have caught it was muted or ignored because of prior noise. **The rule:** alert on symptoms that need a human response NOW (SLO burn rate, error rate spike affecting users) rather than on every possible internal metric fluctuation — and prefer alerting on the SLI/SLO directly (the thing customers actually experience) over alerting on every intermediate cause, which multiplies noise without multiplying actionable signal.

---

## Summary

- AuthN (who are you) and AuthZ (what can you do) are separate checks — missing the second is a common, serious vulnerability class (IDOR).
- Hash passwords (slow, salted, purpose-built algorithms) — never encrypt them; encrypt data you sometimes need to recover, like the Uber license number example.
- JWTs trade revocability for statelessness — mitigated with short expiry plus a revocable refresh token.
- OAuth is delegated authorization; OIDC layers standardized authentication on top of it — these are commonly, incorrectly, treated as the same thing.
- Encryption in transit and at rest protect against different threats and neither substitutes for the other.
- Logs, metrics, and traces answer different questions (what/where/why) and are used together, not interchangeably.
- SLO vs. SLA creates an error budget — a concrete, agreed mechanism for balancing reliability against feature velocity.
- Health checks need the liveness/readiness distinction, and should check exactly what's needed to serve traffic — not more, not less.

## Interview Questions

**Basic:** Why should passwords be hashed instead of encrypted?
**Intermediate:** What's the actual trade-off JWTs make compared to server-side sessions, and how is it typically mitigated?
**Senior:** Design a health check endpoint for a service with three dependencies, only one of which is required for core functionality — and explain the liveness/readiness split.
**Staff:** Explain error budgets and how they'd change a team's decision-making during a month where an SLO has already been breached twice.
**Principal:** A production incident took 40 minutes to diagnose. Using the logs/metrics/traces model, reconstruct what likely went wrong in the observability setup that caused the delay, and redesign it.
