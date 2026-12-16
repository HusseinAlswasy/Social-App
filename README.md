<div align="center">

# 💬 Social App API

**A secure, real-time social media backend built with Node.js, Express, TypeScript and MongoDB.**

<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white"/>
<img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase_FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=black"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>

</div>

---

## 📌 Overview

Social App is the backend for a social platform: users can sign up, publish posts with media, comment and reply, like posts, chat in real time and receive push notifications.

### ✨ Highlights

| Area | What's inside |
| --- | --- |
| 🔐 **Auth** | Sign up with email OTP (hashed and stored in Redis with a TTL and a max-attempts key), sign in with **access + refresh JWTs** |
| 🛡️ **Security** | bcrypt hashing, **AES-256-CBC** encryption for sensitive fields, Helmet, CORS, **rate limiting** (100 req / 15 min), role enum + authorization middleware |
| 📝 **Posts & comments** | Create / update posts with attachments, like / unlike, comments and **nested replies** |
| ⚡ **Real-time chat** | **Socket.io** gateway with JWT handshake auth, per-user rooms, message ack callbacks, socket IDs tracked in Redis |
| 🔔 **Push notifications** | **Firebase Cloud Messaging**; signing in from a new device alerts the user's other devices |
| ☁️ **File storage** | **AWS S3** uploads (multer), **pre-signed upload and download URLs**, list and delete files or folders |
| 🧬 **GraphQL** | `/graphql` endpoint (graphql-http) with `getUser` / `getUsers` queries behind authentication |
| ✅ **Validation** | **Zod** schemas through a reusable validation middleware for REST and GraphQL |
| 📧 **Email** | Nodemailer with HTML templates, triggered through a Node `EventEmitter` |

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Mobile / Web client] -->|REST| E[Express<br/>Helmet · CORS · Rate limit]
    C -->|GraphQL| E
    C <-->|WebSocket| IO[Socket.io gateway]
    E --> MW[Auth · Authorization · Zod validation]
    MW --> CT[Controllers]
    CT --> S[Services]
    IO --> S
    S --> R[Repositories]
    R --> DB[(MongoDB)]
    S --> RD[(Redis<br/>OTP · sockets · FCM tokens)]
    S --> S3[(AWS S3)]
    S --> FCM[Firebase FCM]
    S --> EV[EventEmitter → Email]
```

## 📁 Project Structure

```text
src/
├── index.ts / app.bootstrap.ts   # Express app, middleware, routes, Socket.io init
├── config/                       # env loading per NODE_ENV (.env.development / .env.production)
├── DB/                           # MongoDB connection
├── models/                       # User, Post, Comment, Chat schemas
│   └── repositories/             # BaseRepository + one repository per model
├── modules/
│   ├── auth/                     # sign up, sign in, file routes
│   ├── users/                    # user service + GraphQL types and fields
│   ├── post/                     # posts, likes
│   ├── comment/                  # comments and replies
│   ├── chat/                     # chat REST routes, service, socket events
│   ├── gateway/                  # Socket.io server, auth handshake, events
│   └── notification/             # push notification route
├── service/                      # Redis, S3, FCM notifications, email
├── events/                       # EventEmitter listeners (email)
├── graphql/                      # root GraphQL schema
└── common/
    ├── middleware/               # authentication, authorization, validation, multer, global error handler
    ├── security/                 # hash + encrypt helpers
    ├── token/                    # JWT service
    └── utils/                    # success response, email templates, shared Zod rules
```

## 🔌 API Reference

### REST

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| GET | `/` | Public | Health check |
| POST | `/users/signUp` | Public | Register and send email OTP |
| POST | `/users/signIn` | Public | Log in, returns `access_token` + `refresh_token` (optional `FCMToken`) |
| POST | `/users/upload` | | Upload attachments to S3 |
| POST | `/users/upload/pre-signed-url` | | Create a pre-signed upload URL |
| GET | `/users/upload/get/pre-signed-url/*path` | | Create a pre-signed download URL |
| GET | `/users/getFile/*path` | | Stream a file from S3 |
| GET | `/users/getAllFiles` | | List stored files |
| DELETE | `/users/deleteFiles` | | Delete several files |
| DELETE | `/users/deleteFolder` | | Delete a folder |
| POST | `/posts/createPost` | 🔒 | Create a post with attachments |
| GET | `/posts/getPosts` | 🔒 | List posts |
| PATCH | `/posts/updatePost/:id` | 🔒 | Update a post |
| PATCH | `/posts/like_unlike/:id` | 🔒 | Like or unlike a post |
| POST | `/posts/:postId/comments` | 🔒 | Comment on a post |
| POST | `/posts/:postId/comments/:commentId/replay` | 🔒 | Reply to a comment |
| GET | `/chat/users` | 🔒 | List chat contacts |
| GET | `/chat/:userId` | 🔒 | Get the conversation with a user |
| POST | `/users/notifications/send` | | Send a push notification |

🔒 = requires `Authorization: Bearer <access_token>`

### GraphQL

```graphql
# POST /graphql  (requires Authorization header)
query {
  getUser(id: "<userId>") { id name fName lName gender age }
  getUsers { id name }
}
```

### Socket.io

Connect with the access token in the handshake:

```js
import { io } from "socket.io-client";

const socket = io("http://localhost:3001", {
  auth: { authorization: `Bearer ${accessToken}` },
});

socket.emit("sendMessage", { recipientId, message: "Hello 👋" }, (res) => {
  console.log(res.ok ? "delivered" : res.message);
});

socket.on("newMessage", ({ peerId, message }) => {
  console.log(`New message from ${peerId}`, message);
});
```

| Event | Direction | Payload |
| --- | --- | --- |
| `sendMessage` | client → server | `{ recipientId, message }` + ack callback |
| `newMessage` | server → client | `{ peerId, message }` |

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- MongoDB
- Redis
- An AWS S3 bucket and a Firebase project (for uploads and push notifications)

### Setup

```bash
git clone https://github.com/HusseinAlswasy/Social-App.git
cd Social-App
npm install
```

Create `.env.development` (or `.env.production`) in the project root:

```env
PORT=3001
DB_URL=mongodb://localhost:27017/social-app
REDIS_URL=redis://localhost:6379

JWT_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
ENCRYPTION_KEY=32_character_secret_key_here!!!!

EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

AWS_ACCESS_KEY=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=...
AWS_BUCKET_NAME=...

# one of these two
FIREBASE_SERVICE_ACCOUNT_PATH=./serviceAccountKey.json
# FIREBASE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
```

### Run

```bash
npm run start:dev     # TypeScript watch + nodemon (NODE_ENV=development)
npm run start:prod    # NODE_ENV=production
```

### Docker

```bash
npx tsc                          # build to dist/
docker build -t social-app .
docker run -p 3000:3000 --env-file .env.production -e PORT=3000 social-app
```

### Postman

The repository is linked to a Postman workspace (`.postman/` and `postman/`), so the requests can be opened and run from Postman directly.

## 🗺️ Roadmap

- [ ] Protect file and notification routes with authentication
- [ ] Apply role-based authorization to admin routes
- [ ] Refresh-token rotation endpoint
- [ ] Extend GraphQL with posts and mutations
- [ ] Automated tests and CI

## 👤 Author

**Hussein Alswasy**, Backend Engineer (Node.js)
[GitHub](https://github.com/HusseinAlswasy) · [LinkedIn](https://www.linkedin.com/in/hussein-alswasy-8985b8208/)
