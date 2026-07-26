# Instagram System Design - Chapter 10
# Global Multi-Region Architecture (Worldwide Deployment)

> **Learning Goal**
>
> Until now, we assumed Instagram runs from one region.
>
> In reality, Instagram serves users from **every continent**.
>
> This chapter explains:
>
> - Why one region is not enough
> - Multi-Region Deployment
> - Active-Active vs Active-Passive
> - Global Load Balancer
> - Geo DNS
> - Cross-Region Replication
> - Disaster Recovery
> - RPO & RTO
> - CAP Theorem in Production
> - How Instagram survives an entire data center failure

---

# Recap

Current Architecture

```text
               Internet

                   │

          Global Load Balancer

                   │

             US Region Only

                   │

        Load Balancer

     App Servers

     Redis

     SQL

     Storage

     Queue
```

Everything works.

But...

Everything is inside

```
One Region
```

---

# Problem 1 - Global Users

Instagram users are located in

```
USA

India

Japan

Germany

Brazil

Australia

Canada

South Africa
```

Question

Should

everyone

connect

to

USA?

---

# User in India

```text
India

↓

USA

↓

Instagram
```

Round Trip

```
250-350 ms
```

---

# User in Australia

```text
Australia

↓

USA

↓

Instagram
```

Even slower.

---

# Problem 2 - Data Center Failure

Imagine

AWS Virginia

goes down.

Current Architecture

```text
Users

↓

Virginia

↓

Down
```

Entire Instagram

Unavailable.

---

# Problem 3 - Natural Disaster

Suppose

- Fire
- Flood
- Earthquake
- Power Failure
- Network Outage

Entire Region

Unavailable.

---

# Problem 4 - Maintenance

Need to upgrade

database.

Need to restart

servers.

Current architecture

↓

Downtime.

---

# Think Like Meta

Question

How do we make Instagram

available

24×7?

Answer

Don't depend

on

one region.

---

# Multi-Region Deployment

Instead of

```text
USA
```

Deploy

```text
USA

Europe

India

Japan
```

Each region

contains

complete infrastructure.

---

# New Architecture

```text
                   Internet

                       │

             Global Load Balancer

      ┌────────────┼────────────┐

      ▼            ▼            ▼

 USA Region   Europe Region   India Region
```

---

# What Exists in Every Region?

Each region contains

```text
Application Servers

Redis

Queue

Storage

Database

Monitoring
```

Everything.

---

# Architecture

```mermaid
flowchart TD

Users

-->

GLB[Global Load Balancer]

GLB

-->US

GLB

-->EU

GLB

-->IN

US

-->USLB

EU

-->EULB

IN

-->INLB
```

---

# What is Global Load Balancer?

Earlier

Load Balancer

distributed traffic

between servers.

Now

Global Load Balancer

distributes traffic

between

Regions.

---

# Difference

Old

```text
Server1

Server2

Server3
```

New

```text
USA

India

Europe
```

---

# How Does It Work?

User

opens

Instagram.

DNS

detects

location.

Example

```
User

Pune
```

Global LB

routes

to

```
Mumbai Region
```

---

# Geo Routing

Example

| User Location | Region |
|---------------|---------|
| India | Mumbai |
| Japan | Tokyo |
| Germany | Frankfurt |
| USA | Virginia |
| Brazil | São Paulo |

---

# Why?

Latency.

---

# Example

Without Geo Routing

```text
India

↓

Virginia

↓

300 ms
```

---

With Geo Routing

```text
India

↓

Mumbai

↓

20 ms
```

Huge improvement.

---

# Regional Architecture

Every region

looks identical.

```text
Region

↓

Load Balancer

↓

App Servers

↓

Redis

↓

Primary DB

↓

Replicas

↓

Storage

↓

Queue
```

---

# New Question

Suppose

User uploads

photo

in India.

Should

USA

also know

about it?

Yes.

Need

Replication.

---

# Cross Region Replication

Example

```
India

↓

Upload

↓

India Database

↓

Replicate

↓

USA

↓

Europe
```

Now

Everyone

can see

new post.

---

# What is Replicated?

- User
- Post
- Likes
- Comments
- Followers

Not

Redis Cache.

---

# Why Not Redis?

Redis

contains

temporary data.

Can be rebuilt.

No need

to replicate.

---

# Replication Flow

```text
India DB

↓

Event

↓

Kafka

↓

USA DB

↓

Europe DB
```

Very common.

---

# Active-Passive Architecture

Meaning

Only

one region

accepts traffic.

Other region

waits.

---

# Example

```text
USA

↓

Handles Requests

Europe

↓

Standby
```

---

# Failure

USA crashes.

↓

Europe starts.

---

# Advantages

Simple.

---

# Disadvantages

Europe resources

mostly idle.

---

# Active-Active Architecture

Both regions

accept traffic.

```text
USA

↓

Users

------------------

Europe

↓

Users
```

Both

serve

traffic.

---

# Advantages

Better utilization.

Lower latency.

Better scalability.

---

# Disadvantages

Much harder.

Need

data synchronization.

---

# Which Does Instagram Use?

Large companies

like

Meta

typically use

```
Active-Active
```

with carefully designed data ownership and replication strategies.

---

# Conflict Problem

Suppose

User changes

bio

in India.

At same time

changes bio

in USA.

Which one wins?

---

# Conflict Resolution

Possible strategies

```
Last Write Wins

Timestamp

Version Number

Vector Clock

Business Rules
```

---

# Example

```text
Bio Update

10:00

↓

India

------------

Bio Update

10:01

↓

USA
```

