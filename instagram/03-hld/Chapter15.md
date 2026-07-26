# Instagram System Design - Chapter 15
# Post & Media Service Low-Level Design (LLD)

> **Learning Goal**
>
> In the previous chapter, we designed the User Service.
>
> In this chapter, we'll design the **Post Service** and **Media Service**.
>
> These two services are responsible for one of the most critical operations in Instagram:
>
> **Uploading a Photo or Video**
>
> By the end of this chapter, you'll understand exactly what happens from the moment a user taps **Share** until followers see the post.

---

# Why Split Post Service and Media Service?

Many beginners combine everything into one service.

```
Upload Image

↓

Save Image

↓

Save Caption

↓

Generate Thumbnail

↓

Compress Image

↓

Store Metadata

↓

Publish Feed
```

This seems simple.

But it violates

```
Single Responsibility Principle
```

---

# Senior Engineer Thinking

Ask

> What are the responsibilities?

Saving an image is completely different from managing a post.

Therefore

```
Media Service

↓

Binary Files

-------------------------

Post Service

↓

Business Data
```

---

# Responsibilities

## Media Service

Owns

- Image Upload
- Video Upload
- Compression
- Thumbnail Generation
- Object Storage
- Virus Scan
- Metadata Extraction
- Image Processing

---

## Post Service

Owns

- Caption
- Location
- Tags
- Privacy
- Post Metadata
- Create/Delete Post
- Publish Events

---

# High-Level Architecture

```text
                 Mobile App

                      │

                      ▼

                API Gateway

            ┌─────────┴─────────┐

            ▼                   ▼

      Media Service      Post Service

            │                   │

            ▼                   ▼

     Object Storage       SQL Database

            │                   │

            └─────────┬─────────┘

                      ▼

                    Kafka
```

---

# Why Separate?

Imagine

Tomorrow

Instagram starts supporting

```
4K Videos

100 MB Uploads
```

Only

Media Service

changes.

Post Service

doesn't care.

Independent deployment.

---

# Database Design

## Post Table

```sql
Posts
-----------------------------------------

PostId

UserId

Caption

MediaId

Visibility

Location

CreatedAt

UpdatedAt

Status
```

---

# Why MediaId?

Notice

We don't store

```
Image URL
```

directly.

Instead

```
MediaId
```

points

to Media Service.

This allows

- Multiple Images
- Videos
- Future Media Types

---

# Media Table

```sql
Media
-----------------------------------------

MediaId

StoragePath

ThumbnailPath

MediaType

Width

Height

Duration

ContentType

FileSize

Checksum

Status

CreatedAt
```

---

# Why Checksum?

Suppose

Image upload

fails halfway.

Checksum verifies

file integrity.

---

# Why Status?

Possible values

```
Uploading

Processing

Ready

Failed

Deleted
```

Users only see

```
Ready
```

media.

---

# Relationship

```mermaid
erDiagram

POST ||--o{ MEDIA : contains
```

---

# Upload Flow (Naive)

Many beginners think

```text
Client

↓

Application

↓

SQL

↓

Done
```

Wrong.

The actual flow

is much longer.

---

# Production Upload Flow

```text
Client

↓

API Gateway

↓

Media Service

↓

Generate Upload URL

↓

Object Storage

↓

Media Processing

↓

Post Service

↓

Kafka

↓

Background Workers
```

---

# Step 1 - User Selects Image

Example

```
Vacation.jpg

5 MB
```

---

# Step 2 - Request Upload URL

Instead of sending

5 MB

through

Application Server,

Client asks

```
POST /media/upload-url
```

---

# Why?

Application should not become

a file transfer server.

---

# Response

```json
{
    "uploadUrl":"https://blob....",

    "mediaId":"MED12345"
}
```

---

# Step 3 - Direct Upload

Client uploads

directly

to

```
Azure Blob

or

Amazon S3
```

Application

is not involved.

---

# Sequence Diagram

```mermaid
sequenceDiagram

User->>Gateway: Request Upload URL

Gateway->>MediaService: Create Upload Session

MediaService-->>Gateway: Upload URL

Gateway-->>User: Upload URL

User->>ObjectStorage: Upload File

ObjectStorage-->>User: Success
```

