# Instagram System Design - Chapter 18
# Messaging (Direct Messages - DM) Low-Level Design (LLD)

> **Learning Goal**
>
> Messaging is one of the hardest topics in System Design interviews.
>
> Companies like Meta, WhatsApp, Microsoft Teams, Slack, Discord, and Telegram
> all solve similar problems.
>
> Unlike Feed Service, where a delay of a few hundred milliseconds is acceptable,
> **messaging is expected to feel real-time**.
>
> Users expect:
>
> - Message delivered instantly
> - Read receipts
> - Typing indicators
> - Online status
> - Media sharing
> - Message ordering
> - Offline synchronization
>
> This chapter explains exactly how a production-grade messaging system works.

---

# Business Requirements

Users should be able to

- Send Messages
- Receive Messages
- Create Group Chats
- Delete Messages
- Edit Messages (optional)
- Send Images
- Send Videos
- Send Voice Messages
- See Online Status
- See Typing Indicator
- Read Receipts
- Delivery Receipts
- Search Messages

---

# Non Functional Requirements

| Requirement | Target |
|-------------|---------|
| Latency | <100 ms |
| Availability | 99.99% |
| Durability | No Message Loss |
| Ordering | Per Conversation |
| Scalability | Millions of Concurrent Connections |

---

# First Question

Should we use HTTP?

Most beginners answer

```
Yes
```

Wrong.

---

# Why HTTP Doesn't Work

HTTP is

```
Request

↓

Response

↓

Connection Closed
```

Example

```text
Rahul sends message

↓

Server stores

↓

Response

↓

Done
```

Now

Amit receives message?

How?

Server cannot push

because connection is closed.

---

# Solution

Keep

connection

alive.

---

# WebSocket

WebSocket is

a persistent

two-way connection.

```text
Client

⇄

Server
```

Server can push

messages

anytime.

---

# HTTP vs WebSocket

| Feature | HTTP | WebSocket |
|----------|------|-----------|
| Connection | Short-lived | Persistent |
| Real-Time | No | Yes |
| Bidirectional | No | Yes |
| Chat | Poor | Excellent |

---

# High-Level Architecture

```text
             Mobile App

                  │

             WebSocket

                  │

          WebSocket Gateway

                  │

            Messaging Service

        ┌─────────┼─────────┐

        ▼         ▼         ▼

     Redis     SQL DB     Kafka
```

---

# Why WebSocket Gateway?

Question

Should

Messaging Service

manage

1 Million

connections?

No.

Separate

connection management

from

business logic.

---

# Architecture

```text
Client

↓

WebSocket Gateway

↓

Messaging Service

↓

Database
```

---

# Responsibilities

## WebSocket Gateway

- Maintain Connections
- Authenticate JWT
- Route Messages
- Heartbeat
- Disconnect Detection

---

## Messaging Service

- Store Messages
- Create Conversations
- Read Receipts
- Delivery Status
- Publish Events

---

# Database Design

---

## Conversations

```sql
Conversations
-----------------------------------

ConversationId

ConversationType

CreatedBy

CreatedAt
```

---

## ConversationParticipants

```sql
ConversationParticipants
-----------------------------------

ConversationId

UserId

JoinedAt

Role
```

---

## Messages

```sql
Messages
-----------------------------------

MessageId

ConversationId

SenderId

MessageType

Content

MediaId

Status

CreatedAt
```

---

## MessageStatus

```sql
MessageStatus
-----------------------------------

MessageId

UserId

DeliveredAt

ReadAt
```

---

# Why Separate MessageStatus?

Imagine

Group Chat

```
100 Members
```

One message

has

100 read statuses.

Cannot

store

inside

Messages table.

---

# Entity Diagram

```mermaid
erDiagram

CONVERSATION ||--o{ PARTICIPANTS : contains

CONVERSATION ||--o{ MESSAGES : has

MESSAGES ||--o{ MESSAGESTATUS : tracks
```

---

# Sending Message Flow

Rahul sends

```
Hello Amit
```

---

## Step 1

Client sends

WebSocket message.

