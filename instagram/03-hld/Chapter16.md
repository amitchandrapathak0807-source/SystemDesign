# Instagram System Design - Chapter 16
# Notification Service Low-Level Design (LLD)

> **Learning Goal**
>
> Notifications seem simple.
>
> "Someone liked your photo."
>
> "Amit started following you."
>
> "Rahul commented on your post."
>
> But at Instagram scale, notifications are one of the most challenging systems.
>
> Imagine:
>
> - 2+ Billion Users
> - 500 Million Daily Active Users
> - Tens of Billions of notifications every day
>
> This chapter explains how to design a production-grade Notification Service.

---

# Why Do We Need a Separate Notification Service?

Many beginners do this:

```text
User Likes Post

↓

Like Service

↓

Send Push Notification
```

Seems fine.

But imagine

```
1 Million Likes

↓

1 Million Push Notifications
```

Now

Like Service

becomes slow.

Its primary job is

```
Recording Likes

NOT

Sending Notifications.
```

---

# Senior Engineer Thinking

Separate responsibilities.

```text
Like Service

↓

Records Like

↓

Publishes Event

↓

Notification Service

↓

Sends Notification
```

Loose coupling.

---

# Responsibilities

Notification Service owns

- Push Notifications
- In-App Notifications
- Email Notifications
- SMS Notifications (optional)
- Notification Preferences
- Device Tokens
- Retry
- Delivery Tracking

---

# It Does NOT Own

❌ Likes

❌ Comments

❌ Follow

❌ Posts

❌ Users

---

# Business Events

Notification Service listens to

```
UserFollowed

PostLiked

PostCommented

StoryMentioned

PostTagged

MessageReceived

LiveStarted

ReelShared
```

Notice

Everything is

an Event.

---

# High-Level Architecture

```text
                    Kafka

                      │

                      ▼

             Notification Service

         ┌──────────┼────────────┐

         ▼          ▼            ▼

   Push Worker  Email Worker  SMS Worker

         │          │            │

         ▼          ▼            ▼

     FCM/APNs    SMTP/SES    SMS Provider
```

---

# Why Multiple Workers?

Question

Why not

one worker?

Suppose

Email Provider

is slow.

Should

Push Notifications

also become slow?

No.

Separate workers.

---

# Notification Types

## Push Notification

Appears on phone.

Example

```
Rahul liked your post.
```

---

## In-App Notification

Inside Instagram.

Example

```
❤️ John liked your photo.
```

---

## Email Notification

Example

```
Your account password was changed.
```

---

# Which Events Need Push?

| Event | Push? |
|---------|--------|
| Like | Yes |
| Comment | Yes |
| Follow | Yes |
| Login | Email |
| Password Reset | Email |
| Message | Push |
| Story Mention | Push |

---

# Database Design

## Notifications Table

```sql
Notifications
-------------------------------------

NotificationId

UserId

ActorId

Type

ReferenceId

Message

Status

CreatedAt

DeliveredAt

ReadAt
```

---

# Why ActorId?

Example

```
Rahul

liked

Amit's Post
```

Actor

=

Rahul

Recipient

=

Amit

---

# ReferenceId

Reference

to

```
Post

Comment

Story

Message
```

---

# Status

Possible values

```
Pending

Sent

Delivered

Read

Failed
```

---

# DeviceToken Table

```sql
DeviceTokens
-------------------------------------

TokenId

UserId

Platform

DeviceToken

IsActive

UpdatedAt
```

---

# Why DeviceToken?

Push providers

need

device tokens.

Android

↓

Firebase (FCM)

iPhone

↓

Apple Push Notification Service (APNs)

---

# NotificationPreference Table

```sql
NotificationPreferences
-------------------------------------

UserId

LikeNotification

CommentNotification

FollowNotification

MarketingNotification

EmailNotification

PushNotification
```

---

# Why Preferences?

Suppose

User disables

```
Like Notifications
```

Don't send them.

---

# Database Diagram

