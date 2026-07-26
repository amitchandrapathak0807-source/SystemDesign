# Instagram System Design - Chapter 9
# Feed Generation - The Heart of Instagram

> **Learning Goal**
>
> This is one of the most frequently asked System Design interview topics.
>
> Companies like:
>
> - Meta
> - Google
> - Amazon
> - Uber
> - Microsoft
> - Netflix
>
> expect you to understand **Feed Generation** deeply.
>
> In this chapter, you'll learn:
>
> - Why feed generation is difficult
> - Fan-Out on Write
> - Fan-Out on Read
> - Hybrid Feed Model
> - Celebrity Problem
> - Feed Cache
> - Timeline Service
> - Ranking Service
> - How Instagram actually solves the problem

---

# Recap

Current Architecture

```text
                    Internet

                         │

                         ▼

                 Load Balancer

                         │

                 Application APIs

                         │

        ---------------------------------

        │         │          │

        ▼         ▼          ▼

     Redis      SQL      Object Storage

                         │

                         ▼

                   Message Queue

                         │

                  Background Workers
```

Everything scales well.

But now comes the hardest problem.

---

# The Problem

Imagine

You open Instagram.

You expect

```text
Home Feed
```

Question

Where does that feed come from?

---

# Example

You follow

```text
Amit

Rahul

Neha

John

Sara
```

Each person uploads posts.

Your feed should contain

```text
Amit's Post

Rahul's Post

Neha's Post

John's Post
```

Simple?

Not really.

---

# Small Example

Suppose

```
User A

has

5 Followers
```

Uploads

```
Vacation.jpg
```

Instagram needs

those

5 followers

to see it.

Easy.

---

# Large Example

Now

Cristiano Ronaldo

uploads

one photo.

Followers

```
650 Million
```

Question

Should Instagram

immediately update

650 Million feeds?

---

# Two Possible Solutions

Option 1

Update everyone's feed

when a post is uploaded.

Called

```
Fan-Out on Write
```

---

Option 2

Generate feed

when user opens Instagram.

Called

```
Fan-Out on Read
```

---

# Let's Study Both

---

# Option 1 - Fan-Out on Write

Meaning

As soon as

a user uploads

a post,

Instagram pushes

that post

into

every follower's feed.

---

# Example

```
Amit

↓

Uploads Photo
```

Followers

```
Rahul

Neha

John
```

Immediately

Instagram updates

```
Rahul Feed

Neha Feed

John Feed
```

---

# Visual Flow

```text
Upload

↓

Save Post

↓

Find Followers

↓

Insert Post

↓

Rahul Feed

↓

Neha Feed

↓

John Feed
```

---

# Feed Table

Instead of generating

feed

every time,

Instagram stores

pre-built feed.

Example

```text
Feed

--------------------

UserId

PostId

CreatedTime
```

---

Example

| UserId | PostId |
|---------|---------|
| Rahul | 100 |
| Rahul | 101 |
| Rahul | 105 |
| Neha | 100 |
| John | 100 |

---

# When Rahul Opens Instagram

Query

```sql
SELECT *

FROM Feed

WHERE UserId = Rahul

ORDER BY CreatedTime DESC
```

Done.

Very fast.

---

# Advantages

Feed

already exists.

Opening Instagram

is instant.

---

# Disadvantages

Suppose

Celebrity uploads.

Followers

```
500 Million
```

Instagram must

insert

```
500 Million Rows
```

Immediately.

Impossible.

---

# Calculation

One insert

```
1 millisecond
```

Followers

```
500 Million
```

Total

```
500 Million milliseconds

≈ 5.8 Days
```

Clearly impossible.

---

# Problem

Huge write amplification.

One upload

creates

millions of writes.

---

# Option 2 - Fan-Out on Read

Don't create feed

during upload.

Instead

Generate

when user opens Instagram.

---

# Flow

User opens app.

↓

Find everyone

user follows.

↓

Fetch posts.

↓

Merge.

↓

Sort.

↓

Return.

---

# Example

Rahul follows

```
Amit

Neha

John
```

SQL