---

## Step 2

Gateway validates JWT.

---

## Step 3

Gateway forwards

to

Messaging Service.

---

## Step 4

Store message

inside SQL.

---

## Step 5

Publish

```
MessageCreated
```

event.

---

## Step 6

Gateway pushes

message

to recipient.

---

# Sequence Diagram

```mermaid
sequenceDiagram

Rahul->>Gateway: Send Message

Gateway->>MessageService: Save

MessageService->>SQL: Insert

SQL-->>MessageService: Success

MessageService->>Kafka: MessageCreated

Gateway->>Amit: Push Message

Amit-->>Gateway: ACK
```

---

# Why Save Before Sending?

Question

Should we

push

first?

No.

Imagine

Server crashes.

Message

lost forever.

Correct flow

```text
Save

↓

Commit

↓

Deliver
```

Database

is source of truth.

---

# Message States

```text
Sending

↓

Sent

↓

Delivered

↓

Read
```

---

# Delivery Receipt

Message

reaches

recipient's device.

Update

```
DeliveredAt
```

---

# Read Receipt

User opens

conversation.

Update

```
ReadAt
```

---

# Example

```text
✓

Sent

✓✓

Delivered

Blue ✓✓

Read
```

---

# Typing Indicator

Should typing

be stored

inside SQL?

No.

Typing

is temporary.

---

Flow

```text
Typing

↓

WebSocket

↓

Recipient
```

No database.

---

# Online Presence

Question

How do we know

who is online?

---

Redis

stores

active connections.

Example

```
online:user:101

=

Connected
```

---

TTL

```
60 Seconds
```

Heartbeat

renews

TTL.

---

# Heartbeat

Every

30 seconds

Client sends

```
PING
```

Server replies

```
PONG
```

If

heartbeat stops

↓

User Offline.

---

# Redis Keys

```
online:101

conversation:500

typing:101
```

---

# Offline User

Suppose

Amit

is offline.

Should message

be lost?

No.

---

Flow

```text
Save SQL

↓

Recipient Offline

↓

No WebSocket

↓

Push Notification

↓

User Opens App

↓

Sync Messages
```

---

# Message Synchronization

Client

asks

```http
GET /messages?after=12345
```

Returns

only

new messages.

---

# Pagination

Never load

entire chat.

Instead

Cursor

pagination.

Example

```
Last Message

↓

Older Messages
```

---

# Message Ordering

Question

Rahul sends

```
1

2

3
```

Should Amit receive

```
2

1

3
```

No.

Need ordering.

---

# Ordering Strategy

Order

per

Conversation.

Use

```
ConversationId

+

CreatedAt

+

SequenceNumber
```

---

# Media Messages

Question

Should image

be inside

Messages table?

No.

Store

```
MediaId
```

Only.

Media Service

owns files.

---

# Group Chat

Flow

```text
Sender

↓

Messaging Service

↓

Kafka

↓

Fan-Out

↓

Every Participant
```

---

# Fan-Out

Example

```
50 Members
```

One message

↓

50 deliveries.

Workers

handle

fan-out.

---

# Retry

Suppose

Gateway

is temporarily unavailable.

Retry

delivery.

---

# Dead Letter Queue

If

delivery

fails repeatedly

↓

Move

to

DLQ.

---

# Duplicate Messages

Suppose

Client retries

same request.

Need

Idempotency.

Use

```
ClientMessageId
```

If already exists

↓

Ignore duplicate.

---

# Large Attachments

Never send

through

WebSocket.

Flow

```text
Upload

↓

Media Service

↓

MediaId

↓

Send Message

↓

MediaId
```

---

# Search Messages

Messages

indexed

inside

Search Service.

Do not search

SQL directly.

---

# Monitoring

Track

```
Active Connections

Messages/sec

Delivery Latency

Read Latency

Dropped Connections

Kafka Lag
```

---

# Logging

Log

```
ConversationId

SenderId

ReceiverId

MessageId

Latency

GatewayId
```

Never log

private message content

in production logs.

---

# Scaling WebSocket

Question