```mermaid
erDiagram

USERS ||--o{ NOTIFICATIONS : receives

USERS ||--o{ DEVICETOKENS : owns

USERS ||--|| NOTIFICATIONPREFERENCES : has
```

---

# Notification Flow

Suppose

Rahul likes Amit's photo.

---

# Step 1

Like Service

records

Like.

---

# Step 2

Like Service publishes

```json
{
   "event":"PostLiked",

   "actorId":"Rahul",

   "recipientId":"Amit",

   "postId":"P100"
}
```

---

# Step 3

Notification Service

consumes event.

---

# Step 4

Check

Notification Preferences.

---

# Step 5

Create Notification.

---

# Step 6

Find Device Token.

---

# Step 7

Send Push.

---

# Sequence Diagram

```mermaid
sequenceDiagram

Rahul->>LikeService: Like Post

LikeService->>Kafka: PostLiked

Kafka->>NotificationService: Event

NotificationService->>SQL: Save Notification

NotificationService->>DeviceDB:Get Device Token

NotificationService->>FCM:Send Push

FCM-->>NotificationService:Delivered

NotificationService->>SQL:Update Status
```

---

# Why Save Before Sending?

Question

Why not

Send Push

first?

Suppose

Push succeeds

Database fails.

Notification

is lost.

Instead

```text
Save

↓

Send

↓

Update Status
```

Much safer.

---

# Push Providers

Android

```
Firebase Cloud Messaging (FCM)
```

---

Apple

```
Apple Push Notification Service (APNs)
```

---

# Example Payload

```json
{
  "title":"Instagram",

  "body":"Rahul liked your photo.",

  "data":{
      "postId":"100"
  }
}
```

---

# User Clicks Notification

Notification

contains

deep link.

Example

```text
instagram://post/100
```

App opens

specific post.

---

# Notification Read Flow

User opens app.

Notification

marked

```
Read
```

Update

```sql
ReadAt
```

timestamp.

---

# Retry Logic

Suppose

FCM

is unavailable.

Don't fail immediately.

Retry.

---

# Retry Policy

```text
Attempt 1

↓

1 Minute

↓

Attempt 2

↓

5 Minutes

↓

Attempt 3

↓

15 Minutes
```

---

# Dead Letter Queue

Suppose

All retries fail.

Move

notification

to

```
Notification-DLQ
```

Operations team

investigates later.

---

# Batch Processing

Question

Celebrity posts

new photo.

Followers

```
20 Million
```

Should

Notification Service

send

20 Million

requests

immediately?

No.

---

# Batch

Instead

```text
20 Million

↓

20,000 Batches

↓

1000 Notifications

per Batch
```

Workers

process

batches.

---

# Why Batch?

Advantages

- Better Throughput
- Lower Memory
- Easier Retry
- Lower Provider Limits

---

# Notification Queue

```text
Kafka

↓

Notification Queue

↓

Push Workers
```

Workers

consume

continuously.

---

# Worker Scaling

Queue Length

```
100 Messages
```

↓

2 Workers.

---

Queue Length

```
5 Million Messages
```

↓

200 Workers.

Auto Scaling.

---

# Duplicate Notifications

Question

Worker crashes

after sending

notification

but before

ACK.

Queue

redelivers.

Need

Idempotency.

---

# Solution

NotificationId

must be unique.

Worker checks

```
Already Sent?

Yes

↓

Ignore
```

---

# Notification Aggregation

Question

Suppose

100 users

like

your post.

Should

phone receive

100 notifications?

No.

Aggregate.

---

# Instead

```
Rahul

liked your photo

↓

John

liked your photo

↓

Sara

liked your photo
```

Becomes

```
Rahul and 99 others

liked your photo.
```

Much better UX.

---

# Notification Priority

Not all notifications

are equal.

| Priority | Example |
|----------|----------|
| High | Security Alert |
| Medium | New Message |
| Low | Like |
| Lowest | Marketing |

Workers

process

High Priority

first.

