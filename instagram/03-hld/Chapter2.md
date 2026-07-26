# Instagram System Design - Chapter 2
# Scaling to 100,000+ Users (Separate Application Server & Database Server)

> **Learning Goal**
>
> In Chapter 1, everything ran on a single machine.
>
> In this chapter, we'll understand:
>
> - Why that architecture starts failing
> - How senior engineers identify bottlenecks
> - Why the database is the first thing to separate
> - Why we still don't need Redis or Microservices
> - How the architecture evolves naturally

---

# Recap of Chapter 1

We had

```text
                Users

                  │

                  ▼

      ┌─────────────────────┐
      │ Single Server        │
      │                     │
      │ ASP.NET Core        │
      │ SQL Server          │
      │ Uploaded Images     │
      └─────────────────────┘
```

Everything was running on

- Same CPU
- Same RAM
- Same Disk
- Same Network

This worked perfectly for

```
1000 Users
```

---

# Business Growth

Instagram becomes popular.

Now assume

| Metric | Value |
|---------|---------|
| Registered Users | 100,000 |
| Daily Active Users | 20,000 |
| Concurrent Users | 3,000 |
| Posts Per Day | 200,000 |
| Likes Per Day | 3 Million |
| Comments Per Day | 500,000 |

---

# First Question

Will our single server still work?

Maybe.

But let's calculate.

---

# Capacity Calculation

Suppose

Each API request

takes

```
80 ms
```

Average Requests

```
1 Million/day
```

Average QPS

```
1,000,000

/

86,400

=

11.5 QPS
```

Looks fine.

But...

Peak Traffic

```
11.5

×

10

=

115 QPS
```

Now things become interesting.

---

# What Happens Internally?

Every request goes through

```text
HTTP Request

↓

Kestrel

↓

Controller

↓

Service

↓

Entity Framework

↓

SQL Server

↓

Disk

↓

Return
```

Notice

Everything still runs

on one machine.

---

# CPU Usage

Now think carefully.

Same CPU handles

```text
HTTP Requests

+

Business Logic

+

Entity Framework

+

SQL Queries

+

Disk IO

+

Image Upload

+

Operating System
```

Everything is competing

for

```
Same CPU
```

---

# Memory Usage

ASP.NET

needs memory.

SQL Server

needs memory.

Operating System

needs memory.

Image Upload

needs memory.

Soon

```
16 GB RAM
```

becomes

```
100%

Used
```

---

# Disk IO

Remember

Images are stored

on

```
Local Disk
```

SQL Server

also reads

from

```
Same Disk
```

Now

Two applications

fight

for disk.

```text
SQL Server

↓

Read Customer

↓

Disk Busy

↓

Image Upload

↓

Disk Busy

↓

SQL Waits
```

Performance drops.

---

# Problem 1

Database and Application

fight

for CPU.

---

# Problem 2

Database and Images

fight

for Disk.

---

# Problem 3

One machine crashes

↓

Entire Instagram

goes offline.

---

# Single Point of Failure

Current Architecture

```text
Users

↓

Server

↓

Crash

↓

Everything Down
```

---

# Question

What is the easiest solution?

Many juniors answer

```
Microservices
```

Wrong.

Senior engineers ask

> Can I solve this with one small architectural change?

Answer

```
Yes.
```

---

# Vertical Scaling

Buy a larger server.

Example

Current

```
8 Core

16 GB RAM
```

Upgrade

↓

```
32 Core

128 GB RAM
```

Advantages

- Simple
- No code changes

Disadvantages

- Expensive
- Limited
- Doesn't remove single point of failure

---

# Is Vertical Scaling Enough?

Initially

Yes.

Many startups do exactly this.

But eventually

Even the biggest server

has limits.

---

# Better Solution

Separate Database.

---

# New Architecture

```text
                 Users

                   │

                   ▼

        ┌───────────────────┐
        │ ASP.NET Core App  │
        └─────────┬─────────┘
                  │

                  ▼

         SQL Network Connection

                  │

                  ▼

        ┌───────────────────┐
        │ SQL Server        │
        └───────────────────┘
```

---

# Why Separate Database?

Before

```text
Application

↓

Same CPU

↓

SQL Server
```

Now

```text
Application Server

CPU

RAM

Disk

--------------------

Database Server

CPU

RAM

Disk
```

Each gets

its own resources.

---

# Resource Comparison

## Before

```text
CPU

──────────────

ASP.NET

SQL

Windows

Images
```

Everyone shares.

---

## After

```text
Server 1

CPU

↓

ASP.NET

Images

---------------------

Server 2

CPU

↓

SQL Server
```

No competition.

---

# Request Flow

Earlier

```text
User

↓

Application

↓

Local SQL

↓

Return
```

Now

```text
User

↓

Application

↓

Network

↓

SQL Server

↓

Network

↓

Application

↓

User
```

---

# Is Network Slow?

Interview Question.

Many people say

Yes.

Reality

Inside Data Center

Latency

```
0.2 ms

to

2 ms
```

Negligible.

Benefits

are much greater.

---

# Database Connections

Previously

Application

used

Local Memory.

Now

Application opens

TCP Connection

to SQL Server.

Entity Framework

↓

ADO.NET

↓

Connection Pool

↓

SQL Server

---

