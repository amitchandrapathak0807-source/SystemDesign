# Instagram System Design - Chapter 17
# Search Service Low-Level Design (LLD)

> **Learning Goal**
>
> Search is one of the most misunderstood topics in System Design interviews.
>
> Many engineers immediately think:
>
> ```sql
> SELECT * FROM Users
> WHERE UserName LIKE '%amit%'
> ```
>
> This works for **100 users**.
>
> It completely fails for **2 billion users**.
>
> In this chapter, you'll learn:
>
> - Why SQL is not enough
> - Why Elasticsearch exists
> - How Search works internally
> - Inverted Index
> - Search Pipeline
> - Search Ranking
> - Autocomplete
> - Hashtag Search
> - Event-Driven Indexing
> - Sharding
> - Replication
> - Complete Search Architecture

---

# First Principle

Before designing anything, ask

> **What are users searching for?**

Instagram users search for

- Users
- Hashtags
- Locations
- Posts
- Reels
- Audio
- Topics

Notice

These are different entities.

---

# Functional Requirements

Search should support

- Search Users
- Search Posts
- Search Captions
- Search Hashtags
- Autocomplete
- Trending Search
- Fuzzy Search
- Typo Correction

---

# Non Functional Requirements

| Requirement | Target |
|-------------|---------|
| Response Time | <50 ms |
| Availability | 99.99% |
| Throughput | Millions QPS |
| Scalability | Horizontal |
| Read Heavy | Extremely High |

---

# Naive Solution

Suppose

Users table

```sql
Users

--------------

UserId

UserName

DisplayName
```

Query

```sql
SELECT *

FROM Users

WHERE UserName LIKE '%amit%'
```

---

# Why This Fails

Imagine

```
2 Billion Users
```

SQL

must scan

millions of rows.

---

# Problem 1

Leading wildcard

```sql
LIKE '%amit%'
```

Cannot efficiently use

normal B-Tree indexes.

---

# Problem 2

Need

```
Typing

↓

a

↓

am

↓

ami

↓

amit
```

Each keystroke

runs a query.

Huge load.

---

# Problem 3

Typos

User types

```
intsagram
```

Should still find

```
instagram
```

SQL

cannot do this efficiently.

---

# Senior Engineer Thinking

Question

Should SQL

be responsible

for searching?

No.

SQL is optimized for

```
Transactions

Relationships

Consistency
```

Search engines are optimized for

```
Text Search

Ranking

Scoring

Autocomplete
```

---

# Solution

Introduce

```
Search Service
```

---

# High-Level Architecture

```text
                Mobile App

                     │

                     ▼

               API Gateway

                     │

                     ▼

              Search Service

              ┌──────────────┐

              ▼

        Elasticsearch
```

---

# Why Elasticsearch?

Elasticsearch is built on

```
Apache Lucene
```

It is optimized for

- Full-text Search
- Ranking
- Fuzzy Matching
- Tokenization
- Distributed Search

---

# Real World Analogy

Imagine

SQL Database

is like

a library.

To find

one sentence

you read

many books.

---

Elasticsearch

already has

an index

telling you

exactly

where every word exists.

Much faster.

---

# Internal Working

Suppose

Caption

```
I love Goa beaches
```

Elasticsearch

does NOT

store

as one sentence.

---

Instead

it creates

tokens.

```
I

Love

Goa

Beaches
```

Each word

becomes searchable.

---

# Inverted Index

This is the heart

of every search engine.

---

Traditional Storage

```text
Document1

↓

Words
```

---

Inverted Index

```text
Word

↓

Documents
```

---

Example

Posts

```
Post1

"I love Goa"

-------------------

Post2

"Goa beaches"

-------------------

Post3

"Visit Goa"
```

---

Inverted Index

| Word | Documents |
|------|------------|
| Goa | P1,P2,P3 |
| Love | P1 |
| Beaches | P2 |
| Visit | P3 |

Now

Searching

```
Goa
```

takes milliseconds.

---

# Database Design

Search Service

does NOT

own business data.

It owns

```
Indexes
```

---

Example Index

```
users_index

posts_index

hashtags_index

locations_index
```

---

# User Document

```json
{
  "userId":"101",

  "username":"amit",

  "displayName":"Amit Pathak",

  "followers":250000,

  "verified":true
}
```

---

# Post Document

```json
{
  "postId":"500",

  "caption":"Vacation in Goa",

  "hashtags":["goa","travel"],

  "location":"Goa"
}
```

---

# Why Duplicate Data?

Question

Data already exists

in SQL.

Why duplicate?

Because

SQL

is source of truth.

Elasticsearch

is optimized

for searching.

This duplication

is intentional.

---

# How Does Index Stay Updated?

Question

User changes

username.

SQL updates.

How does

Elasticsearch know?

---

# Event Driven Indexing

User Service

publishes

```
UserUpdated
```

event.

---

Flow

```text
User Service

↓

Kafka

↓

Search Service

↓

Update Elasticsearch
```

No direct API calls.

---

# Architecture

```mermaid
flowchart TD

UserService

-->Kafka

PostService

-->Kafka

Kafka

-->SearchWorker

SearchWorker

-->Elasticsearch
```

---

# Search Request Flow

User types

```
amit
```

---

Step 1

Mobile

calls

```http
GET /search?q=amit
```

---

Step 2

Gateway

routes

to

Search Service.

---

Step 3

Search Service

queries

Elasticsearch.

---

Step 4

Results returned.

Latency

```
20 ms
```

---

# Autocomplete

Suppose

User types

```
cr
```

Suggestions

```
Cristiano

Crypto

Cricket

Creator
```

Need

Prefix Search.

---

