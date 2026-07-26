# Instagram System Design - Chapter 7
# CDN (Content Delivery Network) - Serving Billions of Images Worldwide

> **Learning Goal**
>
> In Chapter 6, we stored images in Object Storage.
>
> Everything works.
>
> But now Instagram becomes a **global application**.
>
> Millions of users from different countries access the same images.
>
> In this chapter, you'll learn:
>
> - Why Object Storage alone is not enough
> - What CDN is
> - How Edge Servers work
> - Cache Hit & Cache Miss
> - Image Delivery Flow
> - Cache Expiration
> - Cache Invalidation
> - Global Routing
> - How Instagram delivers billions of images every day

---

# Recap

Current Architecture

```text
                    Internet

                        │

                        ▼

                Load Balancer

              /      |       \

          App1     App2     App3

              │

     -------------------------

     │         │            │

     ▼         ▼            ▼

  Redis      SQL      Object Storage
```

Images are now stored in

```
Object Storage
```

---

# Business Growth

Instagram now has

| Metric | Value |
|----------|----------|
| Registered Users | 1 Billion |
| Daily Active Users | 500 Million |
| Images Viewed | 20 Billion/day |
| Countries | 190+ |

---

# Question

Suppose

Object Storage

is located in

```
Virginia (USA)
```

User

is in

```
India
```

Every image request

travels

```
India

↓

Internet

↓

USA

↓

Object Storage

↓

USA

↓

India
```

---

# Distance

Approximate

```
13,000 KM
```

Every image.

---

# Imagine Feed

Instagram Feed

contains

```
20 Images
```

Each image

travels

13,000 KM.

Slow.

---

# Another User

Lives in

```
Japan
```

Same image.

Again

Japan

↓

USA

↓

Japan

---

# Same Image

Suppose

Cristiano Ronaldo

uploads

one image.

```
100 Million

People

Open

Same Image
```

Question

Will Object Storage

send

100 Million copies?

Yes.

---

# Problems

Object Storage

now has

```
Huge Network Traffic

Huge Cost

Huge Latency
```

---

# Think Like an Architect

Question

Can we store

popular images

closer

to users?

Yes.

---

# Real World Analogy

Imagine

Netflix.

Movie stored

only

in USA.

Indian users

download

from USA.

Very slow.

Instead

Netflix stores

movies

inside India.

Same concept.

---

# What is CDN?

CDN

means

```
Content Delivery Network
```

It is a network of

```
Edge Servers

distributed

around the world.
```

---

# What is an Edge Server?

Think of

Object Storage

as

Main Warehouse.

Edge Server

is

Local Warehouse.

---

# Example

```text
Main Warehouse

↓

USA

------------------

Local Warehouse

↓

India
```

Indian users

receive

images

from India.

---

# Architecture

```text
              Object Storage

             /      |      \

       India CDN  Europe CDN  Japan CDN
```

---

# User Flow

User

in India

opens Instagram.

Request

↓

Indian CDN

↓

Image Found

↓

Return

Object Storage

never touched.

---

# Complete Architecture

```mermaid
flowchart TD

Client

-->

CDN

CDN

--Cache Hit-->

Client

CDN

--Cache Miss-->

ObjectStorage

ObjectStorage

-->

CDN

CDN

-->

Client
```

---

# Cache Hit

Image

already exists

inside

Indian CDN.

Flow

```text
User

↓

Indian CDN

↓

Image

↓

User
```

Very fast.

---

# Cache Miss

Image

not found.

Flow

```text
User

↓

Indian CDN

↓

Object Storage

↓

Image

↓

CDN Stores Copy

↓

User
```

---

# Timeline

First User

```text
India

↓

CDN

↓

Miss

↓

USA Storage

↓

Image

↓

CDN Saved

↓

User
```

---

Second User

```text
India

↓

CDN

↓

Hit

↓

Image

↓

User
```

USA

never contacted.

---

# Cache Hit Ratio

Suppose

```
1000 Requests
```

Cache

```
950 Hits

50 Misses
```

Formula

```
Cache Hit Ratio

=

950

/

1000

=

95%
```

Excellent.

---

# Why CDN Is Faster?

Without CDN

```text
India

↓

USA

↓

India
```

Latency

```
250 ms
```

---

With CDN

```text
India

↓

Mumbai CDN

↓

India
```

Latency

```
15 ms
```

Huge improvement.

---

# Global CDN

Suppose

Instagram has

```
USA

India

Japan

Germany

Brazil

Australia
```

Each region

has

its own

Edge Servers.

---

# Architecture

```text
                 Object Storage

                       │

      -----------------------------------

      │         │        │         │

   India     Europe    Japan      USA

     CDN       CDN      CDN       CDN
```

---

# How Does User Reach Nearest CDN?

Question

User

is in Pune.

How does request

reach

Mumbai CDN?

DNS.

---

# DNS Flow

```text
instagram.com

↓

DNS

↓

Nearest CDN

↓

Mumbai

↓

Image
```

DNS

returns

nearest

Edge Server.

---

# Example

User

USA

↓

USA CDN

User

India

↓

Mumbai CDN

User

Japan

↓

Tokyo CDN

Each user

gets nearest server.

---

# What Happens After Upload?

