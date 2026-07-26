# Instagram System Design - Final Chapter
# Complete Database Design - Thinking Like a Software Architect

> **Learning Goal**
>
> This is the final chapter of the Instagram System Design series.
>
> Up to this point, we've designed the infrastructure, microservices, caching, messaging, search, AI recommendation, and production architecture.
>
> Now we'll answer the most important architectural question:
>
> > **How do we design the database from scratch?**
>
> This is the skill interviewers expect from **Senior**, **Staff**, **Principal**, and **Architect** engineers.

---

# Before Creating Any Table

Most developers start with

```text
User Table

Post Table

Comment Table
```

This is the wrong approach.

An architect starts by asking

## Question 1

**What business capability am I designing?**

Examples

```text
Authentication

↓

User Service

---------------------

Posting

↓

Post Service

---------------------

Feed

↓

Feed Service

---------------------

Search

↓

Search Service
```

Business comes first.

Database comes later.

---

# Database Design Process

Always follow this order.

```text
Business Requirement

↓

Business Capability

↓

Microservice

↓

Entities

↓

Relationships

↓

Constraints

↓

Indexes

↓

Caching

↓

Partitioning

↓

Sharding
```

Never reverse this order.

---

# Step 1 - Identify Business Entities

Instagram has

```text
Users

Posts

Media

Comments

Likes

Followers

Messages

Notifications

Stories

Reels

Hashtags
```

Each noun usually becomes an entity.

---

# Step 2 - Decide Ownership

One of the biggest interview mistakes

is creating one huge database.

Instead ask

> Which service owns this entity?

| Entity | Owner Service |
|----------|---------------|
| User | User Service |
| Post | Post Service |
| Media | Media Service |
| Feed | Feed Service |
| Notification | Notification Service |
| Message | Messaging Service |
| Search Index | Search Service |
| Analytics | Analytics Service |

---

# Rule

```
One Service

↓

One Database
```

Never

```text
Feed Service

↓

Update User Database
```

Instead

```text
Feed Service

↓

Call User Service
```

or

Consume Event.

---

# Step 3 - Design Relationships

Think about

Cardinality.

---

## One-to-One

Example

```
User

↓

Settings
```

One user

has

one settings record.

---

## One-to-Many

Example

```
User

↓

Posts
```

One user

creates

many posts.

---

## Many-to-Many

Example

```
Followers
```

Rahul

follows

Amit.

Amit

follows

Neha.

Need

junction table.

---

# Database Overview

```mermaid
erDiagram

USERS ||--o{ POSTS : creates

POSTS ||--o{ COMMENTS : contains

POSTS ||--o{ LIKES : receives

USERS ||--o{ FOLLOWERS : follows

POSTS ||--o{ POST_MEDIA : contains

MEDIA ||--o{ POST_MEDIA : attached_to

CONVERSATIONS ||--o{ MESSAGES : has

USERS ||--o{ NOTIFICATIONS : receives
```

---

# User Database

## Users

```sql
Users

----------------------------

UserId (PK)

UserName (Unique)

Email (Unique)

DisplayName

PasswordHash

ProfileImage

Bio

CreatedAt
```

---

## Followers

```sql
Followers

----------------------------

FollowerId

FollowingId

CreatedAt
```

Primary Key

```sql
(FollowerId, FollowingId)
```

---

## Why Composite Key?

Question

Can Rahul

follow Amit

twice?

No.

Composite Key

prevents duplicates.

---

# Post Database

## Posts

```sql
Posts

----------------------------

PostId

UserId

Caption

Visibility

CreatedAt

Status
```

---

## PostMedia

Why separate?

Suppose

Instagram introduces

carousel posts.

One post

↓

Many media.

```sql
PostMedia

------------------------

PostId

MediaId

OrderNumber
```

---

# Media Database

```sql
Media

--------------------------

MediaId

StoragePath

ThumbnailPath

Width

Height

Duration

MediaType

Checksum

Status
```

Notice

No binary data.

Only metadata.

Actual files live in

Object Storage.

---

# Comment Database

```sql
Comments

--------------------------

CommentId

PostId

UserId

ParentCommentId

Comment

CreatedAt
```

---

# Why ParentCommentId?

Supports

Nested Replies.

Example

```text
Comment

↓

Reply

↓

Reply

↓

Reply
```

---

# Like Database

```sql
Likes

----------------------------

PostId

UserId

CreatedAt
```

Composite Key

```sql
(PostId, UserId)
```

One user

can like

only once.

---

# Notification Database

```sql
Notifications

--------------------------

NotificationId

UserId

ActorId

Type

ReferenceId

Status

CreatedAt
```

---

# Message Database

```sql
Messages

---------------------------

MessageId

ConversationId

SenderId

MediaId

Message

CreatedAt
```

---

# Search Database

Search

does NOT own

business tables.

Instead

stores indexes.

Example

```text
users_index

posts_index

hashtags_index
```

---

# Feed Database

Feed

stores

precomputed

feed entries.

```sql
Feed

-------------------------

UserId

PostId

Score

CreatedAt
```

