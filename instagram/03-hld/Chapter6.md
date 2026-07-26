# Instagram System Design - Chapter 6
# Object Storage (S3 / Azure Blob Storage) & Media Service

> **Learning Goal**
>
> In Chapter 5, we solved the database bottleneck using Redis.
>
> But another major production problem appears.
>
> **Images are still stored on the Application Server.**
>
> This chapter explains:
>
> - Why storing images on application servers is a bad idea
> - What Object Storage is
> - Why Instagram stores only image metadata in SQL
> - Image upload flow
> - Direct Upload (Pre-Signed URL)
> - Thumbnail generation
> - Preparing for CDN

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

      ----------------------

      │                    │

      ▼                    ▼

   Redis              SQL Server
```

Images are still stored inside

```text
App1

wwwroot/uploads
```

---

# Business Growth

Instagram now has

| Metric | Value |
|---------|---------|
| Registered Users | 200 Million |
| Photos Uploaded/Day | 150 Million |
| Average Photo Size | 5 MB |

---

# Storage Calculation

Daily Upload

```
150 Million

×

5 MB

=

750 Million MB
```

Convert

```
750,000,000 MB

=

750,000 GB

=

750 TB/day
```

One server cannot store this.

---

# Problem 1 - Local Storage

Current

```text
App1

↓

uploads/

photo1.jpg
```

Works.

---

Now

Three Application Servers.

```text
             Load Balancer

           /      |       \

        App1    App2     App3
```

User uploads

```
photo.jpg
```

Load Balancer chooses

```
App1
```

Image stored

inside

```
App1
```

---

# Next Request

User opens

same image.

Load Balancer now sends request

to

```
App3
```

Question

Does App3 have

```
photo.jpg
```

No.

Image broken.

---

# Visual Problem

```text
Upload

↓

App1

↓

Image Saved

-------------------

Next Request

↓

App2

↓

Image Missing
```

---

# Can We Copy Images?

Suppose

Every upload

is copied

to

```
App1

App2

App3
```

Three copies.

Waste of

- Disk
- Network
- Time

As servers increase,

problem becomes worse.

---

# Senior Engineer Thinking

Ask

> **What is the real responsibility of an Application Server?**

Application Server should

- Validate request
- Authenticate user
- Execute business logic
- Return response

It should **not** become a file server.

---

# Solution

Separate Media Storage.

---

# New Architecture

```text
                  Internet

                      │

                      ▼

              Load Balancer

            /      |       \

        App1      App2      App3

             │

      -------------------------

      │          │           │

      ▼          ▼           ▼

   Redis      SQL Server   Object Storage
```

---

# What is Object Storage?

Examples

- Amazon S3
- Azure Blob Storage
- Google Cloud Storage

Think of it as

```
Unlimited Hard Drive

accessible over HTTP.
```

---

# Real World Analogy

Imagine

Your office.

Documents

stored

inside

every employee's laptop.

Bad.

Instead

Everyone stores

documents

inside

Google Drive.

Now

everyone

can access

same file.

Object Storage

works

exactly like

Google Drive.

---

# What Does SQL Store?

Question

Should SQL store image?

No.

SQL stores

only metadata.

---

# Database

```text
Post

---------------------

PostId

UserId

Caption

ImageUrl

CreatedDate
```

ImageUrl

Example

```text
https://storage.instagram.com/post/abc123.jpg
```

Notice

Only URL.

Not image.

---

# Where is Image?

Inside

Object Storage.

```text
Object Storage

↓

abc123.jpg
```

---

# Upload Flow (Current)

Old

```text
Client

↓

Application

↓

Disk

↓

SQL
```

---

# New Upload Flow

```text
Client

↓

Application

↓

Object Storage

↓

URL

↓

SQL
```

---

# Detailed Flow

Step 1

User selects image.

```
Vacation.jpg
```

---

Step 2

Client uploads

to

Application.

---

Step 3

Application validates

- Image Type
- Size
- Virus Scan (optional)

---

Step 4

Application uploads

image

to

Object Storage.

---

Step 5

Storage returns

URL.

Example

```text
https://blob.instagram.com/images/abc123.jpg
```

---

Step 6

Application stores

URL

inside SQL.

---

Step 7

Success.

---

# Sequence Diagram

```mermaid
sequenceDiagram

User->>App: Upload Image

App->>Object Storage: Upload File

Object Storage-->>App: Image URL

App->>SQL: Save Post Metadata

SQL-->>App: Success

App-->>User: Post Created
```

---

# Reading Image

Question

How does image load?

---

User opens Feed.

Application returns

```json
{
 "caption":"Beach",

 "imageUrl":"https://blob.instagram.com/abc123.jpg"
}
```

Application

does NOT send image.

Only URL.

---

Client

loads image

directly.

```text
Mobile App

↓

Object Storage

↓

Image
```

Application

is skipped.

Huge improvement.

---

# Why?

Suppose

Image

```
10 MB
```

Without Object Storage

```text
Image

