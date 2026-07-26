# Instagram System Design - Chapter 3
# Horizontal Scaling with Multiple Application Servers & Load Balancer

> **Learning Goal**
>
> In Chapter 2, we solved the database bottleneck by moving SQL Server to its own machine.
>
> But now a new bottleneck appears.
>
> In this chapter we'll learn:
>
> - Why one application server is not enough
> - What a Load Balancer is
> - How requests are distributed
> - Why applications must become stateless
> - How horizontal scaling works
> - Why this is one of the biggest architectural milestones

---

# Recap

Current Architecture

```text
                  Users

                    │

                    ▼

         ┌────────────────────┐
         │ Application Server │
         └─────────┬──────────┘
                   │
                   ▼
          ┌──────────────────┐
          │   SQL Server      │
          └──────────────────┘
```

Database has its own server.

Everything looks good.

---

# Business Growth

Instagram becomes more popular.

Now we have

| Metric | Value |
|---------|--------|
| Registered Users | 5 Million |
| Daily Active Users | 1 Million |
| Concurrent Users | 100,000 |
| Peak Requests | 5,000 RPS |

---

# Can One Application Server Handle This?

Let's calculate.

Assume

```
One Application Server

↓

Can process

1000 Requests/sec
```

Peak Traffic

```
5000 Requests/sec
```

Required

```
5000

/

1000

=

5 Servers
```

Immediately

One server is insufficient.

---

# Problem 1

CPU

```
100%

Used
```

---

# Problem 2

Memory

```
GC

starts

running frequently
```

Response time increases.

---

# Problem 3

Server crashes.

Entire Instagram

becomes unavailable.

---

# Single Point of Failure

Current

```text
Users

↓

Application Server

↓

Crash

↓

Instagram Down
```

---

# Senior Engineer Thinking

Instead of buying

```
One Huge Server
```

Let's buy

```
5 Smaller Servers
```

This is called

```
Horizontal Scaling
```

---

# Vertical Scaling

```text
8 CPU

↓

32 CPU

↓

64 CPU
```

Eventually

No larger machine exists.

---

# Horizontal Scaling

```text
Server 1

Server 2

Server 3

Server 4

Server 5
```

Now

Traffic

is shared.

---

# New Problem

We now have

```
5 Servers
```

Question

How does the client know

which server to call?

Example

```text
Phone

↓

Server 1?

or

Server 2?

or

Server 3?

```

Impossible.

Need

Someone

to decide.

---

# Enter Load Balancer

A Load Balancer sits

in front

of all servers.

```text
Users

↓

Load Balancer

↓

Server 1

Server 2

Server 3
```

---

# Architecture

```mermaid
flowchart TD

A[Mobile App]

-->

LB[Load Balancer]

LB

-->S1[Application Server 1]

LB

-->S2[Application Server 2]

LB

-->S3[Application Server 3]

S1-->DB[(SQL Server)]

S2-->DB

S3-->DB
```

---

# What Does Load Balancer Do?

Think of a restaurant.

Customers arrive.

Receptionist decides

which table

is available.

Receptionist

=

Load Balancer

Tables

=

Application Servers

---

# Internal Working

Request arrives

```text
User

↓

Load Balancer

↓

Chooses Best Server

↓

Returns Response
```

---

# Load Balancing Algorithms

## 1. Round Robin

Most common.

Requests

```text
Request 1

↓

Server 1

Request 2

↓

Server 2

Request 3

↓

Server 3

Request 4

↓

Server 1
```

Everyone gets equal work.

---

## Example

10 Requests

```
Server 1

3 Requests

Server 2

3 Requests

Server 3

4 Requests
```

---

# 2. Least Connections

Suppose

```text
Server 1

100 Active Requests

Server 2

20 Active Requests

Server 3

50 Active Requests
```

Next request

goes to

```
Server 2
```

Because

least work.

---

# 3. Least Response Time

Measures

```
Current Response Time
```

Chooses

Fastest server.

---

# 4. Weighted Round Robin

Suppose

```text
Server 1

32 CPU

Server 2

8 CPU

Server 3

8 CPU
```

Server 1

gets

more requests.

---

# What Happens Internally?

Client sends

```
GET /feed
```

↓

Load Balancer receives.

↓

Checks

Healthy Servers.

↓

Selects one.

↓

Forwards request.

↓

Returns response.

Client never knows.

---

# Health Check

Question

What if

Server 2

dies?

Load Balancer

continuously checks.

Example

Every

```
5 Seconds
```

Calls

```text
GET /health
```

If

Server responds

```
200 OK
```

Healthy.

Else

Remove

from rotation.

---

# Example

Before

```text
LB

↓

S1

S2

S3
```

S2 crashes

↓

Load Balancer becomes

```text
LB

↓

S1

S3
```

Users

don't notice.

---

# How Health Check Works

Application exposes

```http
GET /health
```

Returns

```json
{
  "status": "Healthy"
}
```

Load Balancer

checks continuously.

---

# Important Question

Can users login?

Yes.

But

Where is login information stored?

---