Question

User uploads

new image.

Does every CDN

immediately

receive image?

No.

Too expensive.

---

# Lazy Loading

Only

when

someone

requests

the image.

Flow

```text
Upload

↓

Object Storage

↓

First User

↓

CDN

↓

Copy Created
```

Called

```
Lazy Caching
```

---

# Cache Expiration

Suppose

Image

stored

inside CDN.

Will it stay forever?

No.

Example

TTL

```
24 Hours
```

After

24 hours

CDN

removes

unused image.

---

# Cache Invalidation

Suppose

User deletes

photo.

Object Storage

deletes image.

CDN

still has

copy.

Need

Invalidate.

---

# Flow

```text
Delete Photo

↓

Delete Object Storage

↓

Invalidate CDN

↓

Edge Servers Remove Copy
```

---

# What Happens If We Don't Invalidate?

Deleted photo

still appears.

Serious bug.

---

# Popular Images

Suppose

Celebrity posts

new image.

```
100 Million Views
```

Without CDN

```
100 Million

↓

Object Storage
```

Huge cost.

---

With CDN

```
100 Million

↓

Nearby Edge Servers
```

Object Storage

receives

only

initial requests.

---

# Video Delivery

Same concept.

Videos

also

served

through CDN.

Actually

CDN benefits

videos

even more.

---

# Why Application Server Doesn't Serve Images?

Suppose

Application Server

serves

images.

Every image

consumes

```
CPU

Memory

Network
```

Application

becomes slow.

Instead

Application

returns

only

URL.

---

# Current Response

```json
{
    "postId":100,

    "caption":"Beach",

    "imageUrl":"https://cdn.instagram.com/post100.jpg"
}
```

Notice

No image.

Only URL.

---

# Browser Flow

Application returns

URL.

Browser

requests

CDN.

Application

never involved.

---

# Before CDN

```text
Client

↓

Application

↓

Object Storage

↓

Client
```

---

# After CDN

```text
Client

↓

CDN

↓

Image
```

Application

is skipped.

---

# CDN Metrics

Suppose

```
10 Million Requests
```

```
9.8 Million

served

from CDN
```

Object Storage

serves

only

```
200,000
```

requests.

Massive savings.

---

# Current Architecture

```mermaid
flowchart TD

User

-->

DNS

DNS

-->CDN

User

-->LB

LB

-->App

App

-->Redis

App

-->SQL

App

-->Storage

CDN

-->Storage
```

---

# Advantages

✅ Lower Latency

✅ Faster Images

✅ Lower Storage Cost

✅ Lower Network Cost

✅ Lower Application Load

✅ Better User Experience

---

# Problems Still Remaining

Now

Instagram

works well.

But

suppose

user uploads

new post.

Need to

- Notify Followers
- Generate Thumbnail
- Scan Image
- Send Push Notification
- Update Feed
- Count Analytics

Question

Should

user

wait

for

all this?

No.

Need

```
Asynchronous Processing
```

---

# Real World Example

User uploads

photo.

Without Queue

```text
Upload

↓

Thumbnail

↓

Notification

↓

Analytics

↓

ML Scan

↓

Save

↓

Return
```

May take

5-10 seconds.

Bad UX.

---

# Better

```text
Upload

↓

Save

↓

Return Success

↓

Background Processing
```

Fast.

---

# Interview Questions

## Q1. Why isn't Object Storage enough?

**Expected Answer**

Object Storage is centralized. Users around the world would experience high latency and increased bandwidth costs. CDN caches content closer to users.

---

## Q2. What is a CDN Cache Hit?

**Expected Answer**

The requested content already exists on the nearest edge server, so it is returned immediately without contacting the origin storage.

---

## Q3. What is Cache Invalidation?

**Expected Answer**

Removing outdated content from CDN edge servers after the original object changes or is deleted.

---

## Q4. Why are images not returned through the application?

**Expected Answer**

Application servers should focus on business logic. Serving large binary files consumes CPU, memory, and bandwidth. Returning only image URLs allows CDN to serve media efficiently.

---

## Q5. Why does CDN improve scalability?

**Expected Answer**

Millions of users can retrieve the same content from geographically distributed edge servers instead of repeatedly hitting the origin storage.

---

# Final Architecture

```text
                     Internet
                         │
                         ▼
                     DNS Routing
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   India CDN       Europe CDN       USA CDN
        │                │                │
        └────────────────┼────────────────┘
                         │
                  Object Storage
                         ▲
                         │
                  ASP.NET Core APIs
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
           Redis                SQL Server
```

---

# End of Chapter 7

## Current Bottleneck

The media delivery problem is solved.

The next challenge is **background processing**.

Consider a single upload:

```text
Upload Image
      │
      ├── Generate Thumbnail
      ├── Send Notifications
      ├── Update Followers' Feed
      ├── Run AI Moderation
      ├── Extract Metadata
      ├── Record Analytics
      └── Update Search Index
```

If all of this happens synchronously, the user waits several seconds.

**Chapter 8** introduces **Message Queues (Kafka/RabbitMQ), asynchronous processing, worker services, event-driven architecture, retry mechanisms, dead-letter queues, and background jobs**, showing how Instagram handles millions of uploads without slowing down user requests.