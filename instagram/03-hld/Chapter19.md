# Instagram System Design - Chapter 19
# Recommendation & Ranking System (AI/ML Powered Feed)

> **Learning Goal**
>
> This is the chapter that separates a **Senior Engineer** from a **Staff/Principal Engineer**.
>
> Up until now, we have been building systems that:
>
> - Store data
> - Retrieve data
> - Scale data
>
> Now we answer the most important business question:
>
> **Which post should be shown first?**
>
> This chapter explains the complete recommendation pipeline used by modern social media companies like:
>
> - Meta (Instagram/Facebook)
> - TikTok
> - YouTube
> - LinkedIn
> - X (Twitter)
>
> This is not just System Design.
>
> This is **AI System Design**.

---

# First Principle

Many beginners think Instagram Feed works like this

```text
Latest Posts

↓

Show User
```

Wrong.

Instagram almost never shows posts purely by time.

Instead it asks

> **What is the probability that THIS user will engage with THIS post?**

Notice

Not

```
Latest Post
```

Instead

```
Most Valuable Post
```

---

# Business Goal

Instagram wants users to

- Stay Longer
- Watch More Reels
- Like More Posts
- Share More Content
- Comment More
- Return Tomorrow

Everything in Feed Ranking is designed around these goals.

---

# Example

Suppose your friends upload

| Friend | Upload Time |
|----------|-------------|
| Rahul | 1 Minute Ago |
| Amit | 10 Minutes Ago |
| Neha | 2 Hours Ago |

Should Rahul always appear first?

No.

Suppose

You always interact with Amit.

Then Instagram may show Amit first.

---

# Question

How does Instagram decide?

Answer

It calculates

```
Score(Post, User)
```

for every candidate.

Highest score wins.

---

# Recommendation Pipeline

Large companies never directly rank

```
500 Million Posts
```

That would take hours.

Instead

they build

a pipeline.

---

# Pipeline

```text
Billions of Posts

↓

Candidate Generation

↓

5000 Posts

↓

Filtering

↓

1500 Posts

↓

Feature Engineering

↓

Ranking Model

↓

100 Posts

↓

Business Rules

↓

Ads

↓

Final Feed (20 Posts)
```

---

# Why Multiple Stages?

Question

Why not score

every post?

Suppose

```
2 Billion Posts
```

ML Model

takes

```
10 ms
```

per prediction.

Total

```
20 Billion ms

≈ 231 Days
```

Impossible.

Need filtering.

---

# Stage 1 - Candidate Generation

This is

the fastest stage.

Goal

Find

possible

interesting posts.

---

# Candidate Sources

Candidates come from

```
People You Follow

Friends of Friends

Trending

Recommended

Recently Viewed

Saved Posts

Similar Interests

Nearby Users
```

---

# Example

```text
Following

↓

500 Posts

----------------

Trending

↓

200 Posts

----------------

Recommendations

↓

800 Posts
```

Merge

↓

1500 Posts

---

# Stage 2 - Filtering

Remove

- Deleted Posts
- Blocked Users
- Reported Content
- Private Posts
- Already Viewed
- NSFW Content

---

Example

```
1500

↓

1000
```

Posts remain.

---

# Stage 3 - Feature Engineering

Now

for every

```
User

+

Post
```

calculate features.

---

# What is a Feature?

A Feature

is simply

one measurable property.

Example

```
Likes

Comments

Distance

Watch Time
```

---

# Example Features

## User Features

```text
User Age

Country

Language

Interest

Online Time

Average Session

Device
```

---

## Post Features

```text
Likes

Comments

Shares

Views

Upload Time

Creator Popularity

Media Type
```

---

## Relationship Features

```text
Do They Follow Each Other?

Chat Frequency

Profile Visits

Likes Given

Comments Given

Story Views
```

---

## Context Features

```text
Time Of Day

Network Speed

Battery

Location

Weekend

Weekday
```

---

# Feature Example

Suppose

User

```
Rahul
```

Post

```
Beach Vacation
```

Features

| Feature | Value |
|----------|---------|
| User Likes Travel | Yes |
| Likes Count | 15,000 |
| Creator Followed | Yes |
| Upload Age | 20 Minutes |
| Same City | Yes |

These become

ML input.

---

# Feature Store

Question

Where are

all these features stored?

Inside

```
Feature Store
```

---

# Why Feature Store?

Without it