# Session Problem

Suppose

User logs in.

Request

```text
↓

Server 1
```

Server 1 stores

```
Session

in Memory
```

Next request

goes to

```
Server 3
```

Server 3 says

```
Who are you?
```

Because

session exists

only

inside Server 1.

---

# Example

```text
Request 1

↓

Server 1

(Session Created)

------------

Request 2

↓

Server 3

(Session Missing)
```

User gets logged out.

---

# Solution 1 (Bad)

Sticky Sessions

Meaning

Always send

same user

to

same server.

Example

```text
Amit

↓

Server 2

Always
```

---

# Problems with Sticky Sessions

Suppose

Server 2 crashes.

Amit's session

gone.

Also

Server 2

may become overloaded.

Not ideal.

---

# Better Solution

Stateless Application

Never store

User Session

inside

Application Server.

Instead

Store

JWT

inside Client.

Client sends

```http
Authorization

Bearer Token
```

Every request.

Now

Any server

can process.

---

# Stateless Architecture

```text
Request

↓

JWT

↓

Server 1

OR

Server 2

OR

Server 3

```

No dependency.

---

# Why Stateless?

Because

Application Servers

become

interchangeable.

---

# Example

Request 1

```text
↓

Server 1
```

Request 2

```text
↓

Server 3
```

Request 3

```text
↓

Server 2
```

Everything works.

---

# Database Connections

Question

Now

Three servers.

Does each

create SQL Connections?

Yes.

Each server

has

its own

Connection Pool.

Example

```text
Server 1

100 Connections

Server 2

100 Connections

Server 3

100 Connections
```

Total

```
300 Connections
```

Need to size SQL Server accordingly.

---

# Request Flow

```text
User

↓

Load Balancer

↓

Application Server

↓

Entity Framework

↓

Connection Pool

↓

SQL Server

↓

Response

↓

User
```

---

# Can We Add More Servers?

Yes.

Need

more capacity?

Just add

```
Server 4

Server 5

Server 6
```

No application changes.

This is

Horizontal Scaling.

---

# Auto Scaling

Suppose

CPU

goes above

```
70%
```

Cloud

automatically starts

new server.

Example

```text
3 Servers

↓

Traffic Increased

↓

5 Servers

↓

Traffic Drops

↓

2 Servers
```

Very common in Azure and AWS.

---

# What Problems Still Exist?

Application Servers

are solved.

But

Database

is still

one machine.

All servers

read

and write

to

same database.

Soon

Database

becomes

next bottleneck.

---

# Evolution

## Version 1

```text
App + SQL
```

---

## Version 2

```text
App

↓

SQL
```

---

## Version 3

```text
Users

↓

Load Balancer

↓

App 1

App 2

App 3

↓

SQL
```

---

# Advantages

✅ High Availability

✅ Easy Scaling

✅ Better Performance

✅ Fault Tolerance

✅ Rolling Deployments

✅ Zero Downtime Deployments

---

# Disadvantages

❌ Database still single

❌ Images still local

❌ Feed queries becoming expensive

❌ No cache

---

# Real Production Example

Most enterprise systems today start with this architecture.

```text
Internet

↓

Azure Front Door / Nginx / AWS ALB

↓

Multiple ASP.NET Servers

↓

Single SQL Database
```

This architecture can often support **hundreds of thousands of users** before additional components are required.

---

# Interview Questions

## Q1. Why do we need a Load Balancer?

**Expected Answer**

A load balancer distributes incoming requests across multiple application servers, preventing overload, improving availability, and eliminating a single application server bottleneck.

---

## Q2. Why are sticky sessions discouraged?

**Expected Answer**

They reduce load distribution efficiency and create dependencies between users and specific servers. If a server fails, users lose their sessions.

---

## Q3. What is a stateless application?

**Expected Answer**

A stateless application does not store client-specific session information in server memory. Every request contains all required context (such as a JWT), allowing any application server to process it.

---

## Q4. Can horizontal scaling solve every problem?

**Expected Answer**

No. It solves application layer scaling, but the database can still become the bottleneck.

---

# Final Architecture

```text
                    Internet
                        │
                        ▼
              ┌───────────────────┐
              │   Load Balancer   │
              └─────────┬─────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
 ┌────────────┐  ┌────────────┐  ┌────────────┐
 │ ASP.NET #1 │  │ ASP.NET #2 │  │ ASP.NET #3 │
 └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
       │               │               │
       └───────────────┼───────────────┘
                       ▼
              ┌───────────────────┐
              │    SQL Server     │
              └───────────────────┘
```

---

# End of Chapter 3

## Current Bottleneck

```text
Users
   │
   ▼
Load Balancer
   │
   ▼
App 1   App 2   App 3
   │       │       │
   └───────┼───────┘
           ▼
      SQL Server   ❌
```

The **database** is now the bottleneck.

**Chapter 4** will introduce:

- Read Replicas
- Read/Write Separation
- Database Replication
- Replication Lag
- Read Scaling
- Why Instagram can now handle millions of feed requests without overloading the primary database.