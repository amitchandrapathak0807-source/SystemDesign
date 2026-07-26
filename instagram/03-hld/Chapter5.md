# Instagram System Design - Chapter 5
# Redis Cache - Eliminating Millions of Unnecessary Database Reads

> **Learning Goal**
>
> In Chapter 4, we scaled the database using Read Replicas.
>
> But even replicas eventually become overloaded.
>
> In this chapter, you'll understand:
>
> - Why Read Replicas are still not enough
> - Why Redis exists
> - Cache Hit vs Cache Miss
> - Cache Aside Pattern
> - What to cache
> - What NOT to cache
> - Cache Invalidation
> - TTL
> - Redis Architecture
> - Feed Caching
> - User Profile Caching

---

# Recap

Current Architecture

```text
                  Internet

                      │

                      ▼

              Load Balancer

             /      |       \

         App1     App2     App3

              │

     -----------------------

     │                     │

     ▼                     ▼

 Primary DB          Read Replicas
```

Everything looks good.

---

# Business Growth

Instagram now has

| Metric | Value |
|----------|---------|
| Registered Users | 100 Million |
| Daily Active Users | 30 Million |
| Feed Opens | 500 Million/day |
| Profile Opens | 300 Million/day |

---

# Question

How many times does the application ask

```
SELECT * FROM User

WHERE UserId=101
```

Answer

Millions.

---

# Example

Imagine

Amit's profile

is viewed

```
1 Million Times
```

Every request

goes

```text
Application

↓

Read Replica

↓

SELECT User

↓

Return
```

The data

hasn't changed.

Still

SQL executes

1 Million queries.

---

# Think Like an Architect

Question

Should we ask SQL

for

same data

again

and again?

No.

---

# Real World Analogy

Imagine

Library.

Every student

asks

for

same book.

Librarian

walks

to warehouse

every time.

Very slow.

Instead

Keep

most popular books

on

front desk.

Front Desk

=

Redis

Warehouse

=

Database

---

# What is Redis?

Redis is

```
An In-Memory Key-Value Database
```

It stores

frequently used data

inside

RAM.

RAM

is much faster

than Disk.

---

# Why RAM?

Approximate Access Time

| Storage | Speed |
|----------|--------|
| Hard Disk | 5-10 ms |
| SSD | 0.1 ms |
| SQL Query | 2-20 ms |
| Redis (Memory) | <1 ms |

---

# Architecture

```text
                User

                  │

                  ▼

          Load Balancer

                  │

                  ▼

          Application Server

                  │

          -------------------

          │                 │

          ▼                 ▼

        Redis          SQL Server
```

Notice

Application

checks

Redis

first.

---

# New Request Flow

User opens profile.

```text
User

↓

Application

↓

Redis

↓

Found?

↓

Yes

↓

Return
```

SQL

never touched.

---

# What if Redis Doesn't Have Data?

This is called

```
Cache Miss
```

Flow

```text
User

↓

Application

↓

Redis

↓

Not Found

↓

SQL

↓

Get Data

↓

Store in Redis

↓

Return User
```

---

# Cache Hit

```text
User

↓

Redis

↓

Found

↓

Return
```

No SQL.

---

# Cache Miss

```text
User

↓

Redis

↓

Missing

↓

SQL

↓

Redis

↓

Return
```

---

# Example

First Request

```text
GET /users/101
```

Redis

Empty.

Application

queries SQL.

Result

stored

inside Redis.

---

Second Request

```text
GET /users/101
```

Redis already has

```
User 101
```

SQL

never executes.

---

# Visual Timeline

### First Request

```text
Client

↓

Redis ❌

↓

SQL ✅

↓

Redis Save

↓

Client
```

---

### Second Request

```text
Client

↓

Redis ✅

↓

Client
```

---

# Cache Aside Pattern

Most commonly used pattern.

Algorithm

```text
Read Request

↓

Check Cache

↓

Found?

↓

Yes

↓

Return

-------------------

No

↓

Read Database

↓

Store Cache

↓

Return
```

---

# Example in C#

```csharp
public async Task<User> GetUser(int id)
{
    var cache = await redis.GetAsync($"user:{id}");

    if(cache != null)
        return cache;

    var user = await database.GetUser(id);

    await redis.SetAsync($"user:{id}", user);

    return user;
}
```

---

# What Should We Cache?

Good candidates

```
User Profile

Feed

Popular Posts

Followers Count

Settings

Trending Hashtags

Comments
```

---

# What Should We NOT Cache?

Never cache

```
Bank Balance

OTP

Payment Status

Current Ride Location

Stock Price
```

Reason

Changes

too frequently.

---

# Feed Example

Without Redis

```text
User

↓

SQL

↓

SELECT Feed
```

Millions

of identical queries.

---

With Redis

```text
User

↓

Redis

↓

Feed Returned
```

Huge improvement.

---

# User Profile Cache

Key

```text
user:101
```

Value

```json
{
 "id":101,
 "name":"Amit",
 "followers":1000
}
```

---

# Feed Cache

Key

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

---

# Post Cache

Key

```text
post:555
```

---

# Followers Count

Key

```text
followers:101
```

Value

```
15420
```

---

# Redis Data Structure

Redis stores

```
Key

↓

Value
```

Example