Latest timestamp

wins.

---

# Disaster Recovery

Question

What if

entire

India region

fails?

---

# Flow

```text
India

↓

Down

↓

Global Load Balancer

↓

Route

↓

Singapore

or

Japan
```

Users

continue

working.

---

# RPO

Recovery Point Objective

Meaning

How much

data

can be lost?

---

# Example

Replication

every

```
5 Seconds
```

Failure

occurs.

Maximum

loss

```
5 Seconds
```

RPO

```
5 Seconds
```

---

# Better Example

```
Real-time Replication

↓

RPO

≈ 0
```

---

# RTO

Recovery Time Objective

Meaning

How long

until system

works again?

---

# Example

Region

fails.

Global LB

switches

within

```
2 Minutes
```

RTO

```
2 Minutes
```

---

# RPO vs RTO

| Metric | Meaning |
|----------|----------|
| RPO | Maximum acceptable data loss |
| RTO | Maximum acceptable downtime |

---

# Health Checks

Global LB

checks

every region.

```text
USA

Healthy

Europe

Healthy

India

Failed
```

Traffic

automatically

rerouted.

---

# Failover

Before

```text
Users

↓

India
```

After Failure

```text
Users

↓

Japan
```

Automatic.

---

# CAP Theorem

Three properties

```
Consistency

Availability

Partition Tolerance
```

Network partition

always possible.

Need

trade-off.

---

# Instagram Choice

Instagram

generally favors

```
Availability

+

Partition Tolerance
```

Temporary

eventual consistency

is acceptable.

---

# Example

User uploads

photo.

Friend

may see it

after

few hundred milliseconds.

Acceptable.

---

# Why?

Availability

is more important

than

perfect synchronization.

---

# Monitoring

Every region

reports

metrics.

Example

```
CPU

Memory

Errors

Latency

Replication Lag

Queue Length

Redis Memory
```

---

# Logging

Logs

remain

inside

region.

Critical events

may be

centralized.

---

# Deployment

New version

released.

Deploy

```
India

↓

Observe

↓

Europe

↓

Observe

↓

USA
```

Called

```
Canary Deployment
```

---

# Multi-Region Architecture

```mermaid
flowchart TD

Users

-->

DNS

DNS

-->US

DNS

-->EU

DNS

-->IN

US-->USDB

EU-->EUDB

IN-->INDB

USDB-->Kafka

Kafka-->EUDB

Kafka-->INDB
```

---

# Current Architecture

```text
                 Global DNS

                     │

         Global Load Balancer

     ┌──────────┼──────────┐

     ▼          ▼          ▼

 USA Region  Europe Region India Region

     │          │          │

 LB         LB         LB

     │          │          │

 Apps      Apps      Apps

     │          │          │

 Redis     Redis     Redis

     │          │          │

 PrimaryDB PrimaryDB PrimaryDB

     │          │          │

 Queue      Queue      Queue

     │          │          │

 Storage   Storage   Storage
```

---

# Advantages

✅ Low Latency

✅ High Availability

✅ Disaster Recovery

✅ Global Scalability

✅ Regional Independence

---

# Remaining Problem

Everything works.

But now

Instagram has

hundreds

of

microservices.

Example

```
User Service

Feed Service

Media Service

Comment Service

Like Service

Search Service

Notification Service

Analytics Service
```

Question

How do

these services

find

each other?

How do

they communicate?

How do

they authenticate?

How do

they version APIs?

This leads to

our next chapter.

---

# Interview Questions

## Q1. Why deploy in multiple regions?

**Expected Answer**

To reduce latency for global users, improve availability, and provide disaster recovery in case an entire region fails.

---

## Q2. Difference between Active-Active and Active-Passive?

| Active-Passive | Active-Active |
|---------------|---------------|
| One region serves traffic | Multiple regions serve traffic |
| Simpler | More complex |
| Lower cost | Better utilization |
| Higher failover time | Faster failover |

---

## Q3. What is RPO?

**Expected Answer**

The maximum acceptable amount of data that can be lost after a failure.

---

## Q4. What is RTO?

**Expected Answer**

The maximum acceptable amount of time required to restore the system after a failure.

---

## Q5. Why doesn't Redis replicate globally?

**Expected Answer**

Redis is a cache, not the source of truth. Cached data can be rebuilt from the database, so replicating it globally usually adds unnecessary complexity.

---

## Q6. Why does Instagram prefer Availability over Strong Consistency?

**Expected Answer**

Social media applications tolerate slight delays in data propagation. Showing a post a few hundred milliseconds later is acceptable, whereas making the application unavailable is not.

---

# End of Chapter 10

## Current Architecture Status

We now have:

✅ Multiple Application Servers

✅ Read Replicas

✅ Redis Cache

✅ Object Storage

✅ CDN

✅ Background Workers

✅ Hybrid Feed Generation

✅ Global Multi-Region Deployment

At this point, the infrastructure is highly scalable.

However, the application itself has grown into many independent services.

The next challenge is **service-to-service communication and microservice architecture**.

# Chapter 11 Preview - Microservices Architecture

We'll cover:

- Breaking the monolith
- Service boundaries
- Database per service
- API Gateway
- Service Discovery
- Synchronous vs Asynchronous communication
- Saga Pattern
- Distributed Transactions
- Circuit Breaker
- Bulkhead
- Service Mesh
- Observability
- OpenTelemetry
- Distributed Tracing
- Rate Limiting
- Authentication between services
- End-to-end request flow across 15+ services