Every request

would calculate

features again.

Very expensive.

---

# Architecture

```text
Feature Store

↓

User Features

↓

Post Features

↓

Relationship Features
```

---

# Online vs Offline Features

Important Interview Topic.

---

## Offline Features

Calculated

every few hours.

Example

```
Average Likes

Top Categories

Follower Count

Interest Embeddings
```

---

## Online Features

Calculated

during request.

Example

```
Current Time

Online Status

Current Device

Latest Like
```

---

# Architecture

```text
Offline Pipeline

↓

Feature Store

-----------------

Online Request

↓

Redis Feature Cache

↓

Ranking Model
```

---

# Redis Feature Cache

Frequently used features

stored

inside Redis.

Example

```
feature:user:101

↓

Interest

Travel

Food

Sports
```

Latency

```
1 ms
```

---

# Stage 4 - Ranking Model

Now

ML predicts

```
Probability

User Likes Post
```

Example

```
0.91
```

Another post

```
0.72
```

Higher wins.

---

# ML Model Input

```text
User Features

+

Post Features

+

Relationship

+

Context
```

↓

ML Model

↓

Score

---

# Example

| Post | Score |
|------|---------|
| Beach | 0.96 |
| Coffee | 0.82 |
| Football | 0.41 |

Sorted

Highest First.

---

# Stage 5 - Business Rules

ML

is not

final.

Business Rules

modify results.

---

Example

Don't show

```
10 Posts

from

same creator.
```

Diversify.

---

Other Rules

- Fresh Content
- Sponsored Ads
- Family Friendly
- Regional Regulations
- Blocked Topics

---

# Ad Insertion

Business

needs revenue.

Suppose

Feed

has

20 Posts.

Insert

Ad

after

every

5 Posts.

---

Example

```text
Post

Post

Post

Post

Post

Advertisement

Post

Post
```

---

# Freshness

Question

Old post

has

very high score.

Should it stay forever?

No.

Decay score.

---

Example

```
Final Score

=

ML Score

×

Freshness
```

---

# Freshness Example

| Upload Time | Freshness Multiplier |
|--------------|---------------------|
| 5 Minutes | 1.0 |
| 2 Hours | 0.9 |
| 1 Day | 0.6 |
| 1 Week | 0.1 |

---

# Diversity

Imagine

Feed

looks like

```
Dog

Dog

Dog

Dog

Dog
```

Bad.

Need

different categories.

---

Example

```
Travel

Food

Sports

Friends

Technology
```

Better UX.

---

# Exploration vs Exploitation

Very famous interview topic.

---

## Exploitation

Show

what user

already likes.

---

Example

User likes

```
Travel
```

Show

Travel.

---

## Exploration

Introduce

new topics.

Example

```
Photography

Nature

Camping
```

User may discover

new interests.

---

# AI Balance

```text
80%

Known Interests

----------------

20%

New Content
```

---

# Real-Time Signals

Suppose

Post suddenly

gets

```
500,000 Likes

in

10 Minutes
```

Trending.

Need

real-time update.

---

Flow

```text
Like Event

↓

Kafka

↓

Analytics

↓

Feature Store

↓

Ranking Changes
```

---

# Recommendation Architecture

```mermaid
flowchart TD

User

-->

FeedRequest

FeedRequest

-->CandidateGeneration

CandidateGeneration

-->Filtering

Filtering

-->FeatureStore

FeatureStore

-->RankingModel

RankingModel

-->BusinessRules

BusinessRules

-->Feed
```

---

# Candidate Generation Sources

```text
Follow Service

↓

Trending Service

↓

Recommendation Service

↓

Advertisement Service

↓

Recent Activity
```

Merged.

---

# A/B Testing

Question

How do we know

new model

is better?

---

Split users.

Group A

Old Model.

Group B

New Model.

Compare

```
CTR

Watch Time

Likes

Comments
```

Winner

becomes production.

---

# Offline Training

Model

doesn't learn

inside Feed Service.

Separate pipeline.

---

Flow

```text
Billions of Events

↓

Data Lake

↓

Training Pipeline

↓

New Model

↓

Model Registry

↓

Production
```

---

# Online Inference

Feed Request

↓

Load Features

↓

Predict Score

↓

Return Feed

Must complete

within

```
50 ms
```

---

# Model Versioning

Example

```
FeedModel_v1

FeedModel_v2

FeedModel_v3
```

