<!-- TODO before pushing: replace YOUR_LINKEDIN_ID, YOUR_LEETCODE_ID and SEATLOCK_DEMO_URL below -->

<h1 align="center">Hi, I'm Prajjwal Pathak 👋</h1>
<h3 align="center">Backend Engineer · Java & Spring Boot · Distributed Systems</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_ID"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:prajjwalpathak1105@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/YOUR_LEETCODE_ID"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

---

### 🧑‍💻 About me

- 🎓 **M.Tech, Software Engineering** at **Delhi Technological University** (2025 – 2027) · B.Tech CSE, Manipal University Jaipur
- ⚙️ I build **backend systems that stay correct under load**: concurrency, caching, payments, real-time updates
- 🔭 Currently building **[SeatLock](https://github.com/prajjwalpathak/SeatLock)**, a flash-sale ticket booking platform that never double-sells a seat
- 💼 Previously **Backend Developer Intern** at **Celebal Technologies** (Node.js, Express, MS SQL Server)
- 🏆 **GATE 2025 (CS)** qualified, AIR 6450 · **700+ problems** solved across LeetCode, Codeforces and CodeChef
- 🎯 Looking for **SDE / Backend internship** opportunities

---

### 🚀 Featured projects

#### 🎟️ [SeatLock](https://github.com/prajjwalpathak/SeatLock): Flash-sale ticket booking platform · [Live demo](SEATLOCK_DEMO_URL)
`Java` `Spring Boot` `PostgreSQL` `Redis` `WebSocket` `React` `Docker`

- **0 double-sold seats** across 200-user concurrent races and k6 load tests (500 users fighting for 10 seats), using atomic multi-seat holds with Redis Lua scripts and a PostgreSQL partial unique index
- **Exactly-once payments** with Razorpay (test mode): signature-verified callbacks, deduplicated HMAC webhooks, row-level locks, and refunds through a transactional outbox
- **Horizontally scaled** to 2 instances behind Nginx, with live seat maps over WebSocket (STOMP) and Redis Pub/Sub. Zero failed requests across rolling deploys (2,198/2,198)
- **Measured, not guessed:** Redis holds vs optimistic locking gave +44% throughput and −39% p99 latency; a partial index cut a hot query from 34.5 ms to 0.14 ms at 205K rows; JDK 25 AOT cache cut startup by 29%
- GenAI seat finder with Spring AI + RAG (pgvector) behind circuit breakers and rate limits · CI/CD on GitHub Actions · Prometheus/Grafana · **642 tests** (JUnit, Testcontainers)

#### ⚡ [Redis-Lite](https://github.com/prajjwalpathak/Redis-Lite): In-memory key-value store
`C++17` `Multithreading` `Data Structures`

- Thread-safe store with `SET`, `GET`, `DEL`, key expiry (TTL) and configurable **LRU / LFU eviction**
- O(1) average lookups and eviction using hash maps and linked lists; mutex-protected shared state with lock-contention analysis
- ~150K mixed operations at **~12K ops/sec**; memory-safe, verified with Valgrind and GDB under stress tests

#### 👥 [Employee Management System](https://github.com/prajjwalpathak/Employee-Management-System): Built during my internship
`Node.js` `Express` `React` `MS SQL Server` `Socket.io`

- 6 modules (profiles, attendance, timesheets, projects, skills, requests) on REST APIs with Sequelize and stored procedures
- bcrypt + JWT in HTTP-only cookies, middleware RBAC for 3 roles, real-time notifications over Socket.io

---

### 🛠️ Tech stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
</p>

**Backend**
<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
</p>

**Databases & AI**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/MS_SQL_Server-CC2927?style=flat-square"/>
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_AI_+_RAG-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
</p>

**DevOps & Cloud**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square"/>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/>
</p>

**Frontend & Testing**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white"/>
  <img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white"/>
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white"/>
</p>

---

### 📊 GitHub stats

<p align="center">
  <img height="170" src="./profile-summary-card-output/github_dark/3-stats.svg" alt="GitHub stats"/>
  <img height="170" src="./profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Most used languages"/>
</p>

<p align="center">
  <img src="./profile-summary-card-output/github_dark/0-profile-details.svg" alt="Contribution details"/>
</p>
