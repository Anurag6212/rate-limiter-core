# Rate Limiter Core

A Redis-backed rate limiter built using **Node.js, TypeScript, and Express**.
This project implements **Fixed Window** and **Sliding Window Counter** algorithms and demonstrates how production systems prevent API abuse while maintaining low latency.

This repository represents **Day 1 of a larger system design journey**, where the system will evolve into a **distributed rate limiter and API gateway** in later stages.

---

# 🚀 Project Goal

The goal of this project is to understand and implement the **core mechanics of rate limiting**, a fundamental technique used in backend systems to:

* Prevent API abuse
* Protect infrastructure from traffic spikes
* Ensure fair usage across users
* Maintain system stability

This project focuses on a **single-node rate limiter** backed by Redis.

---

# 🧠 Implemented Algorithms

## Fixed Window

Limits requests within a fixed time window.

Example:

* Limit: **10 requests per minute**

```
10:00:00 → window start
10:00:30 → requests allowed
10:00:59 → request 10 allowed
10:01:00 → window reset
```

Pros:

* Very simple
* Low memory usage

Cons:

* Can allow burst traffic near window boundaries.

---

## Sliding Window Counter

A more accurate approach that smooths traffic by combining counts from the **current and previous windows**.

Example calculation:

```
total_requests =
(previous_window_count * overlap_ratio)
+ current_window_count
```

Pros:

* Reduces burst spikes
* More accurate rate limiting

Cons:

* Slightly more complex logic.

---

# 🏗️ Architecture

```
Client
   │
   ▼
Express Server
   │
   ▼
RateLimiter Middleware
   │
   ▼
RateLimiter Service
   │
   ▼
Algorithm Layer
(Fixed Window / Sliding Window)
   │
   ▼
Redis Store
   │
   ▼
Redis
```

The rate limiter is implemented as **Express middleware**, ensuring every request passes through the limiter before reaching the controller.

---

# 📂 Project Structure

```
src
│
├── config
│   └── redis.ts
│
├── modules
│   ├── rateLimiter
│   │   ├── algorithms
│   │   │   ├── fixedWindowLimiter.ts
│   │   │   └── slidingWindowCounterLimiter.ts
│   │   │
│   │   ├── store
│   │   │   ├── rateLimitStore.ts
│   │   │   └── redisStore.ts
│   │   │
│   │   ├── rateLimiter.middleware.ts
│   │   ├── rateLimiter.service.ts
│   │   └── rateLimiter.types.ts
│   │
│   └── demo
│       └── demo.controller.ts
│
└── index.ts
```

Key design principles:

* **Modular architecture**
* **Class-based implementation**
* **Algorithm abstraction**
* **Redis-backed storage layer**

This design allows the system to easily evolve into a **distributed rate limiter**.

---

# ⚙️ Setup

## 1️⃣ Install Dependencies

```
pnpm install
```

---

## 2️⃣ Start Redis Using Docker

```
docker compose up -d
```

Verify Redis is running:

```
docker ps
```

---

## 3️⃣ Run the Server

```
pnpm dev
```

Server starts at:

```
http://localhost:3000
```

---

# 🧪 Test the Rate Limiter

Call the demo endpoint:

```
GET /demo
```

Example:

```
http://localhost:3000/demo
```

If the request limit is exceeded, the API returns:

```
HTTP 429 Too Many Requests
```

---

# 🔑 Redis Key Strategy

Rate limiting counters are stored using Redis keys:

```
rate_limit:{identifier}:{window}
```

Example:

```
rate_limit:127.0.0.1:292348
```

This structure allows efficient tracking of request counts per user or IP.

---

# 📚 Concepts Covered

This project explores several important backend concepts:

* API rate limiting
* Redis atomic operations
* Sliding window algorithms
* Express middleware architecture
* Modular backend design

---

# 🔮 Future Improvements (Next Phases)

This project will evolve into a more advanced system:

* Distributed rate limiting
* Token Bucket algorithm
* Redis Lua scripts
* Multiple API instances
* Docker-based infrastructure


* Full API Gateway
* Dynamic configuration
* Circuit breaker
* Observability (Prometheus + Grafana)
* Kubernetes deployment

---

# 🛠️ Tech Stack

* **Node.js**
* **TypeScript**
* **Express**
* **Redis**
* **Docker**
* **pnpm**

---

# 📌 Learning Outcome

By building this project you gain hands-on experience with:

* Designing rate limiting systems
* Using Redis for high-performance counters
* Implementing middleware-based API control
* Structuring scalable backend architectures

---

# 👨‍💻 Author

**Anurag**

Backend Engineer | MERN Stack Developer
Focused on building scalable backend systems and learning distributed system design.

---
