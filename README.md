&#x20;\<p align="center">
&#x20; \<h1 align="center">Real-Time Chat Application\</h1>
&#x20; \<p align="center">
&#x20;   \<strong>Build a Real-Time Messaging Platform From Scratch\</strong>
&#x20; \</p>
&#x20; \<p align="center">
&#x20;   A scalable chat application powered by Node.js, TypeScript, Socket.IO, and PostgreSQL.
&#x20; \</p>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Node.js-26_LTS-339933?logo=node.js&logoColor=white](https://img.shields.io/badge/Node.js-26_LTS-339933?logo=node.js\&logoColor=white)" alt="Node.js" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript\&logoColor=white)" alt="TypeScript" />
&#x20; \<img src="[https://img.shields.io/badge/Fastify-Framework-black?logo=fastify&logoColor=white](https://img.shields.io/badge/Fastify-Framework-black?logo=fastify\&logoColor=white)" alt="Fastify" />
&#x20; \<img src="[https://img.shields.io/badge/Socket.IO-Real--Time-black?logo=socket.io&logoColor=white](https://img.shields.io/badge/Socket.IO-Real--Time-black?logo=socket.io\&logoColor=white)" alt="Socket.IO" />
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql\&logoColor=white)" alt="PostgreSQL" />
&#x20; \<img src="[https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis\&logoColor=white)" alt="Redis" />
&#x20; \<img src="[https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker\&logoColor=white)" alt="Docker" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green.svg](https://img.shields.io/badge/License-MIT-green.svg)" alt="MIT License" />
\</p>

---

## 📖 Table of Contents

