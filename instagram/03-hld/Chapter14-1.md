# Instagram System Design - Chapter 14
# User Service Low-Level Design (LLD)

> **Learning Goal**
>
> In the previous chapter, we designed the Feed Service.
>
> Now we'll design one of the most important services in any application:
>
> **User Service**
>
> Almost every request in Instagram eventually depends on User Service.
>
> This chapter covers:
>
> - User Registration
> - Login
> - JWT Authentication
> - Refresh Tokens
> - Password Hashing
> - OAuth Login
> - Follow / Unfollow
> - Profile Update
> - Privacy Settings
> - User Blocking
> - Database Design
> - API Design
> - Internal Architecture
> - Production Considerations

---

# Why Do We Need a User Service?

Let's first understand the business.

Every Instagram user wants to

- Register
- Login
- Update Profile
- Change Password
- Follow People
- Unfollow People
- Block Users
- Make Account Private
- View Profile
- Logout

Instead of putting all this logic inside one application,

we isolate it into

```
User Service
```

---

# Responsibilities

User Service owns

```
Authentication

Authorization

Registration

Profile

Follow

Unfollow

Block

Privacy

Password

Refresh Token
```

---

# What It Does NOT Own

User Service does NOT own

```
Posts

Comments

Likes

Feed

Search

Notifications

Media
```

Remember

Each service owns

its own business domain.

---

# High-Level Architecture

```text
                  Mobile App

                       │

                       ▼

                  API Gateway

                       │

                       ▼

                  User Service

       ┌────────────┼─────────────┐

       ▼            ▼             ▼

 User Database   Redis Cache   Kafka Events
```

---

# Internal Architecture

```text
UserController

↓

UserService

↓

AuthenticationService

↓

PasswordService

↓

FollowService

↓

Repositories

↓

SQL Server
```

---

# Folder Structure

```text
UserService

├── Controllers

├── Services

├── Repositories

├── Authentication

├── Authorization

├── Validators

├── DTO

├── Models

├── Events

├── Middleware

├── BackgroundWorkers
```

---

# Database Design

Question

What tables do we need?

Answer

```
Users

RefreshTokens

Followers

BlockedUsers

UserSettings

LoginHistory
```

---

# Users Table

```sql
Users
--------------------------

UserId

Username

Email

PhoneNumber

PasswordHash

DisplayName

Bio

ProfilePictureUrl

IsPrivate

IsVerified

Status

CreatedAt

UpdatedAt
```

---

# Why Store PasswordHash?

Never store

```text
Password
```

Always store

```
Password Hash
```

---

# Password Example

User enters

```
Password123
```

Database stores

```
$2b$12$9xV.......
```

Even database administrators

cannot recover

original password.

---

# Users Table Indexes

```sql
PRIMARY KEY(UserId)

UNIQUE(UserName)

UNIQUE(Email)

INDEX(DisplayName)
```

---

# Followers Table

Relationship

```
Many Users

↓

Follow

↓

Many Users
```

Database

```sql
Followers

---------------------

FollowerId

FollowingId

CreatedAt
```

Example

|Follower|Following|
|----------|-----------|
|Rahul|Amit|
|John|Amit|
|Sara|Rahul|

---

# Composite Index

```sql
PRIMARY KEY

(FollowerId, FollowingId)
```

Why?

Query

```sql
Does Rahul

follow Amit?
```

Very fast.

---

# BlockedUsers Table

```sql
BlockedUsers

---------------------

BlockedBy

BlockedUser

CreatedAt
```

---

# UserSettings

```sql
UserSettings

--------------------

UserId

IsPrivate

AllowComments

AllowMessages

Theme

Language
```

---

# RefreshToken Table

```sql
RefreshTokens

----------------------

TokenId

UserId

Token

ExpiresAt

CreatedAt

IsRevoked
```

---

# LoginHistory

```sql
LoginHistory

--------------------

UserId

IPAddress

Device

Country

LoginTime
```