---

# Real-Time Notifications

Question

User

is currently

using Instagram.

Need Push?

No.

Use

WebSocket.

---

# Architecture

```text
Notification

↓

Notification Service

↓

WebSocket Gateway

↓

Connected User
```

If

User Offline

↓

Push Notification.

---

# Monitoring

Track

```
Notifications Sent/sec

Delivery Rate

Failure Rate

Retry Count

Queue Length

Push Latency

Read Rate
```

---

# Logging

Log

```
NotificationId

Recipient

Type

Delivery Time

Provider

Status
```

Never log

device tokens

or

personal content.

---

# Security

Validate

- Device Ownership
- Token Expiry
- User Preferences
- Authentication

---

# C# Interfaces

## Notification Service

```csharp
public interface INotificationService
{
    Task CreateNotificationAsync(NotificationEvent notification);

    Task MarkAsReadAsync(Guid notificationId);

    Task SendPushAsync(Guid notificationId);
}
```

---

## Push Provider

```csharp
public interface IPushProvider
{
    Task SendAsync(
        string deviceToken,
        PushMessage message);
}
```

---

# End-to-End Flow

```mermaid
sequenceDiagram

LikeService->>Kafka: PostLiked

Kafka->>NotificationService: Consume Event

NotificationService->>SQL: Save Notification

NotificationService->>SQL: Get Preferences

NotificationService->>SQL: Get Device Token

NotificationService->>Push Queue: Enqueue

Push Worker->>FCM: Send Push

FCM-->>Push Worker: Success

Push Worker->>SQL: Update Status
```

---

# Common Mistakes

## ❌ Sending Notifications Synchronously

```text
Like

↓

Send Push

↓

Return
```

Slow.

---

## ❌ Ignoring User Preferences

User disabled

notifications.

Still receives them.

Bad UX.

---

## ❌ No Retry

Temporary provider outage

causes

permanent message loss.

---

## ❌ No Aggregation

100 likes

↓

100 notifications.

Poor experience.

---

# Interview Questions

## Q1. Why use a separate Notification Service?

**Expected Answer**

Notifications are asynchronous and high-volume. Separating them prevents business operations such as likes and comments from being delayed by external notification providers.

---

## Q2. Why save the notification before sending it?

**Expected Answer**

The database becomes the source of truth. Delivery status can be tracked, retried, audited, and recovered if external providers fail.

---

## Q3. Why batch notifications?

**Expected Answer**

Batching improves throughput, reduces provider overhead, and enables efficient retries while handling millions of recipients.

---

## Q4. What is notification aggregation?

**Expected Answer**

Combining multiple similar events into one user-friendly notification, such as "Rahul and 99 others liked your photo."

---

## Q5. How do you avoid duplicate notifications?

**Expected Answer**

Use idempotent processing with unique notification IDs and update delivery status only once.

---

## Q6. When do you use Push vs WebSocket?

**Expected Answer**

Use WebSockets for users currently connected to the application and Push Notifications for offline users.

---

# Final Notification Architecture

```text
                    Kafka
                      │
                      ▼
             Notification Service
                      │
      ┌───────────────┼────────────────┐
      ▼               ▼                ▼
Notification DB   Push Queue     WebSocket Gateway
      │               │                │
      ▼               ▼                ▼
 Device Tokens    Push Workers     Online Users
                      │
          ┌───────────┴────────────┐
          ▼                        ▼
      Firebase (FCM)          Apple APNs
```

---

# End of Chapter 16

The Notification Service is now fully designed.

## Chapter 17 Preview - Search Service LLD

In the next chapter, we'll design one of the fastest and most complex services in Instagram:

- Why SQL is not enough for search
- Elasticsearch architecture
- Full-text search
- Inverted Index
- Hashtag search
- Username search
- Caption search
- Autocomplete
- Ranking
- Search indexing pipeline
- Event-driven indexing
- Sharding
- Replication
- Query optimization
- Production search architecture
- End-to-end search request flow