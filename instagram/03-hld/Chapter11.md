# Instagram System Design - Chapter 11
# Microservices Architecture - Breaking the Monolith

> **Learning Goal**
>
> So far, we've focused on scaling infrastructure.
>
> Now we'll focus on **scaling the application itself**.
>
> This chapter explains:
>
> - Why Monoliths become difficult
> - How to identify Microservices
> - Service Boundaries
> - Database per Service
> - API Gateway
> - Service-to-Service Communication
> - Synchronous vs Asynchronous Communication
> - Saga Pattern
> - Distributed Transactions
> - Circuit Breaker
> - Service Discovery
> - Observability
> - Complete Request Flow

---

# Recap

Our infrastructure now looks like this.

```text
                 Global Load Balancer

                        │

                Multiple Regions

                        │

             Multiple App Servers

                        │

      Redis + SQL + Queue + Storage + CDN
```

Infrastructure is scalable.

But our application has become huge.

---

# Current Application

Imagine all Instagram features are inside one application.

```text
Instagram.exe

|

|-- Login

|-- Registration

|-- User Profile

|-- Feed

|-- Upload

|-- Comments

|-- Likes

|-- Search

|-- Notifications

|-- Analytics

|-- AI

|-- Stories

|-- Reels

|-- Messaging
```

One project.

Millions of lines of code.

---

# Problems with Monolith

## Problem 1

One Small Change

Suppose

Developer changes

```
Notification Code
```

Need to deploy

entire application.

---

# Problem 2

Deployment

```text
Login

Feed

Upload

Comments

Likes

Search
```

All restart.

Entire application

experiences deployment.

---

# Problem 3

Scaling

Suppose

Search

becomes busy.

Current architecture

```text
Instagram

↓

Scale Entire Application
```

Even though

only

Search

needs more servers.

Waste of resources.

---

# Problem 4

Different Teams

Imagine

500 Developers.

Everyone

works

inside

same project.

Merge conflicts.

Huge build times.

Difficult ownership.

---

# Senior Engineer Thinking

Question

Can we divide

Instagram

into

smaller applications?

Yes.

---

# Step 1 - Identify Business Domains

Never split randomly.

Split by

Business Capability.

Ask

"What does the business do?"

Instagram has

```
User Management

Feed

Posts

Media

Comments

Likes

Notifications

Search

Messaging

Analytics

Recommendations
```

Each becomes

one service.

---

# New Architecture

```text
Instagram

↓

User Service

Post Service

Media Service

Feed Service

Comment Service

Like Service

Search Service

Notification Service

Analytics Service

Recommendation Service
```

---

# Service Responsibilities

## User Service

Owns

```
Registration

Login

Profile

Followers

Following
```

---

## Post Service

Owns

```
Create Post

Delete Post

Edit Caption

Post Metadata
```

---

## Media Service

Owns

```
Upload Image

Video Upload

Compression

Thumbnail

Object Storage
```

---

## Feed Service

Owns

```
Home Feed

Timeline

Feed Cache

Feed Ranking
```

---

## Comment Service

Owns

```
Comments

Replies

Comment Count
```

---

## Like Service

Owns

```
Likes

Unlike

Like Count
```

---

## Notification Service

Owns

```
Push Notification

Email

SMS
```

---

## Search Service

Owns

```
Search User

Search Hashtag

Search Post
```

---

## Analytics Service

Owns

```
User Statistics

Trending

Reports
```

---

# Why Separate Services?

Imagine

Search receives

```
100,000 Requests/sec
```

Feed

receives

```
5,000 Requests/sec
```

Scale

only

Search.

No need

to scale

Feed.

---

# Architecture

```mermaid
flowchart TD

Gateway

-->

UserService

Gateway

-->

PostService

Gateway

-->

FeedService

Gateway

-->

CommentService

Gateway

-->

NotificationService
```

---

# Database Per Service

Very important interview topic.

Question

Should every service

share

one database?

Many beginners say

```
Yes
```

Wrong.

---

# Why Not?

Imagine

Feed Service

changes

User Table.

Now

User Service

breaks.

High coupling.

---

# Correct Design

Each service

owns

its own database.

```text
User Service

↓

User Database

---------------------

Post Service

↓

Post Database

---------------------

Comment Service

↓

Comment Database
```

---

# Architecture