- [1. Introduction](#-1-introduction)
- [2. Project Goals](#-2-project-goals)
- [3. Features](#-3-features)
- [4. Technology Stack](#-4-technology-stack)
- [5. System Architecture](#-5-system-architecture)
- [6. Project Structure](#-6-project-structure)
- [7. Installation](#-7-installation)
- [8. Environment Configuration](#-8-environment-configuration)
- [9. Database Design](#-9-database-design)
- [10. REST API Documentation](#-10-rest-api-documentation)
- [11. WebSocket Event Documentation](#-11-websocket-event-documentation)
- [12. Real-Time Messaging Flow](#-12-real-time-messaging-flow)
- [13. Authentication and Authorization](#-13-authentication-and-authorization)
- [14. Message Delivery and Read Receipts](#-14-message-delivery-and-read-receipts)
- [15. Security](#-15-security)
- [16. Testing](#-16-testing)
- [17. Performance and Scalability](#-17-performance-and-scalability)
- [18. Docker and Deployment](#-18-docker-and-deployment)
- [19. Development Roadmap](#-19-development-roadmap)
- [20. Learning Resources](#-20-learning-resources)
- [21. Contributing](#-21-contributing)
- [22. License](#-22-license)

---

## 🚀 1. Introduction

The Real-Time Chat Application is a messaging platform designed to provide instant communication between users.

The project uses **Node.js and Socket.IO** to enable real-time communication, while PostgreSQL stores permanent application data.

Users will be able to register, authenticate, create conversations, send messages, receive messages instantly, and communicate with other users.

The system is designed with a modular backend architecture that can grow from a simple messaging application into a larger communication platform.

### Main Objectives

- Understand real-time communication using WebSockets.
- Build a scalable backend using Node.js.
- Develop REST APIs using Fastify.
- Manage permanent data using PostgreSQL.
- Implement authentication and authorization.
- Build private and group messaging.
- Handle real-time events using Socket.IO.
- Manage online users and typing indicators.
- Implement message delivery and read receipts.
- Prepare the system for production deployment.

### Project Status

**Development Status:** In Progress

This repository describes the target architecture and implementation roadmap. Features should be marked complete as their implementation and tests are added.

---

## 🎯 2. Project Goals

The project is divided into several development goals.

| Level        | Development Goal                  |
| ------------ | --------------------------------- |
| Beginner     | Understand Node.js and TypeScript |
| Beginner     | Build HTTP APIs                   |
| Intermediate | Connect PostgreSQL                |
| Intermediate | Implement authentication          |
| Intermediate | Create WebSocket connections      |
| Advanced     | Implement real-time messaging     |
| Advanced     | Build group conversations         |
| Advanced     | Handle online presence            |
| Advanced     | Implement message delivery        |
| Expert       | Improve scalability               |
| Expert       | Deploy production infrastructure  |

---

## ✨ 3. Features

### 3.1 Authentication

- User registration
- User login
- Password hashing
- JWT access tokens
- Refresh token rotation
- Logout
- Session management
- Socket authentication

### 3.2 User Management

- User profiles
- Update username
- Update profile picture
- Search users
- View user information
- Block users

### 3.3 Private Messaging

- Create private conversations
- Send text messages
- Receive messages instantly
- Load message history
- Edit messages
- Delete messages
- Message timestamps
- Message pagination

### 3.4 Group Messaging

- Create group conversations
- Add group members
- Remove group members
- Change group information
- Group administrators
- Group permissions

### 3.5 Real-Time Features

- Online and offline status
- Typing indicators
- Instant message delivery
- Message acknowledgements
- Reconnection handling
- Unread message counts
- Read receipts
- Multi-device synchronization

### 3.6 Media and Attachments

- Image uploads
- File uploads
- Document attachments
- Image previews
- File metadata
- Secure file access

### 3.7 Advanced Features

- Message reactions
- Message search
- Notifications
- User blocking
- Message reporting
- Redis-based presence
- Multi-server broadcasting
- Performance monitoring

---

## 🛠️ 4. Technology Stack

### Backend

| Technology     | Purpose                 |
| -------------- | ----------------------- |
| Node.js 26 LTS | JavaScript runtime      |
| TypeScript     | Type-safe programming   |
| Fastify        | HTTP API framework      |
| Socket.IO      | Real-time communication |
| Zod            | Input validation        |
| Argon2         | Password hashing        |
| JWT            | Authentication          |
| Prisma ORM 7   | Database access         |

### Database and Infrastructure

| Technology     | Purpose                          |
| -------------- | -------------------------------- |
| PostgreSQL     | Permanent data storage           |
| Redis          | Caching and distributed presence |
| Docker         | Containerization                 |
| Object Storage | Images and file storage          |

### Frontend

| Technology         | Purpose                    |
| ------------------ | -------------------------- |
| React              | User interface             |
| TypeScript         | Frontend type safety       |
| Vite               | Development and build tool |
| Socket.IO Client   | Real-time connection       |
| CSS / Tailwind CSS | User interface styling     |

---

## 🏗️ 5. System Architecture

The application follows a modular client-server architecture.

### High-Level Architecture

```text
                   CHAT APPLICATION
                          |
             +------------+------------+
             |                         |
          FRONTEND                  BACKEND
             |                         |
       React / TypeScript          Node.js
             |                         |
       Socket.IO Client            Fastify
             |                         |
             +------ HTTP / WS --------+
                          |
                   APPLICATION LAYER
                          |
             +------------+------------+
             |            |            |
          REST API    Socket.IO    Services
             |            |            |
             +------------+------------+
                          |
                    DATA LAYER
                          |
             +------------+------------+
             |            |            |
         PostgreSQL     Redis      Object Storage
         Main Data    Cache/Scale    File Storage
```

### Backend Communication

**REST API**

Used for:

- Registration
- Login
- User profiles
- Conversation creation
- Message history
- File upload requests

**WebSocket / Socket.IO**

Used for:

- Sending real-time messages
- Receiving messages
- Typing indicators
- Online presence
- Read receipt updates
- Live conversation updates

### Important Architecture Rule

Every message should follow this sequence:

```text
Client sends message
        |
        v
Authenticate user
        |
        v
Validate message payload
        |
        v
Check conversation membership
        |
        v
Save message to PostgreSQL
        |
        v
Broadcast saved message
        |
        v
Send acknowledgement
```

Messages must be saved successfully before they are broadcast as persisted messages.

---

## 📁 6. Project Structure

The project uses a monorepo structure.

```text
realtime-chat/
│
├── apps/
│   │
│   ├── api/
│   │   ├── src/
│   │   │   ├── server.ts
│   │   │   ├── app.ts
│   │   │   │
│   │   │   ├── config/
│   │   │   │   ├── env.ts
│   │   │   │   └── constants.ts
│   │   │   │
│   │   │   ├── plugins/
│   │   │   │   ├── database.ts
│   │   │   │   ├── authentication.ts
│   │   │   │   ├── cors.ts
│   │   │   │   └── rate-limit.ts
│   │   │   │
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── conversations/
│   │   │   │   ├── messages/
│   │   │   │   ├── attachments/
│   │   │   │   └── notifications/
│   │   │   │
│   │   │   ├── realtime/
│   │   │   │   ├── socket.ts
│   │   │   │   ├── socket-auth.ts
│   │   │   │   ├── socket-events.ts
│   │   │   │   ├── socket-rooms.ts
│   │   │   │   └── handlers/
│   │   │   │       ├── message.handler.ts
│   │   │   │       ├── typing.handler.ts
│   │   │   │       ├── presence.handler.ts
│   │   │   │       ├── conversation.handler.ts
│   │   │   │       └── read-receipt.handler.ts
│   │   │   │
│   │   │   ├── services/
│   │   │   │   ├── password.service.ts
│   │   │   │   ├── token.service.ts
│   │   │   │   └── storage.service.ts
│   │   │   │
│   │   │   ├── middleware/
│   │   │   ├── utils/
│   │   │   └── tests/
│   │   │
│   │   ├── prisma/
│   │   │   └── schema.prisma
│   │   │
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── web/
│       ├── src/
│       │   ├── components/
│       │   ├── pages/
│       │   ├── hooks/
│       │   ├── services/
│       │   ├── stores/
│       │   └── types/
│       │
│       └── package.json
│
├── packages/
│   └── contracts/
│       └── src/
│           ├── events.ts
│           ├── types.ts
│           └── message.schema.ts
│
├── infra/
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── docs/
│   ├── architecture.md
│   ├── database.md
│   ├── rest-api.md
│   └── websocket-events.md
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### Folder Responsibilities

| Folder                  | Responsibility                   |
| ----------------------- | -------------------------------- |
| `apps/api`              | Backend application              |
| `apps/web`              | Frontend application             |
| `modules/auth`          | Authentication                   |
| `modules/users`         | User management                  |
| `modules/conversations` | Conversation management          |
| `modules/messages`      | Message management               |
| `realtime`              | Socket.IO infrastructure         |
| `services`              | Business logic services          |
| `prisma`                | Database schema and migrations   |
| `contracts`             | Shared types and event contracts |
| `infra`                 | Docker and infrastructure        |
| `docs`                  | Technical documentation          |

---

## 💻 7. Installation

### 7.1 Prerequisites

Install the following tools:

- Node.js 26 LTS
- npm
- PostgreSQL
- Git
- Docker
- A code editor such as VS Code

Check your versions:

```bash
node --version
npm --version
git --version
```

### 7.2 Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/realtime-chat.git

cd realtime-chat
```

### 7.3 Install Dependencies

Once the root npm workspace and package configurations have been created:

```bash
npm install
```

### 7.4 Start PostgreSQL

When the Docker Compose configuration is available:

```bash
docker compose -f infra/docker-compose.yml up -d postgres
```

### 7.5 Configure Environment

Create your environment file from the example:

```bash
cp .env.example apps/api/.env
```

Update the database connection and security secrets.

### 7.6 Database Migration

From the API directory:

```bash
cd apps/api

npx prisma migrate dev --name init
npx prisma generate
```

Prisma 7 requires a PostgreSQL driver adapter and the corresponding Prisma configuration. Follow the official Prisma setup instructions when creating the database client.

### 7.7 Start Development Servers

After the API and web workspace scripts have been configured:

```bash
# From the repository root
npm run dev
```

The target local development URLs are:

| Service    | URL                                                          |
| ---------- | ------------------------------------------------------------ |
| Frontend   | [http://localhost:5173](http://localhost:5173)               |
| Backend    | [http://localhost:3000](http://localhost:3000)               |
| API health | [http://localhost:3000/health](http://localhost:3000/health) |

These are the intended development settings; configure the ports and scripts in the application as part of the setup.

---

## 🔐 8. Environment Configuration

Create `.env.example` in the repository root or adapt it to your API configuration.

```env
# Application
NODE_ENV=development
PORT=3000

# Frontend origin
WEB_ORIGIN=http://localhost:5173

# PostgreSQL
DATABASE_URL=postgresql://postgres:password@localhost:5432/realtime_chat?schema=public

# Authentication
ACCESS_TOKEN_SECRET=replace_with_a_secure_random_secret
REFRESH_TOKEN_SECRET=replace_with_another_secure_random_secret

ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_TTL=7d

# Redis
REDIS_URL=redis://localhost:6379

# File storage
STORAGE_ENDPOINT=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
```

**Security Notes:**

- Never commit real `.env` files.
- Never expose authentication secrets to frontend code.
- Use long, randomly generated secrets.
- Use separate secrets for access and refresh tokens.
- Validate all environment variables when the server starts.
- Use production secrets from your deployment platform.

---

## 🗄️ 9. Database Design

The application uses PostgreSQL for permanent data storage.

### Main Database Tables

#### Users

Stores user accounts.

| Column       | Type      |
| ------------ | --------- |
| id           | UUID      |
| username     | VARCHAR   |
| email        | VARCHAR   |
| passwordHash | VARCHAR   |
| avatarUrl    | VARCHAR   |
| createdAt    | TIMESTAMP |
| updatedAt    | TIMESTAMP |

#### Conversations

Stores private and group conversations.

| Column        | Type      |
| ------------- | --------- |
| id            | UUID      |
| type          | ENUM      |
| title         | VARCHAR   |
| createdById   | UUID      |
| lastMessageAt | TIMESTAMP |
| createdAt     | TIMESTAMP |

#### Conversation Members

Stores conversation membership.

| Column            | Type      |
| ----------------- | --------- |
| conversationId    | UUID      |
| userId            | UUID      |
| role              | ENUM      |
| joinedAt          | TIMESTAMP |
| lastReadMessageId | UUID      |
| mutedAt           | TIMESTAMP |

#### Messages

Stores permanent messages.

| Column          | Type      |
| --------------- | --------- |
| id              | UUID      |
| conversationId  | UUID      |
| senderId        | UUID      |
| clientMessageId | UUID      |
| type            | ENUM      |
| body            | TEXT      |
| createdAt       | TIMESTAMP |
| editedAt        | TIMESTAMP |
| deletedAt       | TIMESTAMP |

#### Attachments

Stores uploaded file metadata.

| Column     | Type      |
| ---------- | --------- |
| id         | UUID      |
| messageId  | UUID      |
| storageKey | VARCHAR   |
| fileName   | VARCHAR   |
| mimeType   | VARCHAR   |
| fileSize   | BIGINT    |
| createdAt  | TIMESTAMP |

### Database Relationships

```text
USER
 |
 +------ CONVERSATION_MEMBER
 |              |
 |              |
 |         CONVERSATION
 |              |
 +---------- MESSAGE
                |
            ATTACHMENT
```

### Database Requirements

- Use UUID identifiers.
- Add unique constraints to email and username.
- Add indexes to frequently queried columns.
- Add a composite unique constraint to conversation membership.
- Prevent duplicate messages with a unique `(senderId, clientMessageId)` constraint.
- Use database transactions where multiple writes must succeed together.
- Use cursor-based pagination for message history.

---

## 🌐 10. REST API Documentation

REST APIs handle authentication, user management, conversation management, and message history.

Base URL:

```text
http://localhost:3000/api
```

### Authentication Endpoints

| Method | Endpoint         | Description          |
| ------ | ---------------- | -------------------- |
| POST   | `/auth/register` | Register user        |
| POST   | `/auth/login`    | User login           |
| POST   | `/auth/refresh`  | Refresh access token |
| POST   | `/auth/logout`   | Logout               |

### User Endpoints

| Method | Endpoint        | Description      |
| ------ | --------------- | ---------------- |
| GET    | `/users/me`     | Get current user |
| PATCH  | `/users/me`     | Update profile   |
| GET    | `/users/search` | Search users     |
| GET    | `/users/:id`    | Get user profile |

### Conversation Endpoints

| Method | Endpoint                             | Description         |
| ------ | ------------------------------------ | ------------------- |
| GET    | `/conversations`                     | Get conversations   |
| POST   | `/conversations`                     | Create conversation |
| GET    | `/conversations/:id`                 | Get conversation    |
| GET    | `/conversations/:id/members`         | Get members         |
| POST   | `/conversations/:id/members`         | Add members         |
| DELETE | `/conversations/:id/members/:userId` | Remove member       |

### Message Endpoints

| Method | Endpoint                      | Description           |
| ------ | ----------------------------- | --------------------- |
| GET    | `/conversations/:id/messages` | Get message history   |
| POST   | `/attachments/upload-url`     | Create upload request |

### Message Pagination Example

```http
GET /api/conversations/123/messages?limit=30&cursor=message-id
```

The cursor should identify the position from which older messages are loaded.

---

## ⚡ 11. WebSocket Event Documentation

Socket.IO provides real-time communication between the frontend and backend.

### Client-to-Server Events

| Event                | Description                     |
| -------------------- | ------------------------------- |
| `conversation:join`  | Join an authorized conversation |
| `conversation:leave` | Leave a conversation            |
| `message:send`       | Send a new message              |
| `message:edit`       | Edit a message                  |
| `message:delete`     | Delete a message                |
| `message:read`       | Mark messages as read           |
| `typing:start`       | Start typing                    |
| `typing:stop`        | Stop typing                     |
| `presence:subscribe` | Subscribe to presence changes   |

### Server-to-Client Events

| Event                  | Description          |
| ---------------------- | -------------------- |
| `message:new`          | New message received |
| `message:updated`      | Message edited       |
| `message:deleted`      | Message deleted      |
| `message:read:update`  | Read receipt update  |
| `typing:update`        | Typing status update |
| `presence:update`      | Online status update |
| `conversation:updated` | Conversation updated |
| `socket:error`         | Socket-level error   |

### Message Payload

Example client request:

```json
{
  "conversationId": "conversation-123",
  "clientMessageId": "unique-message-001",
  "text": "Hello! How are you?"
}
```

### Successful Acknowledgement

```json
{
  "ok": true,
  "message": {
    "id": "message-123",
    "conversationId": "conversation-123",
    "senderId": "user-123",
    "text": "Hello! How are you?",
    "createdAt": "2026-12-16T12:00:00.000Z"
  }
}
```

The sender ID must come from the authenticated socket session, not from the client payload.

---

## 💬 12. Real-Time Messaging Flow

The application uses Socket.IO rooms to organize real-time connections.

### Room Structure

**User Room**

```text
user:USER_ID
```

Each authenticated user can have multiple connected devices or browser sessions.

**Conversation Room**

```text
conversation:CONVERSATION_ID
```

Only authorized conversation members should be allowed to join.

### Sending Messages

```text
        USER A
           |
           |
     Send Message
           |
           v
    SOCKET.IO SERVER
           |
           v
    AUTHENTICATION
           |
           v
    AUTHORIZATION
           |
           v
    MESSAGE SERVICE
           |
           v
      POSTGRESQL
           |
           v
    MESSAGE SAVED
           |
           v
    BROADCAST EVENT
           |
      +----+----+
      |         |
      v         v
    USER A    USER B
      |         |
      v         v
   ACKNOWLEDGE  DISPLAY
```

### Important Rules

1. Authenticate every connection.
2. Validate every incoming event.
3. Verify conversation membership.
4. Save messages before broadcasting.
5. Use unique client message IDs to prevent duplicate records.
6. Return acknowledgements to the sender.
7. Recover missed messages from the database after reconnecting.

Socket.IO provides delivery and reconnection features, but your application still needs database-backed message recovery and duplicate protection.

---

## 🔑 13. Authentication and Authorization

Authentication determines who the user is.

Authorization determines what the user is allowed to do.

### Authentication Flow

```text
User Registration
       |
       v
Validate Input
       |
       v
Hash Password
       |
       v
Save User
       |
       v
User Login
       |
       v
Verify Password
       |
       v
Issue Access Token
       |
       v
Authenticated Requests
```

### Access Token

Used to authenticate API requests and Socket.IO connections.

### Refresh Token

Used to obtain a new access token when an existing access token expires.

Refresh tokens should be securely stored, rotated, and revocable.

### Socket Authentication

The frontend passes its access token through the Socket.IO authentication handshake.

The backend validates the token before allowing the socket connection.

Never trust a user ID supplied directly by the client.

---

## ✅ 14. Message Delivery and Read Receipts

The application should distinguish between different message states.

| Status    | Meaning                                       |
| --------- | --------------------------------------------- |
| Sending   | Message is being submitted                    |
| Sent      | Server has persisted the message              |
| Delivered | Recipient device has acknowledged receipt     |
| Read      | Recipient has opened or read the conversation |

### Read Receipt Flow

```text
User A Sends Message
         |
         v
Message Saved
         |
         v
User B Receives Message
         |
         v
User B Opens Conversation
         |
         v
User B Sends Read Event
         |
         v
Server Updates Read Position
         |
         v
User A Receives Read Update
```

For the initial version, store `lastReadMessageId` per conversation member.

For advanced per-message delivery receipts across multiple devices, implement a dedicated receipts table.

---

## 🛡️ 15. Security

Security should be implemented before production deployment.

### Authentication Security

- Hash passwords using Argon2id.
- Protect refresh tokens.
- Validate access tokens.
- Revoke invalidated sessions.
- Never store plaintext passwords.

### API Security

- Validate request bodies.
- Validate query parameters.
- Apply rate limiting.
- Configure trusted CORS origins.
- Use HTTPS.
- Handle errors safely.
- Avoid exposing internal database errors.

### WebSocket Security

- Authenticate socket connections.
- Authorize room membership.
- Validate every event.
- Enforce payload-size limits.
- Apply event rate limits.
- Prevent sender ID spoofing.
- Avoid broadcasting private information.

### File Upload Security

- Validate MIME types.
- Validate file size.
- Use secure object storage.
- Generate controlled download URLs.
- Prevent unauthorized file access.
- Do not trust filenames or extensions supplied by clients.

---

## 🧪 16. Testing

Testing ensures that the application works correctly under normal and unexpected conditions.

### Unit Testing

Test individual functions and services.

Examples:

- Password hashing
- Token generation
- Message validation
- Conversation permissions
- Message creation

### Integration Testing

Test interactions between modules.

Examples:

- Registration with PostgreSQL
- Login with PostgreSQL
- Conversation creation
- Message persistence
- Database transactions

### WebSocket Testing

Test real-time behavior.

Examples:

- Socket connection
- Socket authentication
- Conversation room joining
- Message sending
- Message broadcasting
- Acknowledgements
- Reconnection
- Duplicate message prevention

### Load Testing

Test application performance.

Examples:

- Concurrent socket connections
- Simultaneous messages
- High-volume conversation rooms
- Database query performance
- Reconnection spikes

---

## 📈 17. Performance and Scalability

Begin with a simple deployment architecture and scale when necessary.

### Stage 1 — Development

```text
Frontend
   |
   v
Node.js + Socket.IO
   |
   v
PostgreSQL
```

### Stage 2 — Growing Application

```text
Frontend
   |
   v
Node.js + Socket.IO
   |
   +----------+
   |          |
   v          v
PostgreSQL  Redis
```

### Stage 3 — Multiple Servers

```text
              FRONTEND
                  |
                  v
             LOAD BALANCER
                  |
          +-------+-------+
          |       |       |
          v       v       v
        API 1   API 2   API 3
          |       |       |
          +-------+-------+
                  |
          +-------+-------+
          |               |
          v               v
      PostgreSQL         Redis
```

### Optimization Checklist

- Use database indexes.
- Use cursor-based pagination.
- Avoid loading unnecessary messages.
- Use Redis for distributed presence where necessary.
- Use a Socket.IO Redis adapter for multi-server broadcasting.
- Store files outside the message database.
- Monitor database connections.
- Implement message recovery after reconnecting.
- Test real-world concurrent connections.

**Important:** Redis improves coordination across server instances. PostgreSQL remains the permanent source of truth for messages and conversations.

---

## 🐳 18. Docker and Deployment

Docker is used to create consistent development and production environments.

### Docker Development

```bash
docker compose -f infra/docker-compose.yml up -d
```

Check running containers:

```bash
docker ps
```

Stop containers:

```bash
docker compose -f infra/docker-compose.yml down
```

### Production Deployment Checklist

- [ ] Configure production environment variables.
- [ ] Set up production PostgreSQL.
- [ ] Configure database migrations.
- [ ] Configure Redis if required.
- [ ] Build frontend assets.
- [ ] Build the Node.js backend.
- [ ] Configure HTTPS.
- [ ] Configure WebSocket connections.
- [ ] Configure CORS.
- [ ] Configure reverse proxy and load balancing.
- [ ] Configure database backups.
- [ ] Configure error monitoring.
- [ ] Configure application logging.
- [ ] Perform load testing.

---

## 🗺️ 19. Development Roadmap

The project should be developed in the following order.

### Phase 1 — Project Foundation

- [ ] Initialize Node.js project.
- [ ] Configure TypeScript.
- [ ] Configure Fastify.
- [ ] Configure Socket.IO.
- [ ] Set up PostgreSQL.
- [ ] Set up Prisma.
- [ ] Configure environment variables.
- [ ] Configure logging.

### Phase 2 — Authentication

- [ ] Create registration API.
- [ ] Create login API.
- [ ] Hash passwords.
- [ ] Implement access tokens.
- [ ] Implement refresh tokens.
- [ ] Implement logout.
- [ ] Implement socket authentication.

### Phase 3 — User Management

- [ ] Create user profile.
- [ ] Update profile.
- [ ] Search users.
- [ ] Upload profile pictures.
- [ ] Manage account sessions.

### Phase 4 — Conversation Management

- [ ] Create private conversations.
- [ ] Create group conversations.
- [ ] Add members.
- [ ] Remove members.
- [ ] Update group information.
- [ ] Retrieve conversations.

### Phase 5 — Messaging

- [ ] Send text messages.
- [ ] Save messages to PostgreSQL.
- [ ] Retrieve messages.
- [ ] Implement pagination.
- [ ] Implement editing.
- [ ] Implement deletion.
- [ ] Prevent duplicate messages.

### Phase 6 — Real-Time Communication

- [ ] Configure Socket.IO.
- [ ] Authenticate connections.
- [ ] Implement user rooms.
- [ ] Implement conversation rooms.
- [ ] Implement message broadcasting.
- [ ] Implement acknowledgements.
- [ ] Implement reconnect synchronization.

### Phase 7 — Advanced Chat Features

- [ ] Online presence.
- [ ] Offline presence.
- [ ] Typing indicators.
- [ ] Delivered status.
- [ ] Read receipts.
- [ ] Unread counts.
- [ ] Emoji reactions.
- [ ] Message search.

### Phase 8 — Media and Files

- [ ] Image uploads.
- [ ] Document uploads.
- [ ] File validation.
- [ ] Object storage integration.
- [ ] Secure download URLs.

### Phase 9 — Security and Testing

- [ ] API validation.
- [ ] Socket event validation.
- [ ] Authorization checks.
- [ ] Rate limiting.
- [ ] Unit tests.
- [ ] Integration tests.
- [ ] WebSocket tests.
- [ ] Load testing.

### Phase 10 — Production

- [ ] Docker configuration.
- [ ] Production database.
- [ ] Production deployment.
- [ ] HTTPS and WSS.
- [ ] Redis integration.
- [ ] Monitoring.
- [ ] Logging.
- [ ] Backups.
- [ ] Performance optimization.

---

## 📚 20. Learning Resources

Official documentation is the primary reference for development.

| Technology | Documentation                                                                |
| ---------- | ---------------------------------------------------------------------------- |
| Node.js    | [https://nodejs.org/en/docs](https://nodejs.org/en/docs)                     |
| TypeScript | [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/) |
| Fastify    | [https://fastify.dev/docs/latest/](https://fastify.dev/docs/latest/)         |
| Socket.IO  | [https://socket.io/docs/v4/](https://socket.io/docs/v4/)                     |
| PostgreSQL | [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)         |
| Prisma     | [https://www.prisma.io/docs/orm/v7](https://www.prisma.io/docs/orm/v7)       |
| Redis      | [https://redis.io/docs/latest/](https://redis.io/docs/latest/)               |
| Docker     | [https://docs.docker.com/](https://docs.docker.com/)                         |
| React      | [https://react.dev/](https://react.dev/)                                     |
| Vite       | [https://vite.dev/](https://vite.dev/)                                       |

### Recommended Learning Order

1. JavaScript fundamentals.
2. TypeScript fundamentals.
3. Node.js and asynchronous programming.
4. HTTP and REST APIs.
5. PostgreSQL and database relationships.
6. Authentication and authorization.
7. WebSocket fundamentals.
8. Socket.IO rooms and events.
9. Real-time system design.
10. Docker and production deployment.

---

## 🤝 21. Contributing

Contributions are welcome!

To contribute:

1. Fork this repository.
2. Create a new branch.
3. Implement your changes.
4. Add or update tests.
5. Commit your changes.
6. Open a pull request.

### Branch Naming

```text
feature/user-authentication
feature/private-chat
feature/group-chat
feature/message-reactions

fix/socket-reconnection
fix/message-duplication

docs/update-readme
```

### Commit Message Examples

```text
feat: implement user authentication

feat: add private conversations

feat: implement real-time messaging

fix: prevent duplicate messages

fix: handle socket reconnection

docs: update project documentation

test: add websocket integration tests
```

---

## 📄 22. License

This project is intended to be released under the MIT License.

Add a `LICENSE` file containing the MIT License text before publishing or distributing the project under that license.

---

\<p align="center">   \<strong>Real-Time Chat Application\</strong> \</p>

\<p align="center">   Built with Node.js, TypeScript, Socket.IO, and PostgreSQL. \</p>

\<p align="center">
&#x20; \<em>Learn. Build. Test. Scale.\</em>
\</p>