```sql
SELECT *

FROM Post

WHERE UserId IN

(Amit,Neha,John)

ORDER BY CreatedDate DESC
```

---

# Advantages

Upload

very fast.

No millions

of inserts.

---

# Disadvantages

Opening Feed

becomes slow.

Imagine

following

```
10,000 Users
```

Need

```
10,000

Lookups

Sorting

Ranking

Filtering
```

Every refresh.

Very expensive.

---

# Comparison

| Feature | Fan-Out on Write | Fan-Out on Read |
|----------|------------------|-----------------|
| Upload Speed | Slow | Fast |
| Feed Loading | Fast | Slow |
| Database Writes | Huge | Small |
| Database Reads | Small | Huge |
| Celebrity Support | Poor | Excellent |

---

# Which One Is Better?

Neither.

Each solves

one problem

and creates another.

---

# Senior Engineer Thinking

Question

Do all users

have

500 Million followers?

No.

---

# User Categories

Two types

```
Normal User

Celebrity
```

---

# Example

Normal User

```
300 Followers
```

Celebrity

```
500 Million Followers
```

Different scale.

Need

different strategy.

---

# Hybrid Feed

Instagram uses

Hybrid Model.

---

# Rule

Normal User

↓

Fan-Out on Write

Celebrity

↓

Fan-Out on Read

---

# Example

Amit

```
300 Followers
```

Uploads.

Instagram

pushes

to all

300 feeds.

Easy.

---

Cristiano Ronaldo

Uploads.

Instagram

does NOT

push

to

650 Million users.

Instead

When user

opens feed

Instagram fetches

latest celebrity posts.

---

# Architecture

```text
                 New Post

                    │

          --------------------

          │                  │

Normal User          Celebrity

          │                  │

Fan-Out Write      Fan-Out Read
```

---

# Feed Service

Now

Instagram creates

new service.

```
Feed Service
```

Its only job

is

generating feeds.

---

# Architecture

```mermaid
flowchart TD

User

-->

FeedService

FeedService

-->Redis

FeedService

-->SQL

FeedService

-->RankingService
```

---

# Feed Cache

Question

Should

Feed Service

build feed

every request?

No.

Store feed

inside Redis.

---

# Redis Key

```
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

# Feed Request

Flow

```text
User

↓

Redis

↓

Hit

↓

Return Feed
```

No SQL.

---

# Cache Miss

Flow

```text
User

↓

Redis

↓

Miss

↓

Feed Service

↓

SQL

↓

Ranking

↓

Redis

↓

Return
```

---

# Ranking

Question

Should

latest post

always appear first?

No.

Instagram

doesn't show

pure chronological feed.

---

# Ranking Service

Ranking

considers

- Likes
- Comments
- Shares
- Watch Time
- Relationship
- User Interest
- AI Prediction

---

# Example

Suppose

Two posts.

Post A

```
Uploaded

5 Hours Ago

1000 Likes
```

Post B

```
Uploaded

1 Minute Ago

0 Likes
```

Should newest

always win?

No.

Ranking decides.

---

# Ranking Formula (Simplified)

```text
Feed Score

=

Recency

+

Likes

+

Comments

+

Relationship

+

Interest Score
```

Highest score

appears first.

---

# Feed Pipeline

```text
Open Instagram

↓

Feed Cache

↓

Miss?

↓

Generate Feed

↓

Ranking

↓

Redis

↓

Return
```

---

# Feed Generation

Step 1

Find

Following List.

---

Step 2

Fetch

Recent Posts.

---

Step 3

Merge

Posts.

---

Step 4

Rank

Posts.

---

Step 5

Cache

Feed.

---

Step 6

Return.

---

# Feed Cache TTL

Suppose

Feed cached

for

```
2 Minutes
```

Next request

↓

Redis.

Very fast.

---

# Background Updates

Suppose

Friend uploads.

Need

Update Feed Cache.

Worker

updates

cache

asynchronously.

---

# Why Feed Cache?

Suppose

User opens

Instagram

```
100 Times/day
```

Without cache

Feed generated

100 times.

With cache

Generated

once.

Huge savings.

---

# Complete Feed Architecture

```mermaid
flowchart TD

