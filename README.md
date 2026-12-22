# Hi, I'm Krit 👋

**Backend-focused Software Engineer** · Java · Spring Boot · Kafka · MySQL

I build and maintain the **Sales module of a Manufacturing ERP platform** at Tata Consultancy Services, covering the order-to-invoice cycle: purchase orders, inventory, dispatch and invoicing. I spend most of my time on backend logic and database performance.

- 🔨 **Building now:** [SQL Performance Lab](https://github.com/Krit-coder/sql-performance-lab), finding and fixing slow queries on a 14M+ row MySQL dataset
- ✅ **Just finished:** [Flash Sale Order System](https://github.com/Krit-coder/flash-sale-order-system), event-driven microservices that never oversell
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

### 📌 More Projects

| Project | What it shows | Stack | Status |
|---|---|---|---|
| [SQL Performance Lab](https://github.com/Krit-coder/sql-performance-lab) | Slow queries on 14M+ rows, fixed using EXPLAIN, with before/after benchmarks | MySQL 8.4, Java, Docker | 🔨 In progress |
| Rate-Limited URL Shortener | Token-bucket rate limiting, Redis caching, load testing | Spring Boot, Redis, MySQL | 🗓 Planned |
| Leave Planner ([frontend](https://github.com/Krit-coder/leave-planner) · [backend](https://github.com/Krit-coder/leave-planner-backend)) | Full-stack leave planning app | Angular, Spring Boot | ✅ Built |

---

### 🛠 Tech Stack

| | |
|---|---|
| **Backend** | Java (8+, 21) · Spring Boot · Spring Cloud · REST APIs · JPA/Hibernate |
| **Data & messaging** | MySQL (indexing, query tuning, EXPLAIN) · Kafka · Redis · Flyway |
| **Testing** | JUnit 5 · Mockito · Testcontainers · k6 |
| **DevOps & tools** | Docker · GitHub Actions · Git · IntelliJ IDEA |
| **Frontend** | Angular · TypeScript |
