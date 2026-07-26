# Instagram System Design - Chapter 1
# Building Instagram from Scratch (Single Server Architecture)

> **Learning Goal**
>
> In this chapter, we will build Instagram exactly like a startup would.
>
> We have:
>
> - One Developer
> - One Server
> - One Database
> - Few Users
>
> No Redis.
>
> No Kafka.
>
> No CDN.
>
> No Kubernetes.
>
> No Microservices.
>
> We will first understand **why** we don't need them.

---

# Real Story

Imagine you and your friend want to create Instagram.

You expect

```
100 Users
```

Do you need

- Kubernetes ❌
- Kafka ❌
- Redis ❌
- RabbitMQ ❌
- Sharding ❌
- 20 Microservices ❌

Absolutely not.

A single server can easily handle hundreds or even thousands of users.

This is exactly how almost every successful startup begins.

---

# Why Start Small?

Many developers over-engineer.

They build

```
API Gateway

↓

Authentication Service

↓

User Service

↓

Post Service

↓

Notification Service

↓

Media Service

↓

Kafka

↓

Redis

↓

Elastic Search

↓

Kubernetes
```

for

```
50 Users
```

This is a disaster.

A senior engineer asks

> **"What is the simplest architecture that solves today's problem?"**

---

# Our Goal

Let's build an MVP (Minimum Viable Product).

Features:

- Register
- Login
- Upload Image
- Like Post
- Comment
- Follow User
- View Feed

Nothing more.

---

# Step 1 - Understand the Business

Never write code first.

Understand the business.

Ask

What are the main nouns?

Instagram has

```
User

Post

Comment

Like

Follow
```

Every noun usually becomes a table.

---

# Step 2 - Functional Requirements

Users should be able to

- Register
- Login
- Upload image
- Edit profile
- Delete post
- Follow users
- Unfollow users
- Like posts
- Comment
- View profile
- View feed

---

# Step 3 - Non Functional Requirements

Since this is Version 1

Our requirements are modest.

| Requirement | Target |
|------------|---------|
| Users | 1000 |
| Availability | 99% |
| Response Time | <500ms |
| Scalability | Vertical |
| Durability | High |
| Security | Basic |

---

# Step 4 - Capacity Planning

Assume

```
Registered Users

1000
```

Daily Active

```
20%

↓

200 Users
```

Each user

Creates

```
5 Posts/day
```

Total

```
200

×

5

=

1000 Posts/day
```

Likes

```
20 Likes/day

×

200

=

4000 Likes/day
```

Comments

```
5 Comments/day

×

200

=

1000 Comments/day
```

Total

Very small.

One SQL Server is enough.

---

# Step 5 - High Level Architecture

```text
                User

                  │

             Internet

                  │

          ----------------

          | Single Server |

          ----------------

            │         │

            │         │

      ASP.NET API   SQL Server

            │

      Image Folder
```

Everything lives

inside one machine.

---

# Mermaid

```mermaid
flowchart TD

A[Mobile App]

-->

B[ASP.NET Core]

-->

C[SQL Server]

B

-->

D[Local Image Folder]
```

---

# Why Store Images Locally?

Question

Why not Azure Blob?

Because

We only have

```
1000 Users
```

Storage

Maybe

```
5 GB
```

No need.

Store images

```
wwwroot/uploads
```

Simple.

---

# Step 6 - Database Design

Tables

```
User

Post

Comment

Like

Follow
```

---

# User Table

Purpose

Stores user profile.

```sql
User
-----------------------

UserId

Username

Email

PasswordHash

DisplayName

Bio

ProfilePicture

CreatedDate
```

---

## Why PasswordHash?

Never

```
Password
```

Always

```
Hash
```

Security.

---

Indexes

```
PK(UserId)

UNIQUE Username

UNIQUE Email
```

---

# Post Table

Purpose

Stores uploaded posts.

```sql
Post
--------------------

PostId

UserId

ImagePath

Caption

CreatedDate
```

Relationship

```
One User

↓

Many Posts
```

---

# Why ImagePath?

Don't store image.

Store

```
uploads/img1.jpg
```

Image

Lives

On Disk.

---

# Like Table

Purpose

Stores likes.

```sql
Like
--------------------

LikeId

PostId

UserId

CreatedDate
```

Relationship

```
User

↓

Likes

↓

Post
```

---

Question

Can user like same post twice?

No.

Need

```
Unique

(UserId,PostId)
```

---

# Comment Table

```sql
Comment

-------------------

CommentId

PostId

UserId

Comment

CreatedDate
```

---

Relationship

```
One Post

↓

Many Comments
```

---

# Follow Table

Most important.

```sql
Follow

---------------------

FollowerId

FollowingId

CreatedDate
```

Meaning

```
Amit

↓

Follows

↓

Rahul
```

---

Relationship

```
Many Users

↓

Many Users
```

Need

Bridge Table.

---

# Database Diagram

```mermaid
erDiagram

USER ||--o{ POST : creates

USER ||--o{ COMMENT : writes

USER ||--o{ LIKE : likes

POST ||--o{ COMMENT : has

POST ||--o{ LIKE : has

USER ||--o{ FOLLOW : follower

USER ||--o{ FOLLOW : following
```

