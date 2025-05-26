## Table of Contents
1. [Overview](#overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Environment Variables](#environment-variables)
5. [Application Entry (`app.js`)](#application-entry-appjs)
6. [Authentication & Authorization](#authentication--authorization)
7. [GraphQL API](#graphql-api)
8. [WebSocket API](#websocket-api)
9. [Data Models](#data-models)
10. [Command‑Line Utilities & Scripts](#command-line-utilities--scripts)
11. [Business Rules & Validators](#business-rules--validators)
12. [Running Locally](#running-locally)
13. [Error Handling](#error-handling)
14. [Security Considerations](#security-considerations)
15. [Deployment Notes](#deployment-notes)
16. [Testing Strategy](#testing-strategy)
17. [Future Improvements](#future-improvements)
18. [Appendix A – Full GraphQL Schema](#appendix-a--full-graphql-schema)

---

## Overview
This backend is a **GraphQL + WebSocket** service that powers a student–project management platform.  
Key capabilities include:

* JWT‑secured GraphQL API for CRUD operations on **Users**, **Projects** and **Tasks**  
* **Role‑based access control** (Admin vs Student) enforced in resolvers & Mongoose validators  
* Real‑time **1‑to‑1 messaging** implemented with Socket.IO and persisted in MongoDB  
* A data‑seeding script that imports users, projects and tasks from a plain‑text file with secure password hashing  

> Default listening port: **`5000`**

---

## Technology Stack
| Layer            | Technology | Notes |
|------------------|------------|-------|
| Runtime          | Node.js (v18+) | CommonJS modules |
| Web framework    | **Express** | Serves `/graphql` endpoint |
| API              | **GraphQL** via `express-graphql` | GraphiQL enabled in dev |
| Database         | **MongoDB Atlas** | Connected with **Mongoose** |
| AuthN / AuthZ    | **JWT** (`jsonwebtoken`) | Payload `{ userId, role }` |
| Realtime         | **Socket.IO** | CORS wildcard (dev) |
| Password hashing | **bcryptjs** (12 rounds) | |
| Config           | **dotenv** | `.env` file at project root |

---

## Project Structure
```text
.
├─ GraphQL/
│  ├─ Resolvers/
│  │  ├─ auth.js
│  │  ├─ projects.js
│  │  ├─ tasks.js
│  │  └─ RootValue.js
│  └─ Schema/
│     └─ SchemaQL.js
├─ helpers/
│  ├─ ChatTester.js      # CLI chat client
│  └─ importData.js      # One‑shot DB seeder
├─ middleware/
│  └─ isAuth.js
├─ models/
│  ├─ message.js
│  ├─ project.js
│  ├─ task.js
│  └─ user.js
├─ socket.js             # Socket.IO bootstrapper
├─ app.js                # Main entry point
└─ package.json
```

---

## Environment Variables
| Variable            | Description                                  | Example |
|---------------------|----------------------------------------------|---------|
| `MONGO_USER`        | MongoDB Atlas DB user                        | `apiuser` |
| `MONGO_PASSWORD`    | Password for `MONGO_USER`                    | `s3cretpwd` |
| `MONGO_DB`          | Target database name                         | `studenthub` |
| `MONGO_URI` (opt)   | Full override connection string              | `mongodb+srv://...` |
| `JWT_SECRET`        | Symmetric signing key for JWT                | `super‑long‑random‑string` |
| `TOKEN_EXPIRES`     | JWT lifetime (GraphQL & WS)                  | `1d` |
| `PORT` (opt)        | Override default 5000                        | `8080` |

---

## Application Entry (`app.js`)
Steps executed at startup:

1. **Load environment** via `dotenv`.
2. **Instantiate** Express app and attach `bodyParser.json()`.
3. **Attach** `isAuth` middleware to inject `req.isAuth`, `req.userId`, `req.role`.
4. **Mount** GraphQL endpoint (`/graphql`) with schema & resolvers – GraphiQL enabled.
5. **Connect** to MongoDB with Mongoose; only start HTTP server after successful connection.
6. **Bootstrap** Socket.IO via `socketInit(server)`.

---

## Authentication & Authorization
### JWT Flow
```
login → jwt.sign({ userId, role }, JWT_SECRET, { expiresIn })
        ↓
Client stores token (Authorization: Bearer …)
        ↓
GraphQL: isAuth middleware verifies token each request
WebSocket: socket.handshake.auth.token verified in io.use()
```
* **Roles**  
  * `admin` – unrestricted access  
  * `student` – restricted to own data, allowed to chat *only* with admins  

---

## GraphQL API
### Core Queries
| Name        | Auth Required | Description |
|-------------|---------------|-------------|
| `projects`  | ✅ | Admin ⇒ all projects, Student ⇒ their projects |
| `tasks`     | ✅ | Admin ⇒ all tasks, Student ⇒ tasks assigned to them |
| `students`  | ✅ (admin) | List all students |
| `me`        | ⚠️ *Declared but resolver missing* | Should return current user |

### Core Mutations
| Name | Guard | Purpose |
|------|-------|---------|
| `login` | Public | Returns `AuthData` (token, role) |
| `createProject` | Admin | Make new project (with student IDs) |
| `deleteProject` | Admin | Removes project + cascade delete tasks |
| `createTask` | Admin | Adds a task |
| `updateTaskStatus` | Admin or owner student | Change status |
| `createUser` | Public | Register admin or student |

*All resolvers live under `GraphQL/Resolvers/*` and are merged by `RootValue.js`.*

---

## WebSocket API
| Event           | Direction | Params                          | Effect |
|-----------------|-----------|---------------------------------|--------|
| `send-message`  | Client→Srv| `{ toUserId, text }`            | Saves message & emits `new-message` to both users |
| `new-message`   | Srv→Clnt  | `Message` doc (populated)       | Real‑time delivery |
| `fetch-history` | Client→Srv| `{ withUserId }`                | Requests chat history |
| `chat-history`  | Srv→Clnt  | `[Message]` chronologically sorted | Returns history |

Guards inside `socket.js` block unauthorised cross‑role messaging.

---

## Data Models
<details>
<summary>Click to expand</summary>

### User
```js
username     : String  // unique
password     : String  // bcrypt hash
role         : 'admin' | 'student'
universityID : String  // required if role == 'student'
```

### Project
```js
title, description, category,
startDate, endDate,
students : [ref User]   // must be student role
status   : String
```

### Task
```js
name, description,
status : 'In Progress' | 'Completed' | 'Cancelled' | 'Pending' | 'On Hold',
dueDate : String,
assignedStudent : ref User  // role == student
project : ref Project
```

### Message
```js
from, to : ref User
text     : String
timestamps: createdAt, updatedAt
```
</details>

---

## Command‑Line Utilities & Scripts
* **`helpers/importData.js`**  
  * Drops existing collections  
  * Reads `TestingData.txt`, hashes passwords (12 rounds)  
  * Creates users, projects, tasks in bulk  
  * Auto‑generates synthetic `universityID` for students lacking one  
  * `npm run import-data` suggested script alias

* **`helpers/ChatTester.js`**  
  * Simple REPL to test Socket.IO chat  
  * Usage example  
    ```bash
    node helpers/ChatTester.js <jwt-from-login> <peerUserId>
    ```

---

## Business Rules & Validators
| Rule | Enforced In | Behaviour |
|------|-------------|-----------|
| Only students can be added to `Project.students` | `models/project.js` custom validator | Throws validation error |
| Only students can be assigned to a Task | `models/task.js` validator | Ditto |
| Student ↔ Student messaging disallowed | `socket.js` | Rejects attempt silently |
| Resolver guards | `projects.js`, `tasks.js` | Role checks protect queries & mutations |

---

## Running Locally
```bash
# 1. Install
npm install

# 2. Prepare .env
cp .env.example .env
#   Fill MONGO_USER, MONGO_PASSWORD, MONGO_DB, JWT_SECRET

# 3. Start dev server
node app.js
# -> http://localhost:5000/graphql

# 4. Seed sample data (optional)
node helpers/importData.js
```

### Quick GraphQL Login
```graphql
mutation {
  login(username:"admin1", password:"pass123") {
    token role
  }
}
```

---

## Error Handling
* **GraphQL** – Errors propagate as per standard spec; message surfaced in `errors[0].message`.  
* **WS Auth** – Invalid or missing token triggers `connect_error` on client side.  
* **Mongoose Validation** – Rejected with detailed error stack, visible in GraphQL response.

---

## Security Considerations
| Area | Current | Recommendation |
|------|---------|----------------|
| Passwords | bcrypt (12 salt rounds) | Increase to 14+ in production |
| JWT | HS256, 1‑day expiry | Implement refresh + revocation |
| CORS | `*` on Socket.IO | Restrict origins |
| Rate‑limiting | None | Add `express-rate-limit` |
| Helmet | Not used | `helmet()` for common headers |
| Logging | Console only | Integrate `winston` or `pino` |

---

## Deployment Notes
* Use **PM2** or **Docker** to run Node process with auto‑restart.
* Environment secrets via CI/CD variables (GitHub Actions, Render, Heroku, etc.).
* Enable **MongoDB Atlas Network Access** to deployed host IPs.
* Prefer HTTPS + WSS behind Nginx or cloud load balancer.

---

## Testing Strategy
| Level | Tooling | Notes |
|-------|---------|-------|
| Unit  | `jest`, `supertest` | Mock Mongoose with `mongodb-memory-server` |
| Integration | Start real MongoDB test container | Verify resolver auth logic |
| WS tests | `socket.io-client` in Jest | Test message flow & guards |
| Linting | `eslint` | Add CI gate |

---

## Future Improvements
1. **Refresh token & password reset flow**  
2. **Pagination & Filtering** for `projects` / `tasks` queries  
3. **Subscription**‑based GraphQL for real‑time updates (alt to WS)  
4. **Automated E2E tests** with Playwright  
5. **Swagger / GraphQL Docs** auto‑generation  
6. **Metrics & Monitoring** – Prometheus / Grafana exports  

---

## Appendix A – Full GraphQL Schema
```graphql
${require('fs').readFileSync('GraphQL/Schema/SchemaQL.js', 'utf8')}
```