---

# Why Separate Databases?

Suppose

Feed Service

runs

```
500,000 Queries/sec
```

Should

User Service

be affected?

No.

Separate databases.

Independent scaling.

---

# Choosing the Right Database

One of the most common interview questions.

---

## SQL Server / PostgreSQL

Use when

- Transactions
- ACID
- Relationships
- Financial correctness

Example

```
Users

Posts

Comments
```

---

## Redis

Use when

- Cache
- Sessions
- Counters
- Online Users

Example

```
Feed Cache

User Profile Cache

Presence
```

---

## Elasticsearch

Use when

- Full Text Search
- Autocomplete
- Ranking

Example

```
Users

Captions

Hashtags
```

---

## Object Storage

Use when

- Images
- Videos
- Audio

Never

inside SQL.

---

## Kafka

Not a database.

Instead

```
Event Log
```

---

# Index Design

Always ask

> How will this table be queried?

---

## Users

Query

```sql
SELECT *

FROM Users

WHERE UserName='amit'
```

Need

```sql
UNIQUE INDEX(UserName)
```

---

## Posts

Query

```sql
SELECT *

FROM Posts

WHERE UserId=101

ORDER BY CreatedAt DESC
```

Need

Composite Index

```sql
(UserId, CreatedAt DESC)
```

---

## Comments

Query

```sql
SELECT *

FROM Comments

WHERE PostId=500
```

Need

```sql
INDEX(PostId)
```

---

## Feed

Query

```sql
SELECT *

FROM Feed

WHERE UserId=101

ORDER BY Score DESC
```

Need

```sql
(UserId, Score DESC)
```

---

# Normalization

Suppose

```text
User

↓

Posts
```

Don't repeat

username

inside every post.

Store

UserId.

---

# Denormalization

Sometimes

joins become expensive.

Example

Feed.

Instead of

joining

10 tables

Store

```
ProfileImage

UserName

```

inside

Feed Cache.

Trade

storage

for

speed.

---

# Partitioning

Suppose

Messages table

has

```
50 Billion Rows
```

One table

becomes slow.

Partition

by

```
Month

or

ConversationId
```

---

# Sharding

Suppose

Users

grow to

```
2 Billion
```

One database

cannot hold all users.

---

# Example

```text
Shard 1

UserId

1-500 Million

------------------

Shard 2

500M-1B

------------------

Shard 3

1B-1.5B
```

---

# Read Replicas

Architecture

```text
Primary

↓

Writes

---------------

Replica

↓

Reads
```

Feed

mostly reads.

Use replicas.

---

# Caching Strategy

| Data | Cache? |
|---------|--------|
| User Profile | Yes |
| Feed | Yes |
| Search | Yes |
| Messages | Sometimes |
| Payments | Never |

---

# Soft Delete

Never

immediately delete

production data.

Instead

```sql
IsDeleted

DeletedAt
```

Background jobs

remove later.

---

# Audit Columns

Every production table

should usually have

```sql
CreatedAt

CreatedBy

UpdatedAt

UpdatedBy
```

For compliance

and debugging.

---

# Example Query Optimization

Bad

```sql
SELECT *
```

Good

```sql
SELECT

PostId,

Caption,

CreatedAt
```

Only

required columns.

---

# Database Evolution

Every large company

starts like this.

```text
Users

Posts

Comments
```

---

Then

```text
Read Replica

↓

Redis

↓

Partitioning

↓

Sharding

↓

Multi Region

↓

Database Per Service
```

Architecture evolves

with traffic.

---

# Complete Data Architecture

```mermaid
flowchart LR

UserService --> UserDB[(SQL Server)]

PostService --> PostDB[(SQL Server)]

MediaService --> Blob[(Object Storage)]

FeedService --> Redis[(Redis)]

SearchService --> ES[(Elasticsearch)]

MessageService --> MessageDB[(SQL Server)]

NotificationService --> NotificationDB[(SQL Server)]

Analytics --> DataLake[(Data Lake)]

AllServices --> Kafka[(Kafka)]
```

---

# How an Architect Thinks

A Senior Developer asks

> Which table should I create?

An Architect asks

> What business capability am I solving?

A Senior Developer asks

> Which index should I add?

An Architect asks

> Why is this query slow?

A Senior Developer asks

> Which database should I use?

An Architect asks

> What are my consistency, latency, scalability, and availability requirements?

---

# Complete Decision Tree

```text
New Requirement

↓

What is the business capability?

↓

Which service owns it?

↓

What entities exist?

↓

What relationships exist?

↓

SQL or NoSQL?

↓

Expected Queries?

↓

Indexes?

↓

Need Cache?

↓

Need Events?

↓

Need Partitioning?

↓

Need Sharding?

↓

Monitoring?

↓

Production Ready
```

---

# Production Checklist

## Database

- ✅ Primary Keys
- ✅ Foreign Keys (where appropriate within a service)
- ✅ Composite Keys
- ✅ Composite Indexes
- ✅ Unique Constraints
- ✅ Audit Columns
- ✅ Soft Deletes
- ✅ Optimized Queries
- ✅ Read Replicas
- ✅ Backup Strategy
- ✅ Restore Testing

