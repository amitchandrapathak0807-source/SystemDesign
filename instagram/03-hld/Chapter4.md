# Instagram System Design - Chapter 4
# Scaling the Database with Read Replicas (Read/Write Separation)

> **Learning Goal**
>
> In Chapter 3, we solved the Application Server bottleneck.
>
> Now a new bottleneck appears.
>
> **The Database becomes overloaded.**
>
> In this chapter you'll learn:
>
> - Why SQL Server becomes the bottleneck
> - Why adding more App Servers doesn't help
> - Read vs Write workload
> - Primary Database
> - Read Replica
> - Replication
> - Replication Lag
> - Read/Write Splitting
> - How Instagram scales database reads

---

# Recap

Current Architecture

```text
                Internet

                    │

                    ▼

            Load Balancer

         /       |        \

      App1     App2      App3

          \      |      /

              SQL Server
```

Everything looks good.

Application servers are no longer overloaded.

---

# Business Growth

Instagram becomes very popular.

Now

| Metric | Value |
|----------|---------|
| Registered Users | 20 Million |
| Daily Active Users | 5 Million |
| Peak Requests | 30,000 RPS |
| Feed Refreshes | Millions/day |
| Likes | Millions/day |
| Comments | Millions/day |

---

# Question

Can we simply add more App Servers?

```
App1

App2

App3

App4

App5

App6
```

Will that solve the problem?

No.

---

# Why?

Every App Server still talks to

```
ONE

Database
```

---

# Current Request Flow

```text
User

↓

Load Balancer

↓

Application Server

↓

SQL Server
```

Now imagine

6 Application Servers

sending requests.

```text
App1

↓

SQL

App2

↓

SQL

App3

↓

SQL

App4

↓

SQL

App5

↓

SQL

App6

↓

SQL
```

Everything still reaches

ONE Database.

---

# Think Like a Database

Imagine SQL Server is a cashier.

Initially

```
10 Customers
```

Easy.

Now

```
10,000 Customers
```

One cashier.

Huge queue.

Exactly what happens here.

---

# CPU Usage

SQL Server now handles

```
SELECT

INSERT

UPDATE

DELETE

JOIN

SORT

GROUP BY
```

CPU reaches

```
100%
```

---

# Memory

SQL caches

Pages

Indexes

Execution Plans

Soon

```
RAM

100%
```

---

# Disk IO

Reading

Posts

Comments

Likes

Profiles

Everything

hits

same disk.

---

# What are Users Actually Doing?

Let's analyze.

Instagram users mostly

```
Read
```

Examples

- Open Feed
- Open Profile
- View Comments
- View Followers
- Search User

These are all

```
SELECT
```

operations.

---

# Write Operations

Much fewer.

Examples

- Upload Post
- Like
- Comment
- Follow

These are

```
INSERT

UPDATE

DELETE
```

---

# Read vs Write Ratio

Instagram is

Read Heavy.

Typical

```
Reads

95%

Writes

5%
```

Example

```
100 Requests

↓

95 Reads

5 Writes
```

---

# Important Observation

Question

Should

Reads

and

Writes

fight

for same database?

No.

---

# Solution

Separate

```
Reads

and

Writes
```

---

# New Architecture

```text
                    Users

                       │

                       ▼

               Load Balancer

              /     |      \

          App1    App2    App3

                 │

      -------------------------

      │                       │

      ▼                       ▼

 Primary DB             Read Replica
```

---

# What is Primary Database?

Primary

is the

only database

that

accepts

```
INSERT

UPDATE

DELETE
```

---

# What is Read Replica?

Replica

is

Copy

of Primary.

It allows only

```
SELECT
```

---

# Example

Primary

```
User

↓

Uploads Photo
```

Primary stores.

Then

Replica copies

new data.

---

# Internal Working

```text
Write

↓

Primary Database

↓

Replication

↓

Replica Database
```

---

# Example

User uploads

```
Vacation.jpg
```

Request

↓

Primary

stores

↓

Replica copies

↓

Everyone can read.

---

# Replication

Primary

continuously sends

changes

to

Replica.

```text
Primary

↓

New Record

↓

Replica
```

---

# SQL Replication

Primary

```sql
INSERT INTO Post
```

↓

Replication Log

↓

Replica executes

same SQL.

---

# Request Routing

Question

How does App know

where to read?

---

Simple Rule

```
SELECT

↓

Replica

----------------

INSERT

↓

Primary

----------------

UPDATE

↓

Primary

----------------

DELETE

↓

Primary
```

---

# Example 1

Open Feed

```sql
SELECT *

FROM Post
```

↓

Replica

---

# Example 2

Like Post

```sql
INSERT INTO Like
```

↓

Primary

---

# Example 3

Upload Image

```sql
INSERT INTO Post
```

↓

Primary

---

# Example 4

View Profile

```sql
SELECT *

FROM User
```

↓

Replica

---

# Read Flow

```text
User

↓

GET /feed

↓

Application

↓

Read Replica

↓

Posts

↓

Application

↓

User
```

---

# Write Flow

```text
User

↓

POST /upload

↓

Application

↓

Primary Database

↓

Replication

↓

Replica
```

