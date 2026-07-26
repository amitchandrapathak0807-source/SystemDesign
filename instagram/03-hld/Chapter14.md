# Instagram System Design - Chapter 13
# Feed Service Low-Level Design (LLD) - The Most Important Microservice

> **Learning Goal**
>
> This chapter begins the **Low-Level Design (LLD)** of Instagram.
>
> Up until now, we built the High-Level Design (HLD).
>
> Now we will zoom into one service and design it exactly as it would be built in a production environment.
>
> We are starting with the **Feed Service**, because it is the heart of Instagram.

---

# Why Start with Feed Service?

When interviewers ask

> Design Instagram

90% of the discussion eventually reaches

```
Feed Generation
```

Because this is the most complex part.

Feed Service touches almost every other service.

```text
Feed Service

↓

User Service

↓

Post Service

↓

Follow Service

↓

Redis

↓

Ranking Service

↓

Recommendation Service

↓

Analytics

↓

Kafka
```

---

# What is Feed Service?

Feed Service is responsible for one thing.

> "When a user opens Instagram, what posts should they see?"

Not just

```
Latest Posts
```

Instead

```
Personalized Posts
```

---

# Functional Requirements

Feed Service should

- Return Home Feed
- Support Pagination
- Show Latest Posts
- Show Recommended Posts
- Hide Blocked Users
- Hide Deleted Posts
- Support Ads
- Support Sponsored Posts
- Cache Feed
- Rank Posts

---

# Non Functional Requirements

| Requirement | Target |
|-------------|----------|
| Response Time | <100 ms |
| Availability | 99.99% |
| Scalability | Millions of Requests/sec |
| Fault Tolerance | High |
| Read Heavy | Yes |
| Writes | Medium |

---

# First Question

Should Feed Service own Posts?

No.

Remember

```
Single Responsibility Principle
```

Feed Service

does NOT own

```
Posts
```

Post Service owns them.

Feed Service

only decides

which posts

to show.

---

# Responsibilities

Feed Service owns

```
Feed Cache

Feed Ranking

Pagination

Feed Assembly

Feed APIs
```

---

# Responsibilities It Does NOT Own

❌ User Profile

❌ Image Upload

❌ Comments

❌ Likes

❌ Followers

❌ Authentication

---

# Service Dependencies

Feed Service depends on

```text
Feed Service

↓

Follow Service

↓

Post Service

↓

Ranking Service

↓

Redis

↓

Kafka
```

---

# High Level Architecture

```text
             Mobile App

                  │

                  ▼

             API Gateway

                  │

                  ▼

            Feed Service

      ┌──────────┼────────────┐

      ▼          ▼            ▼

 Redis Cache  Ranking     Post Service

                  │

                  ▼

           Follow Service
```

---

# Internal Modules

A good Feed Service is not

one class.

It contains

```text
Controllers

↓

Application Layer

↓

Domain Layer

↓

Repositories

↓

Infrastructure
```

---

# Folder Structure

```text
FeedService

│

├── Controllers

├── Services

├── Repositories

├── Ranking

├── Cache

├── Kafka

├── Models

├── DTO

├── Mapping

├── Validators

├── Middleware

├── BackgroundWorkers
```

---

# APIs

---

## Get Home Feed

```http
GET /api/feed
```

---

Query Parameters

```text
page=1

pageSize=20
```

---

Response

```json
{
    "posts":[

    ],

    "nextCursor":"abc123"
}
```

---

## Refresh Feed

```http
POST /feed/refresh
```

Rebuilds cache.

---

## Feed Health

```http
GET /feed/health
```

---

# Database Design

Question

Should Feed Service have

its own database?

Yes.

---

# Feed Database

```text
Feed

-------------------------

FeedId

UserId

PostId

Score

CreatedTime

IsSponsored

Rank
```

---

# Why Store Score?

Ranking Engine calculates

```
Feed Score
```

Example

```
Post

101

↓

Score

95.4
```

Higher score

appears first.

---

# Feed Table Example

| FeedId | UserId | PostId | Score |
|----------|---------|----------|---------|
| 1 | 101 | 500 | 96 |
| 2 | 101 | 510 | 92 |
| 3 | 101 | 700 | 87 |

---

# Indexes

```sql
PRIMARY KEY (FeedId)

INDEX(UserId)

INDEX(UserId,Score)

INDEX(UserId,CreatedTime)
```

---

# Why Composite Index?

Query

```sql
SELECT *

FROM Feed

WHERE UserId=101

ORDER BY Score DESC
```

Composite index

avoids

sorting.

Huge performance gain.

---

# Cache Design

Redis Key

```text
feed:101
```

Value

```json
[
Post1,

Post2,

Post3
]
```

TTL

```
2 Minutes
```

---

# Cache Hit

```text
User

↓

Redis

↓

Feed Found

↓

Return
```

Latency

```
5 ms
```

---

# Cache Miss

```text
Redis

↓

Feed Service

↓

Generate Feed

↓

Redis

↓

Return
```

---

# Feed Generation Flow

Let's understand

exactly

what happens.

---

## Step 1

User opens app.

```http
GET /feed
```

---

## Step 2

API Gateway validates JWT.

---

## Step 3

Feed Service receives request.

---

## Step 4

Redis Lookup.

```text
feed:101
```

---

## Step 5

Cache Hit?

Yes

↓

Return.

---

No

↓

Generate Feed.

---

# Feed Generation

Now

the real work begins.

---

## Step 1

Get Following List.

Example

```text
Rahul

follows

Amit

Neha

John
```

---

## Step 2

Fetch Recent Posts

```text
Amit

↓

10 Posts

Neha

↓

10 Posts

John

↓

10 Posts
```

---

## Step 3

Merge