---

# Step 4 - Upload Completed

Object Storage

notifies

Media Service.

Example

```
Blob Created
```

event.

---

# Step 5 - Validation

Media Service checks

- File Size
- File Type
- MIME Type
- Virus Scan
- Checksum

---

# Why Validate?

Suppose

User uploads

```
virus.exe
```

renamed as

```
holiday.jpg
```

Extension

lies.

Always verify

actual MIME type.

---

# Step 6 - Image Compression

Original

```
6000 × 4000

10 MB
```

Compress

to

```
2000 × 1333

1.5 MB
```

Huge bandwidth savings.

---

# Step 7 - Thumbnail Generation

Generate

```text
50x50

200x200

800x800
```

Why?

Different screens

need different sizes.

---

# Step 8 - Metadata Extraction

Extract

```
Width

Height

Camera

GPS

Orientation

Format
```

---

# Example

```json
{
    "width":1080,

    "height":1920,

    "type":"JPEG"
}
```

---

# Step 9 - AI Moderation

Question

Can users upload

anything?

No.

AI checks

- Nudity
- Violence
- Copyright
- Spam

---

# If AI Detects Violation

```
Status

Rejected
```

No post created.

---

# Step 10 - Create Post

Now

Media is ready.

Client calls

```http
POST /posts
```

Body

```json
{
    "mediaId":"MED12345",

    "caption":"Vacation Time!",

    "location":"Goa"
}
```

---

# Why Two APIs?

Instead of

```text
Upload

↓

Create Post
```

in one API,

we separate them.

Reason

Upload

may take

minutes.

Creating a post

takes milliseconds.

---

# Post Creation Flow

```text
Create Post

↓

Validate User

↓

Validate Media

↓

Insert Post

↓

Publish Event
```

---

# SQL Insert

```sql
INSERT INTO Posts

(PostId,

UserId,

MediaId,

Caption,

CreatedAt)
```

---

# Publish Event

Post Service

publishes

```json
{
   "event":"PostCreated",

   "postId":"P100",

   "userId":"U500",

   "mediaId":"MED12345"
}
```

---

# Consumers

Many services

listen.

```
Feed Service

Notification

Analytics

Search

Recommendation
```

No direct calls.

---

# Feed Service

Receives

```
PostCreated
```

Updates

Feed Cache.

---

# Notification Service

Sends

```
Amit added a new post.
```

---

# Analytics

Increments

```
Posts Created
```

metric.

---

# Search

Indexes

Caption

Hashtags

Location.

---

# Retry

Suppose

Object Storage

is temporarily unavailable.

Retry

```
3 Times

↓

1 sec

↓

2 sec

↓

4 sec
```

---

# Idempotency

Suppose

Client retries

same upload.

Don't create

two posts.

Use

```
UploadId

or

Idempotency-Key
```

---

# Upload States

```text
Requested

↓

Uploading

↓

Uploaded

↓

Processing

↓

Ready

↓

Published
```

---

# State Diagram

```mermaid
stateDiagram-v2

[*] --> Requested

Requested --> Uploading

Uploading --> Uploaded

Uploaded --> Processing

Processing --> Ready

Ready --> Published

Processing --> Failed
```

---

# Large Video Upload

Question

What if

video is

```
2 GB
```

Should client

upload

in one request?

No.

---

# Multipart Upload

Split

```
2 GB

↓

100 MB

↓

20 Parts
```

Upload

in parallel.

---

# Why Multipart?

Advantages

- Resume Failed Uploads
- Faster Upload
- Parallel Processing
- Lower Retry Cost

---

# Example

```text
Part1

Part2

Part3

Part4
```

If

Part3 fails

Retry only

Part3.

---

# Video Processing

Unlike images,

videos require

extra work.

Pipeline

```text
Upload

↓

Virus Scan

↓

Transcode

↓

Generate 1080p

↓

Generate 720p

↓

Generate 480p

↓

Thumbnail

↓

Ready
```

---

# Why Multiple Resolutions?

Poor Network

↓

480p

Good Network

↓

1080p

Adaptive Streaming.

---

# Monitoring