---

# Why Not Write to Replica?

Imagine

```
Primary

Post Count = 100

Replica

Post Count = 100
```

User uploads

new post

to

Replica only.

Primary

never knows.

Now

Databases

have

different data.

Disaster.

Only one database

must accept writes.

---

# Replication Lag

Very important interview question.

Suppose

User uploads photo.

Primary

stores instantly.

Replica

needs

```
200 milliseconds
```

to copy.

User immediately refreshes.

Feed

comes from Replica.

Photo missing.

User says

```
"My upload disappeared!"
```

Actually

Replication

not finished.

---

# Timeline

```
12:00:00

Upload

↓

Primary Updated

------------

12:00:00.200

Replica Updated
```

Gap

```
200 ms
```

Called

```
Replication Lag
```

---

# How Big is Lag?

Usually

```
Milliseconds

to

Few Seconds
```

Depends on

- Network
- CPU
- Load

---

# How Instagram Handles It

Immediately after upload

Read

from

Primary.

Later

Use Replica.

This gives

Read After Write Consistency

for that user.

---

# Can We Add More Replicas?

Yes.

Architecture

```text
                 Primary

              /     |      \

        Replica1 Replica2 Replica3
```

Reads

distributed.

---

# Request Distribution

Feed

↓

Replica1

Search

↓

Replica2

Profile

↓

Replica3

Or

Load Balance

between replicas.

---

# New Architecture

```mermaid
flowchart TD

A[Mobile App]

-->

LB[Load Balancer]

LB

-->APP1

LB

-->APP2

LB

-->APP3

APP1-->Primary

APP2-->Replica1

APP3-->Replica2

Primary-->Replica1

Primary-->Replica2
```

---

# Can Replicas Handle Writes?

No.

They are

Read Only.

---

# Database Connections

Application

maintains

two connection strings.

```text
Primary

↓

Write Connection

--------------------

Replica

↓

Read Connection
```

Example

```json
{
  "PrimaryConnection":"...",

  "ReadConnection":"..."
}
```

---

# Repository Example

```csharp
public class PostRepository
{
    public Task<Post> GetPost()
    {
        // Read Replica
    }

    public Task AddPost()
    {
        // Primary Database
    }
}
```

---

# Advantages

✅ Read Scalability

✅ Lower CPU

✅ Lower Lock Contention

✅ Better Performance

✅ Easy Horizontal Scaling

---

# Problems Still Remaining

Suppose

One post

goes viral.

```
100 Million

Reads
```

Still

Database

must answer.

Database

becomes expensive.

Can we avoid

asking database

every time?

Yes.

Need

```
Cache
```

---

# Evolution

Version 1

```
App

↓

Database
```

---

Version 2

```
Apps

↓

Primary Database
```

---

Version 3

```
Apps

↓

Primary

↓

Replica
```

---

# Real Production Example

Instagram

Meta

Netflix

Amazon

Almost every

large system

has

```
Primary

+

Multiple Read Replicas
```

before introducing

complex

sharding.

---

# Interview Questions

## Q1. Why do we need Read Replicas?

**Expected Answer**

Most applications are read-heavy. Read replicas distribute SELECT queries, reducing load on the primary database and improving scalability.

---

## Q2. Why can't we write to replicas?

**Expected Answer**

If multiple databases accept independent writes, data diverges and consistency becomes extremely difficult. One primary ensures a single source of truth.

---

## Q3. What is Replication Lag?

**Expected Answer**

Replication lag is the delay between a successful write on the primary database and the moment that write becomes visible on a replica.

---

## Q4. How do you handle "I uploaded a photo but can't see it"?

**Expected Answer**

After a successful write, temporarily read from the primary database (Read-After-Write consistency) before routing future reads back to replicas.

---

# Final Architecture

```text
                          Internet
                              │
                              ▼
                    ┌─────────────────┐
                    │ Load Balancer   │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
    ┌──────────┐      ┌──────────┐      ┌──────────┐
    │ App #1   │      │ App #2   │      │ App #3   │
    └────┬─────┘      └────┬─────┘      └────┬─────┘
         │                 │                 │
         └──────────┬──────┴──────┬──────────┘
                    │             │
             Writes │             │ Reads
                    ▼             ▼
          ┌────────────────┐   ┌────────────────┐
          │ Primary DB     │──▶│ Read Replica 1 │
          └────────────────┘   └────────────────┘
                    │
                    └──────────▶┌────────────────┐
                                │ Read Replica 2 │
                                └────────────────┘
```

---

# End of Chapter 4

## Current Bottleneck

The database read problem is solved.

However, a new problem appears:

```
User opens feed

↓

Replica

↓

Reads same post

↓

Again

↓

Again

↓

Again

↓

Millions of identical SELECT queries
```

Even replicas are repeatedly executing the **same read queries**.

**Chapter 5** will introduce **Redis Cache**, explaining:

- Why caching is needed
- Cache hit vs cache miss
- What should and shouldn't be cached
- Cache invalidation
- Feed caching
- User profile caching
- Session storage
- Cache eviction strategies (LRU, TTL)
- Redis architecture
- How Instagram reduces database traffic by over 90%