↓

Application

↓

Client
```

Application handles

10 MB

every request.

---

With Object Storage

```text
Image

↓

Storage

↓

Client
```

Application

never touches image.

Lower CPU.

Lower bandwidth.

---

# Important Observation

Application Server

only handles

JSON.

Storage

handles

Binary Files.

Responsibilities separated.

---

# Pre-Signed URL (Production)

Question

Should Client upload

through

Application?

For small systems

Yes.

For Instagram

No.

---

# Better Architecture

Step 1

Client asks

```
Give me upload permission.
```

---

Step 2

Application creates

Pre-Signed URL.

Example

```text
https://blob...

?token=xyz
```

---

Step 3

Client uploads

directly

to

Object Storage.

Application

never receives

image.

---

# Flow

```text
Client

↓

App

↓

Generate Upload URL

↓

Client

↓

Object Storage

↓

Upload Image

↓

App

↓

Save Metadata
```

---

# Why?

Suppose

10 Million Users

upload

10 MB each.

Without Pre-Signed URLs

Application

must process

100 TB+

traffic.

Very expensive.

With direct upload

Application handles

only

small JSON requests.

---

# Thumbnail Problem

Suppose

Original image

```
6000 x 4000
```

Showing this

inside Feed

is wasteful.

Need

Thumbnail.

---

# Thumbnail Generation

Store

```
Original

↓

Thumbnail

↓

Small Preview
```

Example

```text
beach.jpg

↓

beach_200.jpg

↓

beach_50.jpg
```

---

# Storage Structure

```text
images/

abc123.jpg

images/

abc123_small.jpg

images/

abc123_medium.jpg
```

---

# SQL Table

```text
Post

---------------------

PostId

OriginalImageUrl

ThumbnailUrl

MediumUrl

Caption
```

---

# Why Multiple Sizes?

Feed

needs

small image.

Profile

needs

medium image.

Open Post

needs

original.

Avoids

downloading

huge files.

---

# Object Storage Features

- High Availability
- Automatic Replication
- Unlimited Storage
- Versioning
- Lifecycle Policies
- Backup
- Security

---

# Security

Images

should not always

be public.

Options

- Private Bucket
- Signed URLs
- Time-limited Access

---

# Lifecycle

Old Images

can move

to

cheap storage.

Example

```text
Photo

↓

1 Year

↓

Archive Storage
```

Reduces cost.

---

# Current Architecture

```mermaid
flowchart TD

Client

-->

LB

LB

-->App1

LB

-->App2

LB

-->App3

App1-->Redis

App1-->SQL

App1-->Storage

App2-->Storage

App3-->Storage
```

---

# Advantages

✅ Unlimited Storage

✅ Shared by all App Servers

✅ Easy Backup

✅ High Durability

✅ Lower Application CPU

✅ Lower Application Bandwidth

---

# Problems Still Remaining

Question

Millions of users

download

same image.

Example

Celebrity

posts

one photo.

```
100 Million

Downloads
```

Every request

goes

to

Object Storage.

Storage becomes

expensive.

Network cost

increases.

Need

something closer

to users.

---

# Real World

Instagram

doesn't serve

images

directly

from Object Storage.

It places

```
CDN

(Content Delivery Network)
```

in front.

---

# Interview Questions

## Q1. Why shouldn't images be stored on application servers?

**Expected Answer**

Application servers should remain stateless and focus on business logic. Local file storage causes synchronization issues, scaling problems, and wasted storage across multiple servers.

---

## Q2. Why store only the image URL in SQL?

**Expected Answer**

Relational databases are optimized for structured data, not large binary files. Storing only metadata keeps queries fast and database size manageable.

---

## Q3. Why use Pre-Signed URLs?

**Expected Answer**

They allow clients to upload directly to object storage, significantly reducing application server CPU, memory, and network usage.

---

## Q4. Why generate thumbnails?

**Expected Answer**

Different screens require different image sizes. Loading the original image for every feed request wastes bandwidth and slows down the application.

---

# Final Architecture

```text
                      Internet

                          │

                          ▼

                  Load Balancer

                /      |       \

            App1     App2     App3

                │

     --------------------------------

     │             │               │

     ▼             ▼               ▼

  Redis       SQL Server     Object Storage

                                  ▲

                                  │

                           Images Stored Here
```

---

# End of Chapter 6

## Current Bottleneck

Now the application is healthy.

Database is healthy.

Storage is healthy.

But users around the world are downloading the **same images** from the central storage.

```text
India

↓

USA Storage

↓

Europe

↓

Australia

↓

Japan
```

Every request travels long distances, increasing latency and bandwidth costs.

**Chapter 7** introduces the **Content Delivery Network (CDN)** and explains:

- Why CDN is needed
- Edge Servers
- Cache Hit / Cache Miss
- Global image delivery
- Cache invalidation
- Geographic routing
- How Instagram serves billions of images with low latency.