```text
user:101

↓

JSON
```

---

# Why Key Prefix?

Bad

```text
101
```

Good

```text
user:101

post:500

feed:101

followers:101
```

Easy

to manage.

---

# Cache Expiration (TTL)

Question

What if

User changes

profile picture?

Redis

still has

old data.

Need

Expiration.

---

Example

```
TTL

10 Minutes
```

After

10 minutes

Redis

automatically removes.

---

Example

```text
User

↓

Redis

↓

Expires

↓

Next Request

↓

SQL

↓

Redis Updated
```

---

# Cache Invalidation

One of the hardest problems

in distributed systems.

Suppose

User changes

Name.

Database

updated.

Redis

still contains

old name.

Need

Invalidate.

---

Flow

```text
Update User

↓

Database Updated

↓

Delete Redis

↓

Next Read

↓

Fresh SQL

↓

Redis Updated
```

---

# Example

User

changes bio.

```text
UPDATE User
```

↓

Delete

```
user:101
```

from Redis.

---

# Why Delete?

Don't update.

Simply remove.

Next request

rebuilds cache.

Simpler.

---

# Cache Hit Ratio

Very important metric.

Formula

```
Cache Hit Ratio

=

Hits

/

(Hits + Misses)
```

Example

```
900 Hits

100 Misses
```

Ratio

```
900

/

1000

=

90%
```

Excellent.

---

# Cache Miss Ratio

Formula

```
Misses

/

Total Requests
```

Lower

is better.

---

# Redis Memory

Suppose

One User Profile

```
2 KB
```

Users Cached

```
1 Million
```

Memory

```
2 KB

×

1 Million

=

2 GB
```

Very reasonable.

---

# What Happens if Redis Restarts?

Redis

loses memory.

Application

still works.

Flow

```text
Redis Empty

↓

Cache Miss

↓

SQL

↓

Redis Rebuilt
```

No outage.

---

# Can Redis Replace SQL?

No.

Redis

is

Cache.

SQL

is

Source of Truth.

Always.

---

# Complete Read Flow

```mermaid
flowchart TD

Client

-->

App

-->

Redis

Redis

--Hit-->

Client

Redis

--Miss-->

SQL

SQL

-->

Redis

Redis

-->

Client
```

---

# Complete Update Flow

```text
Update User

↓

SQL Update

↓

Delete Redis Key

↓

Done
```

---

# Why Not Update Redis First?

Suppose

Redis updated.

SQL fails.

Now

Cache

and

Database

contain different data.

Always

Database First.

---

# Redis Benefits

Before

```
10 Million Reads

↓

SQL
```

After

```
9 Million Reads

↓

Redis

1 Million

↓

SQL
```

Database load

drops

dramatically.

---

# Current Architecture

```text
                 Internet

                     │

                     ▼

             Load Balancer

                     │

        -------------------------

        │           │           │

      App1        App2       App3

        │           │           │

        └───────────┼───────────┘

                    │

          ---------------------

          │                   │

          ▼                   ▼

       Redis            Primary DB

                              │

                              ▼

                       Read Replicas
```

---

# Problems Still Remaining

Images

are still stored

on

Application Server.

Suppose

Server 1

contains

```
uploads/image1.jpg
```

Request

goes

to

Server 2.

Server 2

doesn't have

that file.

Image

fails.

This becomes

our next bottleneck.

---

# Real Production Example

Instagram

does NOT

store images

inside

Application Servers.

Images

are stored

inside

Distributed Object Storage

like

```
Meta Blob Storage

Amazon S3

Azure Blob
```

We'll build that

in

Chapter 6.

---

# Interview Questions

## Q1. Why introduce Redis when we already have Read Replicas?

**Expected Answer**

Read replicas still execute SQL queries. Redis serves frequently accessed data directly from memory, eliminating many database reads and reducing latency significantly.

---

## Q2. What is the Cache Aside Pattern?

**Expected Answer**

The application checks the cache first. If the data exists (cache hit), it returns immediately. If not (cache miss), it fetches the data from the database, stores it in the cache, and returns it.

---

## Q3. Why delete the cache after an update instead of updating it?

**Expected Answer**

Deleting the cache is simpler and avoids synchronization issues. The next read automatically rebuilds the cache with fresh data.

---

## Q4. Can Redis be considered the source of truth?

**Expected Answer**

No. The relational database remains the source of truth. Redis is a temporary performance optimization layer.

---

## Q5. What metrics would you monitor?

- Cache Hit Ratio
- Cache Miss Ratio
- Redis Memory Usage
- Evictions
- Latency
- CPU Usage
- Connected Clients

---

# End of Chapter 5

## Current Bottleneck

Application Servers are now stateless.

Database reads are heavily reduced.

But another problem appears:

```text
App Server 1

Stores image.jpg

↓

Load Balancer

↓

Next Request

↓

App Server 2

↓

Image Missing ❌
```

The application servers **cannot reliably store user-uploaded files** once we have multiple servers.

**Chapter 6** will solve this by introducing:

- Object Storage (Amazon S3 / Azure Blob Storage)
- Why images should never be stored on application servers
- Image upload flow
- Pre-signed URLs
- Metadata vs Binary data
- CDN integration
- Thumbnail generation
- Image lifecycle management