Useful for

Security

Audit

Fraud Detection

---

# Entity Relationship Diagram

```mermaid
erDiagram

USERS ||--o{ FOLLOWERS : follows

USERS ||--o{ REFRESHTOKENS : owns

USERS ||--|| USERSETTINGS : has

USERS ||--o{ LOGINHISTORY : logs

USERS ||--o{ BLOCKEDUSERS : blocks
```

---

# Registration Flow

User clicks

```
Sign Up
```

---

Step 1

Validate request.

---

Step 2

Check

```
Username Exists?
```

---

Step 3

Check

```
Email Exists?
```

---

Step 4

Hash Password.

---

Step 5

Insert User.

---

Step 6

Publish Event

```
UserCreated
```

---

Step 7

Return Success.

---

# Registration Sequence

```mermaid
sequenceDiagram

User->>Gateway:Register

Gateway->>UserService:Register

UserService->>SQL:Check Email

SQL-->>UserService:Available

UserService->>PasswordService:Hash Password

PasswordService-->>UserService:Hash

UserService->>SQL:Insert User

SQL-->>UserService:Success

UserService->>Kafka:Publish UserCreated

UserService-->>Gateway:Success

Gateway-->>User:201 Created
```

---

# Password Hashing

Question

Should we encrypt password?

No.

Use

```
Hash
```

---

# Difference

Encryption

```
Can be decrypted.
```

Hashing

```
Cannot be reversed.
```

---

# Password Login

User enters

```
Password123
```

Flow

```text
Password

↓

Hash Again

↓

Compare Hash

↓

Login Success
```

---

# Why BCrypt?

BCrypt

is intentionally

slow.

Makes

brute-force attacks

much harder.

---

# Login Flow

```text
Email

↓

Password

↓

Find User

↓

Verify Hash

↓

Generate JWT

↓

Generate Refresh Token

↓

Return Tokens
```

---

# JWT Payload

```json
{
  "sub":"12345",

  "username":"amit",

  "role":"User",

  "exp":123456789
}
```

---

# Response

```json
{
    "accessToken":"JWT",

    "refreshToken":"XYZ",

    "expiresIn":3600
}
```

---

# Why Refresh Token?

JWT

expires quickly.

Example

```
15 Minutes
```

Refresh Token

```
30 Days
```

Allows

new JWT

without login.

---

# Authentication Flow

```text
Login

↓

JWT

↓

Every Request

↓

Authorization Header

↓

API Gateway

↓

User Service (only when needed)
```

---

# OAuth Login

Users may login using

- Google
- Apple
- Facebook

Flow

```text
Mobile App

↓

Google Login

↓

Google Returns Token

↓

User Service Validates

↓

Create User (First Time)

↓

Generate JWT
```

---

# Follow User Flow

User A

follows

User B

---

Flow

```text
Follow API

↓

Insert Followers Table

↓

Publish UserFollowed Event

↓

Feed Service Updates Feed

↓

Notification Service Sends Alert
```

---

# Why Publish Event?

Instead of calling

Feed Service

directly,

publish

```
UserFollowed
```

event.

Loose coupling.

---

# Unfollow

Flow

```text
Delete

Followers Table

↓

Publish Event

↓

Feed Cache Updated
```

---

# Private Account

Question

User profile

is private.

Can everyone

see posts?

No.

---

Flow

```text
Request Follow

↓

Pending

↓

User Accepts

↓

Followers Table Updated
```

---

# Block User

Suppose

Rahul blocks Amit.

Flow

```text
Insert

BlockedUsers

↓

Hide Posts

↓

Hide Profile

↓

Prevent Messages
```

---

# API Design

## Register

```http
POST /users/register
```

---

## Login

```http
POST /users/login
```

---

## Refresh Token

```http
POST /users/refresh
```

---

## Logout

```http
POST /users/logout
```

---

## Profile

```http
GET /users/{id}
```

---

## Update Profile

