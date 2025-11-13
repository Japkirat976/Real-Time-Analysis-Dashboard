# Real-Time Analytics Dashboard

A full-stack real-time event analytics system built with **React**, **Node.js**, **WebSockets**, and **MongoDB**, designed to ingest user interaction events, compute rolling aggregates, and update dashboards in real time.

This project provides a production-grade architecture featuring real-time streaming, resilient aggregation windows, fault tolerance, data persistence, and a fully interactive dashboard UI.

---

## 🚀 Features

### 🔄 **1. Real-Time Event Streaming**

* React client streams lightweight events to the backend.
* Events include: timestamp, userId/sessionId, route, action, and metadata.
* WebSocket is the primary transport with automatic reconnect.
* REST fallback ensures events are never dropped.

### 📊 **2. Real-Time Dashboard (React + Chart.js)**

* Live charts showing:

  * Active users
  * Events per second
  * Top routes
  * Error rates
  * System performance metrics
* Smooth animations & fast updates.
* Built with **Chart.js**, supports tooltips, zoom/pan, and historical ranges.

### 🧮 **3. Rolling Aggregates (1s / 5s / 60s windows)**

* Server computes rolling statistics in real time:

  * Count of events
  * Unique sessions/users
  * Event rate (events/sec)
* Uses delta emissions to reduce bandwidth.
* Fully idempotent event processing.

### 🧵 **4. Backpressure & Rate Limiting**

* Maximum message size enforced.
* Noisy clients are rate-limited.
* Aggregates batch and coalesce before broadcast.
* Keeps system stable under bursty traffic.

### 🛡️ **5. Security**

* JWT authentication on all WebSocket and REST endpoints.
* CORS & origin checks.
* Strict JSON schema validation.
* Payload sanitization.

### 💾 **6. MongoDB Persistence**

* Raw events stored with optional TTL.
* Materialized aggregate collections for quick reads.
* Background compaction jobs preserve storage.
* Clean schema for both raw events and aggregate windows.

### 📡 **7. Real-Time Broadcast Engine**

* Topic/room-based channel separation.
* Efficient fan-out to multiple dashboards.
* Replays missing data after reconnect.
* Exponential-backoff reconnection.

### 🧩 **8. Accuracy & Ordering Guarantees**

* Event IDs ensure idempotency.
* Session-level ordering preserved.
* Clock-skew mitigation.

### 🧪 **9. Testing & Observability**

* Includes synthetic load generator.
* Measures:

  * Ingest rate
  * Processing latency
  * Drop count
* Structured logs with correlation IDs.
* Health & readiness endpoints.

### 🐳 **10. DevOps / Deployment Ready**

* Dockerized architecture.
* Environment-variable based config.
* Start, stop, and manage dev environment using `manage.sh` script.
* Works locally and on cloud deployments.

---

## 🏗️ Architecture Overview

### **Frontend (React + Vite)**

* Event generator (demo mode)
* Interactive real-time dashboard
* WebSocket client with automatic reconnect

### **Backend (Node.js + Express + WebSocket)**

* Event ingestion API
* Real-time broadcast server
* Aggregation engine (rolling windows)
* MongoDB connector
* Token validation middleware

### **Database (MongoDB)**

* Raw events collection
* Aggregates collection
* TTL indexes
* Optimized for time-series workloads

### **Docker**

* MongoDB container
* Backend container (optional)
* Frontend container (optional)
* Local development powered by custom `manage.sh` script

---

## 🛠️ Getting Started

### Prerequisites

* Node.js (v18+)
* npm
* Docker
* Linux/macOS environment recommended

---

## 🐳 Running With Mongo in Docker + Local Dev

### **Start everything:**

```bash
./manage.sh start
```

### **Stop everything:**

```bash
./manage.sh stop
```

### **Status & logs:**

```bash
./manage.sh status
./manage.sh logs
```

---

## 📂 Folder Structure

```
realtime_dashboard_analysis/
├── .pids/
├── backend/
│ ├── node_modules/
│ ├── scripts/
│ │ ├── auto_traffic.js
│ │ ├── load_generator.js
│ │ └── setup_indexes.js
│ ├── src/
│ ├── Dockerfile
│ ├── package.json
│ └── package-lock.json
├── dev-logs/
├── frontend/
│ ├── node_modules/
│ ├── src/
│ ├── Dockerfile
│ ├── index.html
│ ├── package.json
│ ├── package-lock.json
│ └── vite.config.js
├── db_setup.js
├── docker-compose.yml
├── docker.override.yml
├── manage.sh
├── Makefile
├── package.json
├── package-lock.json
└── README.md
```

---

## 🔐 Environment Variables

### **Backend**

```
PORT=3000
MONGODB_URI=mongodb://localhost:27018/analytics
JWT_SECRET=your-super-secret-jwt-key
FRONTEND_URL=http://localhost:5173
```

### **Frontend**

```
VITE_BACKEND_URL=http://localhost:3000
```

---

## 🧪 Load Testing

Run the synthetic load generator to simulate hundreds of clients sending events.
(If available in `/scripts`)

```bash
npm run load-test
```

---


Japkirat (Your GitHub username)

Feel free to open issues, fork, or contribute!