One Gateway

supports

100,000 connections.

Need

```
5 Million Connections
```

---

Solution

```text
Gateway1

Gateway2

Gateway3

Gateway4
```

Load Balancer

distributes

connections.

---

# Sticky Sessions?

Question

Should

same user

always connect

to same gateway?

Usually

Yes.

Makes

connection management

simpler.

---

# WebSocket Gateway Architecture

```mermaid
flowchart TD

Client

-->

LoadBalancer

LoadBalancer

-->Gateway1

LoadBalancer

-->Gateway2

Gateway1

-->Redis

Gateway2

-->Redis

Gateway1

-->MessagingService

Gateway2

-->MessagingService
```

---

# C# Interfaces

## Messaging Service

```csharp
public interface IMessageService
{
    Task<MessageDto> SendMessageAsync(SendMessageRequest request);

    Task MarkAsReadAsync(Guid messageId);

    Task<IEnumerable<MessageDto>> GetMessagesAsync(
        Guid conversationId,
        string? cursor);
}
```

---

## WebSocket Hub

```csharp
public interface IWebSocketGateway
{
    Task SendToUserAsync(
        Guid userId,
        MessageDto message);

    Task BroadcastAsync(
        Guid conversationId,
        MessageDto message);
}
```

---

# Common Mistakes

## ❌ Using HTTP Polling

```text
Every Second

↓

GET /messages
```

Huge waste.

---

## ❌ Storing Online Status in SQL

Presence changes

every few seconds.

Use Redis.

---

## ❌ Deliver Before Saving

Crash

↓

Message Lost.

Always

Save First.

---

## ❌ Sending Images Through WebSocket

Very inefficient.

Use

Media Service.

---

## ❌ No Idempotency

Client retries

↓

Duplicate Messages.

---

# Interview Questions

## Q1. Why use WebSockets instead of HTTP?

**Expected Answer**

WebSockets maintain a persistent bidirectional connection, enabling the server to push messages instantly without repeated client polling.

---

## Q2. Why save the message before delivering it?

**Expected Answer**

The database becomes the source of truth. If the server crashes after saving but before delivery, the message can still be delivered later.

---

## Q3. Why store presence in Redis instead of SQL?

**Expected Answer**

Presence changes frequently and is temporary. Redis provides low latency, TTL support, and avoids unnecessary database writes.

---

## Q4. Why separate WebSocket Gateway from Messaging Service?

**Expected Answer**

The gateway manages millions of persistent connections, while the Messaging Service focuses on business logic. This separation allows each to scale independently.

---

## Q5. How do you guarantee message ordering?

**Expected Answer**

Maintain ordering per conversation using timestamps or sequence numbers, and process messages sequentially within a conversation.

---

## Q6. What happens if the recipient is offline?

**Expected Answer**

The message is stored, a push notification may be sent, and the recipient synchronizes unread messages when reconnecting.

---

# Final Messaging Architecture

```text
                     Mobile App
                          │
                    WebSocket
                          │
                   Global Load Balancer
                          │
                WebSocket Gateway Cluster
                          │
        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼
   Redis Presence   Messaging Service     Kafka
        │                 │                  │
        ▼                 ▼                  ▼
 Presence Cache     Messages Database   Notification
                          │
                          ▼
                    Media Service
```

---

# End of Chapter 18

The Messaging Service is now fully designed.

## Chapter 19 Preview - Recommendation & Ranking System (Instagram AI)

This chapter moves beyond traditional system design into **large-scale recommendation systems** used by Meta.

We'll cover:

- Recommendation Engine architecture
- Candidate Generation
- Feature Store
- Ranking Pipeline
- Machine Learning models
- User embeddings
- Post embeddings
- Feature engineering
- Online vs Offline inference
- Real-time feature computation
- Redis Feature Cache
- A/B testing
- Exploration vs Exploitation
- Freshness scoring
- Complete AI-powered feed ranking pipeline

> **Note:** This chapter transitions from classical distributed systems into modern ML-powered system design, which is increasingly common in Staff/Principal Engineer interviews.