```text
User Service

↓

UserDB

-------------------

Post Service

↓

PostDB

-------------------

Feed Service

↓

FeedDB
```

---

# Rule

```
One Service

↓

One Database
```

Other services

must never

directly access

another service's database.

---

# Wrong

```text
Feed Service

↓

User Database
```

Never.

---

# Correct

```text
Feed Service

↓

User Service API

↓

User Database
```

---

# API Gateway

Question

Client wants

Feed.

Should it call

10 services?

No.

Need

single entry point.

---

# API Gateway

```text
Mobile App

↓

API Gateway

↓

Microservices
```

---

# Responsibilities

API Gateway handles

- Authentication
- Routing
- Rate Limiting
- SSL
- Logging
- API Versioning

---

# Example

Client calls

```http
GET /feed
```

Gateway

routes

to

Feed Service.

---

# Authentication

JWT

validated

once

at Gateway.

Services

trust

Gateway.

---

# Service Communication

Question

How do

services

talk?

Two ways.

---

# Synchronous

Example

Feed Service

needs

User Name.

Flow

```text
Feed

↓

User Service

↓

Response
```

HTTP

or

gRPC.

---

# Asynchronous

Example

Post Uploaded.

Feed

doesn't call

Notification.

Instead

publishes

event.

---

# Flow

```text
Post Created

↓

Kafka

↓

Notification

↓

Analytics

↓

Search
```

---

# When to Use HTTP?

Need

Immediate Response.

Example

```
Login

Get User

Validate Token
```

---

# When to Use Queue?

Need

Background Work.

Example

```
Notification

Analytics

Thumbnail

Email
```

---

# Complete Upload Flow

User uploads

photo.

---

Step 1

```text
Mobile

↓

API Gateway
```

---

Step 2

```text
Gateway

↓

Media Service
```

---

Step 3

Media Service

uploads

to Storage.

---

Step 4

Media Service

calls

Post Service.

---

Step 5

Post Service

stores metadata.

---

Step 6

Post Service

publishes

```
PostCreated
```

event.

---

Step 7

Consumers

receive event.

```text
Feed Service

Notification

Analytics

Search
```

Everything

independent.

---

# Sequence Diagram

```mermaid
sequenceDiagram

User->>Gateway: Upload

Gateway->>Media: Upload

Media->>Storage: Save Image

Storage-->>Media: URL

Media->>Post: Save Metadata

Post-->>Media: Success

Post->>Kafka: Publish Event

Kafka->>Feed: Update Feed

Kafka->>Notification: Send Push

Kafka->>Analytics: Record Event

Media-->>Gateway: Success

Gateway-->>User: 201 Created
```

---

# Service Discovery

Question

Feed Service

needs

User Service.

How does it know

IP Address?

Hardcoding?

No.

---

# Service Registry

Every service

registers.

Example

```text
User Service

↓

10.0.0.15

Feed Service

↓

10.0.0.21
```

Services

ask registry.

---

# Architecture

```text
Feed

↓

Service Registry

↓

User Service Address

↓

Call User Service
```

---

# Circuit Breaker

Suppose

Notification Service

goes down.

Should

Post Upload

also fail?

No.

---

# Without Circuit Breaker

```text
Post

↓

Notification

↓

Timeout

↓

Upload Failed
```

Bad.

---

# With Circuit Breaker

```text
Post

↓

Notification Down

↓

Skip Notification

↓

Upload Success
```

Users

still upload.

---

# Bulkhead Pattern

Imagine

Notification

uses

all threads.

Feed

cannot respond.

Bulkhead

creates

separate resources.

Example

```text
Thread Pool

Feed

100 Threads

Notification

20 Threads
```

Isolation.

---

# Distributed Transactions

Question

Suppose

Media Upload

succeeds.

Database Save

fails.

Need rollback?

Across

multiple services.

Very difficult.

---

# Traditional Transaction

```text
SQL

BEGIN

INSERT

UPDATE

COMMIT
```

Works

inside

one database.

---

# Microservices

Different databases.

Need

Saga Pattern.

---

# Saga Pattern

Instead of

one big transaction,

perform

small transactions.

---

# Example

```text
Media Upload

↓

Success

↓

Save Post

↓

Success

↓

Notification

↓

Fails
```

Compensating Action

```
Delete Uploaded Image
```

Restore consistency.

---

# Observability

Hundreds

of services.

Need

visibility.

---

# Metrics