```text
30 Posts
```

---

## Step 4

Remove

- Deleted Posts
- Blocked Users
- Private Posts

---

## Step 5

Ranking Service

calculates score.

---

## Step 6

Sort

Highest score

first.

---

## Step 7

Store

inside Redis.

---

## Step 8

Return

to client.

---

# Sequence Diagram

```mermaid
sequenceDiagram

User->>Gateway:Get Feed

Gateway->>Feed Service:Get Feed

Feed Service->>Redis:Check Cache

alt Cache Hit

Redis-->>Feed Service:Feed

Feed Service-->>Gateway:Feed

Gateway-->>User:Feed

else Cache Miss

Feed Service->>Follow Service:Get Following

Follow Service-->>Feed Service:Users

Feed Service->>Post Service:Get Posts

Post Service-->>Feed Service:Posts

Feed Service->>Ranking Service:Rank Posts

Ranking Service-->>Feed Service:Scores

Feed Service->>Redis:Save Feed

Feed Service-->>Gateway:Feed

Gateway-->>User:Feed

end
```

---

# Ranking Service

Question

How does it rank?

Simple version

```text
Score

=

Recency

+

Likes

+

Comments

+

Relationship

+

Engagement
```

---

# Example

| Factor | Score |
|----------|---------|
| Likes | 20 |
| Comments | 15 |
| Relationship | 40 |
| Recency | 30 |

Total

```
105
```

---

# Pagination

Question

Should we use

OFFSET?

```sql
OFFSET 100000
```

No.

Very slow.

---

# Cursor Pagination

Client sends

```text
Cursor

↓

Last Post Id
```

Example

```http
GET /feed?cursor=500
```

Much faster.

---

# Why Cursor?

OFFSET

```sql
Skip

100000 Rows
```

Database still

reads

them.

Cursor

starts

where previous

ended.

---

# Feed Refresh

Suppose

Friend uploads

new post.

Question

Should user

wait

for TTL?

No.

Background worker

updates

feed cache.

---

# Kafka Events

When

Post Service

publishes

```text
PostCreated
```

Feed Service

consumes.

---

Flow

```text
Kafka

↓

Feed Worker

↓

Update Feed Cache
```

---

# Celebrity Problem

Normal User

↓

Push Feed

Celebrity

↓

Don't Push

Generate

on demand.

Hybrid.

---

# C# Class Design

```text
FeedController

↓

FeedService

↓

RankingService

↓

FeedRepository

↓

RedisRepository

↓

PostClient

↓

FollowClient
```

---

# Interfaces

```csharp
public interface IFeedService
{
    Task<FeedResponse> GetFeedAsync(
        Guid userId,
        string? cursor,
        int pageSize);
}
```

---

# FeedResponse

```csharp
public class FeedResponse
{
    public List<PostDto> Posts { get; set; }

    public string NextCursor { get; set; }
}
```

---

# Error Handling

Suppose

Redis

is down.

Should

Feed fail?

No.

Fallback

to SQL.

---

Flow

```text
Redis

↓

Failure

↓

SQL

↓

Return Feed
```

---

# Timeout

Don't wait forever.

```text
Redis

50 ms

↓

Timeout

↓

SQL
```

---

# Monitoring

Track

```
Feed Latency

Cache Hit Ratio

Feed Generation Time

Redis Latency

Ranking Time

Kafka Lag
```

---

# Logging

Log

```
UserId

Feed Size

Cursor

Generation Time

Cache Hit

Request Id
```

---

# Scaling

Feed Service

runs

many instances.

```text
Feed1

Feed2

Feed3

Feed4
```

Stateless.

---

# Advantages

✅ Independent Scaling

✅ Fast Feed

✅ Cache Friendly

✅ Personalized Feed

---

# Future Improvements

- ML-based ranking
- Personalized recommendations
- Ad insertion
- Video prioritization
- Trending content
- Friend suggestions

---

# Interview Questions

## Q1. Why does Feed Service not own Posts?

**Expected Answer**

Because Post Service is the source of truth for posts. Feed Service only assembles and ranks them, following the Single Responsibility Principle.

---

## Q2. Why use Cursor Pagination instead of OFFSET?

**Expected Answer**

OFFSET becomes slower as the offset increases because the database scans skipped rows. Cursor pagination continues from the last seen item and scales much better.

---

## Q3. Why cache feeds in Redis?

**Expected Answer**

Users frequently refresh their feeds. Redis avoids rebuilding the same feed repeatedly, significantly reducing latency and database load.

---

## Q4. How does Feed Service stay updated?

**Expected Answer**

It subscribes to events such as `PostCreated`, `PostDeleted`, and `UserFollowed` from Kafka and updates cached feeds asynchronously.

---

## Q5. What happens if Redis fails?

**Expected Answer**

The service falls back to generating the feed from the database and dependent services. Availability is preserved, though latency increases.

---

# Final Feed Service Architecture

```text
                   Mobile App
                        │
                        ▼
                  API Gateway
                        │
                        ▼
                  Feed Service
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
     Redis Cache   Ranking Service   Feed Worker
        │               │                │
        ▼               ▼                ▼
   Feed Database   Post Service      Kafka Events
                        │
                        ▼
                 Follow Service
```

---

# End of Chapter 13

The Feed Service is now fully designed.

The next chapter will design another critical service:

# Chapter 14 - User Service LLD

We'll cover:

- Complete database schema
- Registration flow
- Login flow
- JWT generation
- Refresh Tokens
- Password hashing (BCrypt/Argon2)
- OAuth login (Google/Apple/Facebook)
- Follow/Unfollow
- Profile update
- Account privacy
- Blocking users
- Database indexes
- API design
- Sequence diagrams
- Production considerations