---

## Performance

- ✅ Redis Cache
- ✅ Connection Pooling
- ✅ Cursor Pagination
- ✅ Batch Processing
- ✅ Async Operations
- ✅ Event-Driven Updates

---

## Scalability

- ✅ Horizontal Scaling
- ✅ Partitioning
- ✅ Sharding
- ✅ CDN
- ✅ Kafka
- ✅ Microservices

---

## Reliability

- ✅ Retry
- ✅ Circuit Breaker
- ✅ Dead Letter Queue
- ✅ Health Checks
- ✅ Monitoring
- ✅ Multi-Region Deployment

---

## Security

- ✅ Encryption at Rest
- ✅ Encryption in Transit
- ✅ Least Privilege
- ✅ JWT
- ✅ OAuth
- ✅ Secret Management
- ✅ Audit Logging

---

# Final Architecture

```text
                                Users
                                  │
                                  ▼
                         Global Load Balancer
                                  │
                                  ▼
                            API Gateway
                                  │
    ┌────────────┬─────────────┬─────────────┬─────────────┐
    ▼            ▼             ▼             ▼             ▼
 User Service  Post Service  Feed Service  Search      Messaging
      │             │             │         Service      Service
      ▼             ▼             ▼             ▼            ▼
  User DB       Post DB       Redis Feed   Elasticsearch  Message DB
      │             │             │             │            │
      └─────────────┼─────────────┼─────────────┼────────────┘
                    ▼
                 Kafka/Event Bus
                    │
        ┌───────────┼────────────┬──────────────┐
        ▼           ▼            ▼              ▼
 Notification   Analytics   Recommendation   Media Service
    Service       Service        Service           │
        │                                          ▼
        ▼                                   Object Storage
                                                    │
                                                    ▼
                                                   CDN
```

---

# Key Architectural Lessons

## Lesson 1

**Business drives architecture.**

Don't start with tables.
Start with business capabilities.

---

## Lesson 2

**One microservice should own one business capability.**

Avoid shared ownership.

---

## Lesson 3

**Choose the right storage for the workload.**

- SQL → Transactions and relationships
- Redis → Fast cache
- Elasticsearch → Search
- Object Storage → Large binary files
- Kafka → Event streaming

---

## Lesson 4

**Optimize for your read/write patterns.**

Always ask:

- Is this read-heavy?
- Is this write-heavy?
- Is latency important?
- Can I cache it?

---

## Lesson 5

**Architecture evolves.**

Do not build a billion-user architecture on day one.

Start simple.

Scale only when required.

---

# Architect Interview Questions

## Q1. Why should each microservice own its own database?

**Expected Answer**

To reduce coupling, allow independent deployment, scaling, schema evolution, and maintain clear ownership boundaries.

---

## Q2. Why not store images in SQL Server?

**Expected Answer**

Relational databases are optimized for structured data, not large binary objects. Object storage provides lower cost, higher durability, and better scalability.

---

## Q3. When would you denormalize data?

**Expected Answer**

When read performance is more important than storage efficiency, such as feed generation or cached profile information.

---

## Q4. How do you decide between partitioning and sharding?

**Expected Answer**

Partitioning splits data within a single database instance for manageability and query performance. Sharding distributes data across multiple database instances when one server is no longer sufficient.

---

## Q5. How do you design a database from scratch?

**Expected Answer**

1. Understand business requirements.
2. Identify business capabilities.
3. Define service boundaries.
4. Model entities and relationships.
5. Choose the appropriate storage technology.
6. Design indexes based on query patterns.
7. Add caching where appropriate.
8. Plan for scaling (partitioning/sharding).
9. Design monitoring, backups, and disaster recovery.

---

# Congratulations 🎉

You have completed a full journey from:

```text
Single Server

↓

Database Design

↓

Scaling

↓

Caching

↓

Queues

↓

CDN

↓

Feed Generation

↓

Microservices

↓

AI Recommendation

↓

Production Hardening

↓

Low-Level Design

↓

Complete Database Design
```

This series covers the architectural thinking expected in **Senior Software Engineer**, **Staff Engineer**, **Principal Engineer**, and **Software Architect** interviews.

---

# Where to Go Next (Recommended)

If you want to reach **Staff/Principal Engineer** level, the next systems to design (using the same chapter-by-chapter depth) are:

1. WhatsApp (real-time messaging)
2. Uber (location tracking, matching, pricing)
3. YouTube (video upload and streaming pipeline)
4. Netflix (video delivery, recommendations)
5. Google Drive (distributed file storage and synchronization)
6. Amazon (e-commerce, inventory, checkout)
7. LinkedIn (social graph and recommendations)
8. Zoom / Microsoft Teams (real-time audio/video architecture)
9. Google Maps (geospatial indexing and routing)
10. Stock Trading Platform (low-latency, high-consistency systems)

By the time you deeply understand these systems, you'll have encountered nearly every major distributed systems pattern used in modern large-scale software.