# Hi, I'm Krit 👋

**Backend-focused Software Engineer** · Java · Spring Boot · Kafka · MySQL

I build and maintain the **Sales module of a Manufacturing ERP platform** at Tata Consultancy Services, covering the order-to-invoice cycle: purchase orders, inventory, dispatch and invoicing. I spend most of my time on backend logic and database performance.

- 🔨 **Building now:** Rate-Limited URL Shortener, with Redis caching, a token-bucket rate limiter and load tests
- ✅ **Recently finished:** [Flash Sale Order System](https://github.com/Krit-coder/flash-sale-order-system) and [SQL Performance Lab](https://github.com/Krit-coder/sql-performance-lab)
- 🎯 **Open to:** SDE / Java Backend Developer roles
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/krit-raj) · [kritraj.work@gmail.com](mailto:kritraj.work@gmail.com)

---

### ⚡ Featured: [Flash Sale Order System](https://github.com/Krit-coder/flash-sale-order-system)

[![CI](https://github.com/Krit-coder/flash-sale-order-system/actions/workflows/ci.yml/badge.svg)](https://github.com/Krit-coder/flash-sale-order-system/actions/workflows/ci.yml)

Sells limited stock to a sudden crowd of buyers without overselling. Order, inventory and payment services coordinate through a Saga over Kafka, and reserved stock is released when a payment fails.

[![Flash sale demo: 200 buyers, 10 units, 0 oversold](https://raw.githubusercontent.com/Krit-coder/flash-sale-order-system/main/docs/demo.gif)](https://github.com/Krit-coder/flash-sale-order-system)

| Measured with k6 on one laptop | Result |
|---|---|
| 200 concurrent buyers, 10 units | Exactly 10 sold, **0 oversold** |
| End-to-end Saga p95 at 50 orders/s | **16.4 s → 1.04 s** |
| Capacity | About 80 orders/s |

- **The 16× speedup:** my first guess, too few Kafka partitions, was wrong. Measuring showed the outbox publisher was waiting for an ack after every single event, so I batched it.
- **Reliability:** transactional outbox, idempotent consumers, dead-letter topics, rate limiting and a circuit breaker.
- **Testing:** about 70 tests, including Testcontainers runs against real MySQL and Kafka, on every push.

**Stack:** Java 21 · Spring Boot 4 · Spring Cloud · Kafka · MySQL · Redis · Angular · Docker · GitHub Actions

---

### 🗄 Featured: [SQL Performance Lab](https://github.com/Krit-coder/sql-performance-lab)

Ten slow queries on a **14.35M-row** MySQL 8.4 database, each diagnosed with `EXPLAIN ANALYZE` and fixed with indexes or query rewrites. Every result is measured before and after.

[![Before vs after for all 10 queries](https://raw.githubusercontent.com/Krit-coder/sql-performance-lab/main/benchmarks/results-chart.png)](https://github.com/Krit-coder/sql-performance-lab)

| Highlight | Result |
|---|---|
| Order details page (full scan of 8.4M rows) | **1,480 ms → 0.024 ms** |
| Customer order history (composite index) | **364 ms → 0.065 ms** |
| Admin list, page 50,001 (keyset pagination) | **1,111 ms → 0.50 ms** |
| Indexes needed for all 10 queries | **4** |
| JPA "My Orders" page (N+1 fixed) | **77 → 1 SQL query** |

- **Found in the plans:** functions like `YEAR()` and `LOWER()` and a hidden type conversion each stopped MySQL from using an index. Fixing them needed a rewrite, not a new index.
- **Honest about limits:** one query has no index fix, and the indexes made two other plans slower. Both are measured and explained, along with the extra storage and insert time the indexes cost.

**Stack:** MySQL 8.4 · Java 21 · Spring Boot · Hibernate · JUnit 5 · Docker

---

### 📌 More Projects

| Project | What it shows | Stack | Status |
|---|---|---|---|
| Leave Planner ([frontend](https://github.com/Krit-coder/leave-planner) · [backend](https://github.com/Krit-coder/leave-planner-backend)) | A shared team calendar showing who's off: drag-to-add leave, clash warnings, and edit rights by role | Angular 22 (signals) · Spring Boot 4.1 · MySQL · Flyway · Testcontainers | ✅ Built · redeploy pending |
| Rate-Limited URL Shortener | Token-bucket rate limiting, Redis caching, load testing | Spring Boot, Redis, MySQL | 🔨 In progress |

---

### 🛠 Tech Stack

| | |
|---|---|
| **Backend** | Java (8+, 21) · Spring Boot · Spring Cloud · Spring Security (JWT) · REST APIs · JPA/Hibernate |
| **Data & messaging** | MySQL (indexing, query tuning, EXPLAIN ANALYZE) · Kafka · Redis · Flyway |
| **Testing** | JUnit 5 · Mockito · Testcontainers · k6 · Vitest |
| **DevOps & tools** | Docker · GitHub Actions · Git · IntelliJ IDEA |
| **Frontend** | Angular (signals, standalone components) · TypeScript |