Track

```
Upload Success Rate

Upload Time

Compression Time

Thumbnail Time

AI Moderation Time

Storage Errors
```

---

# Logging

Log

```
MediaId

UserId

Upload Size

Content Type

Processing Time

Status
```

Never log

binary content.

---

# Security

Validate

- File Extension
- MIME Type
- Maximum Size
- Malware
- Ownership

---

# C# Interfaces

## Media Service

```csharp
public interface IMediaService
{
    Task<UploadUrlResponse> GenerateUploadUrlAsync();

    Task<MediaResponse> GetMediaAsync(Guid mediaId);

    Task ProcessMediaAsync(Guid mediaId);
}
```

---

## Post Service

```csharp
public interface IPostService
{
    Task<PostResponse> CreatePostAsync(CreatePostRequest request);

    Task DeletePostAsync(Guid postId);

    Task UpdateCaptionAsync(Guid postId, string caption);
}
```

---

# Complete Upload Sequence

```mermaid
sequenceDiagram

User->>Gateway: Request Upload URL

Gateway->>MediaService: Create Upload Session

MediaService-->>User: Upload URL

User->>ObjectStorage: Upload File

ObjectStorage-->>MediaService: Upload Completed

MediaService->>MediaDB: Save Metadata

MediaService->>Kafka: MediaUploaded

User->>PostService: Create Post

PostService->>PostDB: Save Post

PostService->>Kafka: PostCreated

Kafka->>FeedService: Update Feed

Kafka->>NotificationService: Notify Followers

Kafka->>AnalyticsService: Update Metrics

PostService-->>User: Success
```

---

# Common Mistakes

## ❌ Upload Through API Server

```text
Client

↓

API

↓

Storage
```

Bad.

Consumes

CPU

Memory

Bandwidth.

---

## ❌ Store Image in SQL

Bad

```text
VARBINARY(MAX)
```

Database grows

very quickly.

---

## ❌ No Validation

Allows

malicious files.

---

## ❌ Create Post Before Upload Completes

Users may see

broken images.

Always wait

until media

status is

```
Ready
```

---

# Interview Questions

## Q1. Why separate Post Service and Media Service?

**Expected Answer**

Post Service manages business metadata, while Media Service manages binary file storage and processing. This separation allows independent scaling and deployment.

---

## Q2. Why use Pre-Signed URLs?

**Expected Answer**

They allow clients to upload directly to object storage, eliminating unnecessary load on application servers.

---

## Q3. Why have a Media Status field?

**Expected Answer**

Media processing is asynchronous. The status indicates whether the media is uploading, processing, ready, failed, or deleted.

---

## Q4. Why generate thumbnails?

**Expected Answer**

Different clients require different image sizes. Serving the original image everywhere wastes bandwidth and increases latency.

---

## Q5. Why publish a `PostCreated` event instead of calling services directly?

**Expected Answer**

Event-driven architecture reduces coupling. New consumers can subscribe without modifying the Post Service.

---

## Q6. Why use Multipart Upload for videos?

**Expected Answer**

Large uploads become resumable, parallelizable, and more resilient to network failures.

---

# Final Architecture

```text
                    Mobile App
                         │
                         ▼
                   API Gateway
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
    Media Service                 Post Service
          │                             │
          ▼                             ▼
   Object Storage                  Post Database
          │                             │
          ▼                             ▼
  Image Processing                Kafka (PostCreated)
          │                             │
          ├──────────────┬──────────────┤
          ▼              ▼              ▼
    Thumbnail       AI Moderation   Metadata
          │
          ▼
         CDN
```

---

# End of Chapter 15

We now have a complete production-grade upload pipeline.

The next chapter will cover one of the most difficult and commonly asked interview topics:

# Chapter 16 - Notification Service LLD

We'll design:

- Push Notifications
- In-App Notifications
- Email Notifications
- Notification Preferences
- Fan-Out Architecture
- Delivery Guarantees
- Retry & Dead Letter Queue
- Device Token Management
- Notification Templates
- Batch Processing
- Rate Limiting
- Real-time Delivery (WebSocket/FCM/APNs)
- Complete database design
- End-to-end notification pipeline