Easy rollback.

---

# Monitoring

Track

```
CTR

Average Watch Time

Likes/User

Comments/User

Feed Latency

Prediction Latency

Model Accuracy
```

---

# Logging

Log

```
Model Version

Prediction Score

Latency

Feature Count

RequestId
```

Never log

private user information

or sensitive ML features.

---

# Common Mistakes

## ❌ Ranking Every Post

Impossible

at billion scale.

---

## ❌ Only Time-Based Feed

Poor engagement.

---

## ❌ No Diversity

Feed

becomes repetitive.

---

## ❌ Ignoring Freshness

Old viral posts

dominate forever.

---

## ❌ Training Inside Request

Training

must happen offline.

Inference

happens online.

---

# C# Service Interfaces

## Recommendation Service

```csharp
public interface IRecommendationService
{
    Task<IReadOnlyList<PostCandidate>> GenerateCandidatesAsync(Guid userId);

    Task<IReadOnlyList<PostDto>> RankAsync(
        Guid userId,
        IReadOnlyList<PostCandidate> candidates);
}
```

---

## Feature Store Client

```csharp
public interface IFeatureStoreClient
{
    Task<UserFeatures> GetUserFeaturesAsync(Guid userId);

    Task<PostFeatures> GetPostFeaturesAsync(Guid postId);
}
```

---

# Complete AI Feed Flow

```mermaid
sequenceDiagram

User->>FeedService: Open Feed

FeedService->>RecommendationService: Generate Candidates

RecommendationService->>FollowService: Get Following

RecommendationService->>TrendingService: Get Trending

RecommendationService->>FeatureStore: Load Features

FeatureStore-->>RecommendationService: Features

RecommendationService->>MLModel: Predict Scores

MLModel-->>RecommendationService: Ranked Posts

RecommendationService->>BusinessRules: Apply Rules

BusinessRules-->>FeedService: Final Feed

FeedService-->>User: 20 Ranked Posts
```

---

# Interview Questions

## Q1. Why not rank all posts?

**Expected Answer**

The number of posts is too large. Candidate generation narrows the search space before expensive ML ranking.

---

## Q2. What is Candidate Generation?

**Expected Answer**

A fast retrieval stage that collects a manageable set of potentially relevant posts from multiple sources before ranking.

---

## Q3. What is a Feature Store?

**Expected Answer**

A centralized system that stores reusable ML features for both training and online inference, ensuring consistency and low latency.

---

## Q4. What is the difference between Offline Training and Online Inference?

| Offline Training | Online Inference |
|------------------|------------------|
| Learns model parameters | Uses trained model |
| Hours | Milliseconds |
| Large datasets | Single request |
| Batch processing | Real-time |

---

## Q5. Why do we need Business Rules after ML Ranking?

**Expected Answer**

Business rules enforce constraints such as diversity, ad placement, freshness, legal requirements, and content safety that pure ML scores may not satisfy.

---

## Q6. What is Exploration vs Exploitation?

**Expected Answer**

Exploitation recommends content the user is already likely to enjoy, while exploration introduces new content to discover emerging interests and avoid recommendation stagnation.

---

# Final Recommendation Architecture

```text
                         Feed Request
                              │
                              ▼
                    Recommendation Service
                              │
      ┌───────────────┬───────────────┬────────────────┐
      ▼               ▼               ▼
Candidate Gen    Feature Store    Trending Service
      │               │               │
      └───────────────┼───────────────┘
                      ▼
               ML Ranking Model
                      │
                      ▼
               Business Rules
                      │
                      ▼
               Final Ranked Feed
```

---

# End of Chapter 19

At this point, we have designed almost every major Instagram subsystem:

- ✅ User Service
- ✅ Feed Service
- ✅ Media Service
- ✅ Notification Service
- ✅ Search Service
- ✅ Messaging Service
- ✅ Recommendation Engine

## Chapter 20 Preview - Complete Database Design

The next chapter is where we'll design **every database from scratch**, including:

- Why each table exists
- Primary Keys
- Foreign Keys
- Composite Keys
- Unique Constraints
- Indexes
- Partitioning Strategy
- Sharding Strategy
- Read/Write Patterns
- Normalization vs Denormalization
- Why Instagram stores some data in SQL, some in Redis, some in Elasticsearch, and some in Object Storage

This chapter ties together everything we've built into a complete data architecture.