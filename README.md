<div align="center">

# Xcrner Hub

### A modern security toolkit built with **React + FastAPI**

<p align="center">
A centralized platform providing powerful security and networking utilities, including an advanced Password Analyzer and a high-performance Network Port Scanner.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=FFD62E" />
  <img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
</p>

</div>
---
# 🛠 Tech Stack

| Category | Technologies |
|-----------|--------------|
| **Frontend** | React 19 • React Router • Vite • Tailwind CSS • Lucide Icons |
| **Backend** | Python 3.10+ • FastAPI • Uvicorn • Pydantic |
| **Tooling** | pnpm • Node.js • Git |

---
# Installation

## Clone the repository

```bash
git clone https://github.com/purpledocx/xcrner-hub.git
cd xcrner-hub
```
## Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Start the FastAPI server.

```bash
uvicorn main:app --reload
```

The backend will run at:

```
http://127.0.0.1:8000
```

---

## Frontend Setup

Navigate to the frontend.

```bash
cd xcrner-hub
```

Install dependencies.

```bash
pnpm install
```

Start the development server (frontend only).

```bash
pnpm dev
```

Or start frontend and backend together with one command:

```bash
pnpm start
```

Open:

```
http://localhost:5173
```

# Running the Project

| Service | URL |
|---------|------|
| Frontend | http://localhost:5173 |
| Backend | http://127.0.0.1:8000 |
| API Docs | http://127.0.0.1:8000/docs |
---
# Project Structure

```text
xcrner-hub/
│
├── backend/
│   ├── main.py
│   └── requirements.txt
│
├── xcrner-hub/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   └── components/
│   │
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```
---

# API Reference

## POST `/analyze`

Analyze password strength.

### Request

```json
{
  "password": "MySecretPassword123"
}
```

### Response

```json
{
  "strength": "Strong",
  "entropy": "76 bits",
  "progress": 100,
  "color": "#10b981",
  "suggestions": [
    "Great and secure password!"
  ]
}
```

---

## WebSocket `/ws/scan`

Live port scan. The client opens a WebSocket, sends one JSON message with the target and port range, and receives one result per port **as soon as it is checked**, followed by a completion message.

### Client → server

```json
{
  "host": "127.0.0.1",
  "start": 1,
  "end": 1024
}
```

### Server → client (one message per port, in completion order)

```json
{ "port": 8000, "status": "open" }
```

```json
{ "port": 22, "status": "closed" }
```

### Server → client (when done)

```json
{ "status": "completed" }
```

### How it works

- Each port is checked with `asyncio.open_connection` and a 0.5 s timeout.
- An `asyncio.Semaphore(200)` caps the number of simultaneous connections.
- `asyncio.as_completed` streams every result over the WebSocket immediately, so the UI shows live progress.
- Closing the socket from the client (the **Stop Scan** button) ends the scan.

> Only scan hosts you own or have permission to test. CORS is open (`*`) for local development only.

---

# Usage Examples

## Password Analyzer

```javascript
const checkPassword = async () => {
  const response = await fetch("http://127.0.0.1:8000/analyze", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      password: "MySecretPassword123",
    }),
  });

  const data = await response.json();
  console.log(data);
};
```

---

## Port Scanner

```javascript
const ws = new WebSocket("ws://127.0.0.1:8000/ws/scan");

ws.onopen = () => {
  ws.send(JSON.stringify({ host: "127.0.0.1", start: 8000, end: 8010 }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  if (data.status === "completed") {
    ws.close();
    return;
  }
  console.log(`port ${data.port}: ${data.status}`);
};
```

---

# Production Build

Generate an optimized frontend build.

```bash
cd xcrner-hub
pnpm build
```

The production files will be generated inside:

```text
dist/
```

---
<div align="center">
</div>