Every service

reports

```
CPU

Memory

Latency

Errors

QPS
```

---

# Logs

Each service

generates logs.

Need

central logging.

---

# Distributed Tracing

Suppose

Feed API

takes

3 seconds.

Which service

is slow?

Need tracing.

---

# Example

```text
Gateway

↓

Feed

↓

User

↓

Post

↓

Redis

↓

SQL
```

Trace

shows

where time

was spent.

---

# OpenTelemetry

Industry standard

for

Tracing

Metrics

Logs.

---

# Current Architecture

```mermaid
flowchart TD

Client

-->

Gateway

Gateway

-->User

Gateway

-->Feed

Gateway

-->Post

Gateway

-->Media

Gateway

-->Search

Post

-->Kafka

Kafka

-->Notification

Kafka

-->Analytics

Kafka

-->Feed

User-->UserDB

Post-->PostDB

Feed-->FeedDB

Search-->SearchDB
```

---

# Advantages

✅ Independent Deployment

✅ Independent Scaling

✅ Fault Isolation

✅ Smaller Codebases

✅ Team Ownership

✅ Technology Flexibility

---

# Disadvantages

❌ Higher Complexity

❌ Network Calls

❌ Distributed Debugging

❌ Eventual Consistency

❌ Monitoring Complexity

---

# Common Mistakes

### ❌ Splitting Too Early

A startup with

5 developers

doesn't need

20 microservices.

---

### ❌ Shared Database

Two services

sharing

same database.

Very common mistake.

---

### ❌ Synchronous Chains

```text
A

↓

B

↓

C

↓

D

↓

E
```

One service fails.

Everything fails.

---

### ❌ Ignoring Idempotency

Duplicate events

cause

duplicate notifications.

---

# Interview Questions

## Q1. Why move from Monolith to Microservices?

**Expected Answer**

To enable independent deployment, scaling, team ownership, and fault isolation as the application and engineering organization grow.

---

## Q2. Why should every microservice own its own database?

**Expected Answer**

Database ownership prevents tight coupling. Services interact through APIs or events instead of reading each other's tables directly.

---

## Q3. When should services communicate synchronously?

**Expected Answer**

For immediate request/response operations such as authentication, fetching user details, or validating permissions.

---

## Q4. When should services communicate asynchronously?

**Expected Answer**

For background work such as notifications, analytics, indexing, thumbnail generation, and feed updates.

---

## Q5. What problem does the Saga Pattern solve?

**Expected Answer**

It provides a way to maintain consistency across multiple services and databases using local transactions and compensating actions instead of distributed database transactions.

---

## Q6. Why is API Gateway important?

**Expected Answer**

It provides a single entry point for clients and centralizes routing, authentication, rate limiting, logging, SSL termination, and API versioning.

---

# Final Architecture

```text
                         Mobile App
                              │
                              ▼
                       API Gateway
                              │
 ┌────────────┬────────────┬────────────┬────────────┐
 ▼            ▼            ▼            ▼            ▼
User      Feed        Post       Media      Search
Service   Service     Service    Service    Service
 │            │            │           │          │
 ▼            ▼            ▼           ▼          ▼
UserDB     FeedDB      PostDB     Object      SearchDB
                                     Storage
                   │
                   ▼
                 Kafka
     ┌────────────┼───────────────┬──────────────┐
     ▼            ▼               ▼              ▼
Notification  Analytics    Recommendation   Moderation
   Service      Service        Service         Service
```

---

# End of Chapter 11

## Current State

We now have a production-grade Instagram architecture with:

- ✅ API Gateway
- ✅ Microservices
- ✅ Database per Service
- ✅ Redis
- ✅ CDN
- ✅ Object Storage
- ✅ Kafka/Event-Driven Communication
- ✅ Background Workers
- ✅ Multi-Region Deployment
- ✅ Feed Generation
- ✅ Global Scalability

The final chapter would focus on **Production Hardening**, including:

- Security (OAuth2, JWT, API Keys, Service-to-Service Auth)
- Rate Limiting
- WAF
- DDoS Protection
- Feature Flags
- Canary & Blue-Green Deployments
- Monitoring (Prometheus, Grafana)
- Logging (ELK)
- Distributed Tracing (OpenTelemetry)
- SLO, SLA, SLI
- Chaos Engineering
- Cost Optimization
- Complete end-to-end production architecture.