# Why SQL Struggles

Typing

```
c

cr

cri

cris

crist
```

Thousands

of queries.

Elasticsearch

is optimized

for this.

---

# Fuzzy Search

User types

```
instgram
```

System returns

```
instagram
```

Uses

Edit Distance.

---

# Example

```
Amit

↓

Amit

↓

Aimt

↓

Amit
```

Still matches.

---

# Search Ranking

Suppose

Two users.

```
amit

Followers

500

-----------------

amit

Followers

5 Million
```

Which appears first?

Usually

5 Million followers.

---

# Ranking Formula

Example

```
Score

=

Exact Match

+

Followers

+

Verified

+

Recent Activity
```

Highest score

appears first.

---

# Hashtag Search

Example

```
#travel
```

Search Index

contains

```
travel

↓

Post1

Post2

Post3
```

Very fast.

---

# Trending Search

Analytics Service

publishes

popular searches.

Search Service

updates

Trending Index.

---

# Search Cache

Popular searches

cached

inside Redis.

Example

```
search:cristiano
```

TTL

```
5 Minutes
```

---

# Sharding

Question

Suppose

Index grows

to

```
10 TB
```

One server

cannot hold it.

---

Solution

Split

index.

```text
Shard1

Shard2

Shard3

Shard4
```

Each server

stores

part.

---

# Search Flow

```text
Search

↓

Shard1

↓

Shard2

↓

Shard3

↓

Merge Results
```

---

# Replication

Question

Shard

fails.

Need

copy.

---

Example

```
Primary

↓

Replica
```

Reads

can use

Replica.

---

# Elasticsearch Cluster

```mermaid
flowchart TD

Client

-->

Coordinator

Coordinator

-->Shard1

Coordinator

-->Shard2

Coordinator

-->Shard3

Shard1-->Replica1

Shard2-->Replica2

Shard3-->Replica3
```

---

# Why Coordinator Node?

Client

doesn't know

where data lives.

Coordinator

routes

query

to correct shards.

---

# Search API

## Search Users

```http
GET /search/users?q=amit
```

---

## Search Posts

```http
GET /search/posts?q=travel
```

---

## Search Hashtags

```http
GET /search/hashtags?q=goa
```

---

# Event Consumers

Search Service listens to

```
UserCreated

UserUpdated

PostCreated

PostUpdated

PostDeleted

HashtagCreated
```

Every event

updates

search index.

---

# Delete Flow

User deletes post.

---

Flow

```text
Post Service

↓

Kafka

↓

Search Worker

↓

Delete Index
```

Search results

updated.

---

# C# Interfaces

```csharp
public interface ISearchService
{
    Task<SearchResponse> SearchUsersAsync(string query);

    Task<SearchResponse> SearchPostsAsync(string query);

    Task IndexPostAsync(PostIndexedEvent message);
}
```

---

# Monitoring

Track

```
Search Latency

Index Size

Indexing Rate

Search QPS

Shard Health

Replica Lag
```

---

# Logging

Log

```
Query

Response Time

Result Count

Shard Used

RequestId
```

---

# Common Mistakes

## ❌ Searching SQL Directly

```sql
LIKE '%abc%'
```

Not scalable.

---

## ❌ No Index Updates

SQL updated.

Search index stale.

Users

cannot find

new content.

---

## ❌ One Huge Index

Everything

inside

one index.

Very difficult

to scale.

---

## ❌ No Replicas

Single server fails.

Search

unavailable.

---

# Interview Questions

## Q1. Why use Elasticsearch instead of SQL?

**Expected Answer**

Elasticsearch is optimized for full-text search, relevance scoring, fuzzy matching, autocomplete, and distributed querying, whereas SQL databases are optimized for transactional workloads.

---

## Q2. What is an Inverted Index?

**Expected Answer**

Instead of storing documents with their words, it stores each word with the list of documents containing that word, enabling extremely fast searches.

---

## Q3. Why duplicate data from SQL into Elasticsearch?

**Expected Answer**

SQL remains the source of truth. Elasticsearch maintains a searchable projection optimized for read performance.

---

## Q4. How is the Search Index updated?

**Expected Answer**

Services publish events such as `PostCreated` or `UserUpdated` to Kafka. Search workers consume these events and update Elasticsearch asynchronously.

---

## Q5. Why shard Elasticsearch?

**Expected Answer**

Sharding distributes large indexes across multiple nodes, enabling horizontal scaling and parallel query execution.

---

## Q6. Why have replicas?

**Expected Answer**

Replicas improve availability and allow search queries to continue even if a primary shard becomes unavailable.

---

# Final Search Architecture

```text
                     Mobile App
                          │
                          ▼
                    API Gateway
                          │
                          ▼
                   Search Service
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
        Redis      Elasticsearch     Kafka Worker
                          │               ▲
          ┌───────────────┼───────────────┘
          ▼               ▼
     User Index      Post Index
          │               │
          └───────────────┼─────────────────────┐
                          ▲                     ▲
                          │                     │
                  User Service          Post Service
```

---

# End of Chapter 17

The Search Service is now completely designed.

## Chapter 18 Preview - Messaging (DM) Service LLD

The next chapter covers one of the most challenging real-time systems in Instagram:

- One-to-One Chat
- Group Chat
- WebSockets
- Long Polling vs WebSockets
- Online Presence
- Read Receipts
- Delivered Receipts
- Typing Indicators
- Message Ordering
- Message IDs
- Media Messages
- Offline Delivery
- Push Notifications
- Chat Database Design
- Fan-Out Strategy
- End-to-End Encryption Concepts
- Scaling millions of concurrent WebSocket connections
- Complete real-time messaging architecture