Client

-->

FeedAPI

FeedAPI

-->Redis

Redis

--Hit-->

Client

Redis

--Miss-->

FeedService

FeedService

-->FollowService

FeedService

-->PostService

FeedService

-->RankingService

RankingService

-->Redis

Redis

-->Client
```

---

# Feed Table (Optional)

Some systems

store

precomputed feeds.

Example

```text
UserFeed

-------------------

UserId

PostId

Score
```

Useful

for

Fan-Out on Write.

---

# Why Not Store Entire Feed Forever?

Suppose

```
500 Million Users

×

1000 Feed Items
```

Storage becomes enormous.

Need

TTL

and

regeneration.

---

# Real Instagram

Instagram

does NOT

use

only one strategy.

It combines

- Redis
- Feed Cache
- Background Workers
- Ranking
- Fan-Out Write
- Fan-Out Read
- Machine Learning

---

# Current Architecture

```text
                    Internet

                        │

                        ▼

                 Load Balancer

                        │

                   Feed API

                        │

          -----------------------------

          │             │

          ▼             ▼

      Feed Cache    Feed Service

                         │

          ----------------------------------

          │          │          │

          ▼          ▼          ▼

      Follow     Posts     Ranking Engine

                         │

                         ▼

                     SQL + Redis
```

---

# Advantages

✅ Fast Feed Loading

✅ Handles Celebrities

✅ Low Database Load

✅ Personalized Feed

✅ AI-Based Ranking

---

# Remaining Problem

Everything works.

But now imagine

```
Instagram

USA

Europe

India

Australia
```

Users

must connect

to

same region.

Latency

becomes high.

Need

```
Multi-Region Deployment
```

---

# Interview Questions

## Q1. What is Fan-Out on Write?

**Expected Answer**

When a user uploads a post, it is immediately pushed into each follower's feed. Reads become fast, but writes become expensive.

---

## Q2. What is Fan-Out on Read?

**Expected Answer**

The feed is generated when the user opens the application by fetching posts from followed users. Uploads are fast, but feed generation is expensive.

---

## Q3. Why is a Hybrid Feed Model used?

**Expected Answer**

Normal users have relatively few followers, making Fan-Out on Write efficient. Celebrities have millions of followers, so Fan-Out on Read avoids massive write amplification.

---

## Q4. Why cache the feed?

**Expected Answer**

Users frequently refresh their feed. Caching avoids rebuilding the same feed repeatedly, reducing database load and improving response time.

---

## Q5. Why have a separate Ranking Service?

**Expected Answer**

Ranking evolves independently using business rules and machine learning. Separating it allows independent deployment and experimentation without changing feed retrieval logic.

---

# Final Architecture

```text
                  Internet
                      │
                      ▼
              Global Load Balancer
                      │
                      ▼
                 Feed API Service
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
     Feed Cache (Redis)      Feed Service
                                      │
                  ┌───────────────────┼────────────────────┐
                  ▼                   ▼                    ▼
           Follow Service       Post Service      Ranking Service
                  │                   │                    │
                  └───────────────────┴────────────────────┘
                                      │
                             SQL + Redis + Queue
```

---

# End of Chapter 9

## Current Bottleneck

At this stage, Instagram supports:

- Multiple application servers ✅
- Read replicas ✅
- Redis cache ✅
- Object storage ✅
- CDN ✅
- Background workers ✅
- Hybrid feed generation ✅

But everything is still assumed to be running in **one geographic region**.

What happens if:

- The US data center goes down?
- A user in India must connect to Virginia?
- European traffic overwhelms the US region?
- An entire region becomes unavailable?

These questions lead to the next major architectural evolution.

# Chapter 10 Preview - Global Multi-Region Architecture

In the next chapter, we'll design Instagram as a **globally distributed system**, covering:

- Multi-region deployment
- Active-Active vs Active-Passive architecture
- Global Load Balancers
- GeoDNS and traffic routing
- Database replication across regions
- Disaster Recovery (DR)
- RPO & RTO
- CAP Theorem in real systems
- Event replication
- Cross-region consistency
- How Meta keeps Instagram available even when an entire region fails