# Why Connection Pool?

Wrong

Every request

creates

new connection.

```text
Request

↓

Open SQL Connection

↓

Query

↓

Close
```

Very expensive.

---

# Correct

```text
Application

↓

Connection Pool

↓

Reuse Existing Connections

↓

SQL Server
```

---

# Example

Pool Size

```
100 Connections
```

Request arrives

↓

Borrow connection

↓

Execute query

↓

Return connection

No new TCP handshake.

---

# Images

Where are images?

Still

```
Application Server
```

We haven't solved

that problem yet.

It will become

Chapter 5.

---

# Database Design

No change.

Still

```text
User

Post

Comment

Like

Follow
```

Good design

doesn't change.

Only deployment changes.

---

# Request Example

User opens Instagram.

```text
Mobile App

↓

GET /feed

↓

ASP.NET

↓

SQL Server

↓

Read Posts

↓

Return JSON

↓

Display Feed
```

---

# Upload Example

```text
User

↓

POST /upload

↓

ASP.NET

↓

Save Image

↓

Insert Post

↓

SQL Server

↓

Success
```

---

# What Improved?

CPU

Before

```
Shared
```

Now

```
Dedicated
```

---

RAM

Before

```
Competing
```

Now

```
Independent
```

---

Disk

Before

```
Shared
```

Now

```
Separated
```

---

Database Performance

Improves dramatically.

---

# What Problems Still Exist?

Suppose

Application Server crashes.

```text
Users

↓

Application

↓

Crash
```

Instagram

Still Down.

---

Suppose

1000 Users

upload images.

Application

still

handles everything.

CPU

becomes

100%.

---

Suppose

5000 Users

open Feed.

One Application Server

must answer

everyone.

Impossible forever.

---

# Why Not Add Another Application Server?

Good question.

Can we simply do

```text
Server 1

ASP.NET

Server 2

ASP.NET
```

Not yet.

Because

How will users know

which server

to call?

Need something

in front.

That something is

```
Load Balancer
```

This is exactly

our next chapter.

---

# Evolution So Far

## Version 1

```text
Users

↓

Single Server

↓

App + SQL
```

---

## Version 2

```text
Users

↓

Application Server

↓

Database Server
```

Small change.

Huge improvement.

---

# Why We Still Don't Need

## Redis

Database

is fast enough.

---

## Kafka

Upload

still synchronous.

---

## CDN

Images

still local.

---

## Microservices

One team.

One deployment.

Still fine.

---

## Kubernetes

Two servers.

No orchestration required.

---

# Advantages

✅ Better database performance

✅ Easier database upgrades

✅ Independent backups

✅ Independent monitoring

✅ Better CPU utilization

✅ Better memory utilization

---

# Disadvantages

❌ Still one application server

❌ Still one point of failure

❌ Images still local

❌ No horizontal scaling

❌ No failover

---

# Real Production Example

Many startups evolve exactly like this:

```text
Phase 1

App + Database

↓

Phase 2

Separate Database

↓

Phase 3

Load Balancer

↓

Multiple App Servers

↓

Then Redis

↓

Then CDN

↓

Then Queues

↓

Then Microservices (only if justified)
```

Notice:

**Microservices are near the end, not the beginning.**

---

# Key Interview Questions

## Q1. Why is the database usually separated before the application?

**Expected Answer**

The database is resource-intensive. Separating it gives dedicated CPU, RAM, and disk resources, significantly improving performance without changing the application code.

---

## Q2. Why is network latency acceptable?

**Expected Answer**

Application and database servers are typically in the same data center or availability zone, where latency is usually less than a few milliseconds.

---

## Q3. Why not immediately add Redis?

**Expected Answer**

Caching introduces additional complexity (cache invalidation, consistency, monitoring). If the database can comfortably handle the load, Redis provides little value.

---

## Q4. What is now the biggest bottleneck?

**Answer**

The **single application server**.

If it crashes or reaches CPU limits, the entire application becomes unavailable.

---

# Architecture at the End of Chapter 2

```text
                    Internet
                        │
                        ▼
                ┌────────────────┐
                │ Mobile Clients │
                └───────┬────────┘
                        │
                        ▼
          ┌────────────────────────────┐
          │ ASP.NET Core Application   │
          │                            │
          │ Controllers                │
          │ Services                   │
          │ Entity Framework           │
          └─────────────┬──────────────┘
                        │
            SQL Connection (TCP)
                        │
                        ▼
          ┌────────────────────────────┐
          │ SQL Server                 │
          │ User                       │
          │ Post                       │
          │ Like                       │
          │ Comment                    │
          │ Follow                     │
          └────────────────────────────┘
```

---

# End of Chapter 2

## Current Bottleneck

```text
                Users
                  │
                  ▼
      ┌─────────────────────┐
      │  Application Server │  ❌ Single Point of Failure
      └─────────┬───────────┘
                │
                ▼
      ┌─────────────────────┐
      │    Database Server  │
      └─────────────────────┘
```

The application server has become the bottleneck.

**Chapter 3** will solve this by introducing:

- Multiple application servers
- Load Balancer
- Stateless application design
- Session management
- Horizontal scaling
- Health checks
- Rolling deployments
- Blue-Green deployment basics
- Request routing
- Why sticky sessions become a problem