---

# Step 7 - Folder Structure

```
Instagram

|

|--Controllers

|

|--Services

|

|--Repositories

|

|--Models

|

|--DbContext

|

|--wwwroot

      |

      |--uploads
```

Simple.

Clean.

---

# Step 8 - Request Flow

User uploads image.

```
Mobile App

↓

POST /posts

↓

Controller

↓

Service

↓

Repository

↓

SQL

↓

Save Image

↓

Return Success
```

---

# Sequence Diagram

```mermaid
sequenceDiagram

User->>API: Upload Image

API->>Disk: Save Image

Disk-->>API: Path

API->>Database: Insert Post

Database-->>API: Success

API-->>User: 201 Created
```

---

# Step 9 - Feed

Simplest feed.

```sql
SELECT *

FROM Post

ORDER BY CreatedDate DESC
```

No personalization.

No ranking.

Just latest posts.

---

# Step 10 - Authentication

Simple JWT.

```
Register

↓

Login

↓

Generate JWT

↓

Client stores JWT

↓

Every Request

Authorization Header
```

No Refresh Token yet.

---

# Step 11 - Image Upload

Image

↓

API

↓

Validate

↓

Save

```
wwwroot/uploads
```

↓

Save Path

↓

Database

---

Example

```
uploads/

12345.jpg
```

Database stores

```
uploads/12345.jpg
```

---

# Step 12 - APIs

### User

```
POST /register

POST /login

GET /users/{id}
```

---

### Post

```
POST /posts

GET /posts

DELETE /posts/{id}
```

---

### Follow

```
POST /follow

DELETE /follow
```

---

### Like

```
POST /posts/{id}/like

DELETE /posts/{id}/like
```

---

### Comment

```
POST /posts/{id}/comment

GET /posts/{id}/comments
```

---

# Step 13 - What Happens Internally?

Upload

```
User

↓

HTTP Request

↓

ASP.NET

↓

Controller

↓

Service

↓

Repository

↓

SQL

↓

Return
```

---

# Step 14 - Can One Server Handle It?

Let's estimate.

Users

```
1000
```

Concurrent

```
50
```

Each Request

```
100 ms
```

Modern

8-Core Server

Can easily handle this.

No Load Balancer needed.

---

# Step 15 - Why We DON'T Need Redis

Database

```
1000 Users
```

SQL responds

within milliseconds.

Cache

adds complexity.

Not needed.

---

# Step 16 - Why We DON'T Need Kafka

Upload

↓

Save

↓

Done

No asynchronous work.

---

# Step 17 - Why We DON'T Need CDN

Images

```
5 GB
```

Stored locally.

Users

Near server.

Fast enough.

---

# Step 18 - Why We DON'T Need Microservices

One Team

```
2 Developers
```

One Project

One Deployment

Monolith is simpler.

---

# Advantages

- Easy to develop
- Easy to debug
- Single deployment
- Low cost
- Fast development
- Minimal infrastructure

---

# Limitations

As users grow:

- CPU usage increases
- Memory usage increases
- Disk fills up
- SQL becomes slower
- Image uploads consume storage
- Entire application has one point of failure

These limitations will drive the design of **Chapter 2**.

---

# Production Considerations

Even in a simple architecture:

- Store passwords using BCrypt or Argon2.
- Validate uploaded file types and sizes.
- Use HTTPS.
- Add database indexes.
- Implement structured logging.
- Handle exceptions globally.
- Use configuration files for connection strings.
- Keep uploaded files outside the source code folder if possible.

---

# What Will Break First?

As the application grows to around **50,000–100,000 users**, you'll likely see:

1. Database CPU increasing.
2. Image storage consuming disk space.
3. Server memory pressure.
4. Slower response times.
5. Single server becoming a single point of failure.

At this point, simply buying a bigger server (vertical scaling) is no longer enough.

---

# Summary

Current Architecture:

```text
                 Mobile App
                      │
                      ▼
            ┌─────────────────┐
            │ ASP.NET Core App│
            │                 │
            │ Controllers     │
            │ Services        │
            │ Repositories    │
            └────────┬────────┘
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
   SQL Server             Local Images
```

Everything runs on one machine.

This architecture is **simple, cheap, easy to build, and perfect for an MVP**.

---

# Key Learning

A senior architect does **not** start with distributed systems.

The thought process is:

```text
Can one server solve today's problem?

        │
        ▼

YES

        │
        ▼

Build the simplest possible solution.

        │
        ▼

Measure.

        │
        ▼

Scale only when a real bottleneck appears.
```

---

# Chapter 2 Preview

In the next chapter, we will assume Instagram grows to **100,000+ users**.

The first bottleneck appears.

We'll answer:

- Why the single server starts failing.
- Why we separate the database.
- Vertical vs horizontal scaling.
- Introducing a dedicated database server.
- New architecture diagrams.
- New request flow.
- Database connection management.
- Cost vs performance trade-offs.
- How senior engineers decide it's time to split the application and database.