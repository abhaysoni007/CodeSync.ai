# CodeSync.ai

> **A real-time collaborative browser IDE with CRDT synchronization, live terminal streaming, AI-assisted coding, and WebRTC collaboration.**

[![CodeQL](https://github.com/abhaysoni007/CodeSync.ai/actions/workflows/codeql.yml/badge.svg)](https://github.com/abhaysoni007/CodeSync.ai/actions/workflows/codeql.yml)
[![CI](https://github.com/abhaysoni007/CodeSync.ai/actions/workflows/ci.yml/badge.svg)](https://github.com/abhaysoni007/CodeSync.ai/actions/workflows/ci.yml)

---

## Overview

**CodeSync.ai** is a full-stack collaborative development environment inspired by VS Code. It brings together a Monaco-based multi-file code editor, CRDT-backed real-time collaboration (`Yjs`), an integrated `xterm.js` terminal, AI-assisted coding (`@google/generative-ai`), and real-time voice/video collaboration (`LiveKit` / WebRTC) inside a single workspace.

---

## Architecture

```text
┌──────────────────────────────────────────────────────────┐
│                  Frontend (React + Vite)                 │
│  Monaco Editor • xterm.js • Zustand • LiveKit Client     │
└───────────────────────────┬──────────────────────────────┘
                            │ HTTP / WebSockets (Socket.IO)
                            ▼
┌──────────────────────────────────────────────────────────┐
│                Backend (Node.js + Express)               │
│  REST API • Socket.IO Relay • Yjs CRDT • node-pty • AI   │
└───────────────┬───────────────────────────┬──────────────┘
                │                           │
                ▼                           ▼
       ┌─────────────────┐         ┌─────────────────┐
       │ MongoDB         │         │ Gemini AI /     │
       │ (Mongoose)      │         │ LiveKit SFU     │
       └─────────────────┘         └─────────────────┘
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, Tailwind CSS, Radix UI, Zustand, Monaco Editor (`@monaco-editor/react`), `xterm.js`, Socket.IO Client |
| **Backend** | Node.js (ESM), Express 4, Socket.IO 4, Yjs (`yjs`, `y-protocols`, `lib0`), `node-pty`, JWT + `bcrypt`, Helmet, Express Rate Limit |
| **Database** | MongoDB + Mongoose 7 |
| **AI & Media** | Google Generative AI (`@google/generative-ai`), LiveKit (`livekit-server-sdk`, `livekit-client`) |
| **Testing & QA** | Vitest, Playwright, ESLint, Prettier |

---

## Repository Structure

```text
CodeSync.ai/
├── .github/workflows/          # Root CI & CodeQL workflows
├── docs/                       # Project documentation
├── v2/                         # Architecture checklists, test plans, audit specs
└── New Project/
    ├── backend/                # Express + Socket.IO + Yjs + node-pty server
    │   ├── config/
    │   ├── controllers/
    │   ├── middleware/
    │   ├── models/
    │   ├── routes/
    │   ├── services/
    │   └── test/
    └── frontend-new/           # React + Vite + Monaco + xterm.js client
        ├── src/
        ├── tests/
        └── e2e/
```

---

## Local Development

### Prerequisites

- Node.js 20+
- npm 9+
- MongoDB (local or Atlas)

### 1. Backend Setup

```bash
cd "New Project/backend"
npm install
cp .env.example .env
# Update MONGODB_URI, JWT_SECRET, and optional AI/LiveKit keys in .env
npm run dev
```

### 2. Frontend Setup

```bash
cd "New Project/frontend-new"
npm install
cp .env.example .env
npm run dev
```

---

## Testing & Quality Checks

### Backend

```bash
cd "New Project/backend"
npm run lint
npm test
```

### Frontend

```bash
cd "New Project/frontend-new"
npm run lint
npm test
npm run build
```

### End-to-End (Playwright)

```bash
cd "New Project/frontend-new"
npm run test:e2e
```

---

## License

ISC