```http
PUT /users/{id}
```

---

## Follow

```http
POST /users/{id}/follow
```

---

## Unfollow

```http
DELETE /users/{id}/follow
```

---

## Block

```http
POST /users/{id}/block
```

---

# Redis Cache

Frequently cached

```
User Profile

Follower Count

Following Count

Privacy Settings
```

---

Redis Keys

```text
user:101

followers:101

settings:101
```

---

# Kafka Events

User Service publishes

```
UserCreated

UserUpdated

UserFollowed

UserUnfollowed

UserBlocked
```

---

Consumers

```
Feed Service

Notification

Analytics

Recommendation
```

---

# C# Interfaces

```csharp
public interface IUserService
{
    Task<UserDto> RegisterAsync(RegisterRequest request);

    Task<LoginResponse> LoginAsync(LoginRequest request);

    Task FollowAsync(Guid followerId, Guid followingId);

    Task UpdateProfileAsync(UpdateProfileRequest request);
}
```

---

# Error Handling

Example

Email already exists.

Return

```http
409 Conflict
```

---

Wrong Password

```http
401 Unauthorized
```

---

User Not Found

```http
404 Not Found
```

---

# Monitoring

Track

```
Registration Rate

Login Success Rate

Login Failure Rate

JWT Validation Failures

Follower Growth

Password Reset Requests
```

---

# Logging

Log

```
UserId

RequestId

IPAddress

Device

Country

Login Result
```

Never log

```
Passwords

JWT Tokens

Refresh Tokens
```

---

# Security Best Practices

✅ HTTPS Only

✅ Hash Passwords

✅ Short-lived JWT

✅ Rotate Refresh Tokens

✅ MFA Support

✅ Rate Limit Login

✅ CAPTCHA after repeated failures

---

# Scaling

User Service

is

stateless.

Scale horizontally.

```text
User Service 1

User Service 2

User Service 3

↓

Shared Database
```

---

# Advantages

✅ Independent deployment

✅ Independent scaling

✅ Centralized authentication

✅ Better security

---

# Interview Questions

## Q1. Why hash passwords instead of encrypting them?

**Expected Answer**

Passwords only need verification, not recovery. Hashing is one-way and significantly more secure than encryption for password storage.

---

## Q2. Why use Refresh Tokens?

**Expected Answer**

Short-lived JWTs reduce risk if compromised. Refresh tokens allow issuing new JWTs without requiring the user to log in again.

---

## Q3. Why publish `UserFollowed` as an event?

**Expected Answer**

It decouples the User Service from downstream services. Feed, Notification, Analytics, and Recommendation services can react independently.

---

## Q4. Why have a separate Followers table?

**Expected Answer**

Following is a many-to-many relationship. A junction table models this efficiently and supports fast queries with composite indexes.

---

## Q5. What data should be cached?

**Expected Answer**

Frequently read, infrequently changing data such as user profiles, follower counts, and user settings.

---

# Final User Service Architecture

```text
                  Mobile App
                       │
                       ▼
                 API Gateway
                       │
                       ▼
                  User Service
                       │
     ┌─────────────────┼─────────────────┐
     ▼                 ▼                 ▼
 Authentication   Follow Service   Profile Service
     │                 │                 │
     └─────────────────┼─────────────────┘
                       ▼
                  User Database
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
         Redis                 Kafka
                                  │
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                    ▼
        Feed Service     Notification Service   Analytics
```

---

# End of Chapter 14

The **User Service** is now completely designed.

## Next Chapter (Chapter 15)

We'll design the **Post & Media Service LLD**, including:

- Complete Post database schema
- Upload API internals
- Multipart upload
- Pre-signed URLs
- Image compression
- Video upload pipeline
- Thumbnail generation
- Content moderation (AI)
- Metadata extraction
- Storage optimization
- End-to-end upload sequence
- Failure handling
- Retry mechanisms
- Large file upload strategies
- Production optimizations used by Instagram