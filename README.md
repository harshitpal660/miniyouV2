# MiniYou Studio

A production-style e-commerce platform built with a **microservices architecture** in **Node.js + Express.js**, a **React** storefront, **MySQL**, **Redis/BullMQ**, **Razorpay** payments, and **AWS (S3 + EC2)**, orchestrated locally with **Docker Compose**.

> **Status:** 🚧 In progress — built phase by phase. See the [Roadmap](#roadmap) for what is done.

---

## Table of Contents

- [Architecture](#architecture)
- [Services](#services)
- [Key Request Flows](#key-request-flows)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Ports](#ports)
- [Conventions](#conventions)
- [Security Notes](#security-notes)
- [Design Decisions](#design-decisions)
- [Roadmap](#roadmap)

---

## Architecture

```
                  ┌─────────────────────────────────────────┐
                  │       React Storefront (Vite :5173)     │
                  │   guestCartId in localStorage · JWT     │
                  └──┬───────────────┬───────────────────┬──┘
       (1) REST /api/*        (2) PUT image          (3) Razorpay
                     │      to presigned URL         Checkout popup
                     │               │                   │
                     │               ▼                   ▼
                     │        ┌─────────────┐     ┌─────────────┐
                     │        │   AWS S3    │     │  RAZORPAY   │
                     │        │  (images)   │     │ (external)  │
                     │        └─────────────┘     └──┬───────▲──┘
                     ▼                               │       │
  ┌───────────────────────────────────────┐          │       │
  │ API GATEWAY :8080  (only public port) │◀─────────┘       │
  │  • rate limit (Redis counters)        │ (4) webhook:     │
  │  • verify JWT at the edge             │ raw body, HMAC,  │
  │  • strip client-sent x-user-id        │ no JWT           │
  │  • add x-user-id + x-internal-token   │                  │
  │  • route by path prefix → service     │                  │
  └───────────────────┬───────────────────┘                  │
                      │ Docker network "miniyou-net"         │
                      │ (container name = DNS hostname)      │
   ┌──────────┬───────┴───┬───────────┬────────────┐         │
   ▼          ▼           ▼           ▼            ▼         │
┌───────┐ ┌─────────┐ ┌────────┐ ┌─────────┐ ┌───────────┐   │
│ user  │ │ product │ │  cart  │ │  order  │ │  payment  │───┘
│ :4001 │ │  :4002  │ │ :4003  │ │  :4004  │ │   :4005   │ (5) create
└───┬───┘ └────┬────┘ └───┬────┘ └────┬────┘ └──┬─────┬──┘ Razorpay order
    │          │          │           │         │     │
    │ MySQL    │ MySQL +  │ Redis     │ MySQL   │MySQL│ enqueue
    │          │ Redis    │           │         │     │ "send-email"
    ▼          ▼          ▼           ▼         ▼     ▼
┌───────────────────────────────┐  ┌──────────────────────────────┐
│ MySQL 8.4 (one container)     │  │ Redis (one container)        │
│  user_db     product_db       │  │  product:* cache (TTL)       │
│  order_db    payment_db       │  │  cart:* hashes               │
│  one schema PER service;      │  │  ratelimit:* counters        │
│  no service reads another's   │  │  bull:email:* (BullMQ queue) │
└───────────────────────────────┘  └──────────────┬───────────────┘
                                                  │ worker pulls jobs
                                       ┌──────────▼──────────┐
                                       │ notification-worker │──▶ SMTP/SES
                                       │ (payment code, own  │
                                       │  process/container) │
                                       └─────────────────────┘
```

### Internal service-to-service calls

Internal calls travel over the Docker network (never through the gateway) and must carry the `x-internal-token` header.

| Caller → Callee     | Purpose                                                                 |
|---------------------|-------------------------------------------------------------------------|
| order → cart        | Read the user's cart at checkout; clear it after the order is created   |
| order → product     | Fetch trusted prices; reserve stock with an atomic conditional `UPDATE` |
| payment → order     | Fetch the server-side order amount; mark the order `PAID`               |
| payment → Redis     | Enqueue email jobs for the notification worker (BullMQ)                 |

---

## Services

| Service                 | Port | Data store     | Responsibilities |
|-------------------------|------|----------------|------------------|
| **api-gateway**         | 8080 | Redis (rate limits) | Single entry point, routing via `http-proxy-middleware`, rate limiting, edge JWT verification, forwards identity via `x-user-id` |
| **user-service**        | 4001 | MySQL `user_db` | Registration, `bcrypt` password hashing, login, JWT issuance |
| **product-service**     | 4002 | MySQL `product_db` + Redis | Product CRUD, listing/filtering, S3 presigned upload URLs, cache-aside with TTL and invalidation, stock ownership |
| **cart-service**        | 4003 | Redis | Persistent per-user carts, guest carts keyed by a `localStorage` cart ID, guest → user cart merge on login |
| **order-service**       | 4004 | MySQL `order_db` | Creates orders in `PENDING_PAYMENT`, price snapshots, stock reservation/commit/release, order state machine |
| **payment-service**     | 4005 | MySQL `payment_db` | Razorpay order creation, webhook with raw-body HMAC-SHA256 verification, idempotency, marks orders `PAID`, enqueues emails |
| **notification-worker** | —    | Redis (BullMQ) | Consumes email jobs with retries/backoff; runs from the payment-service image as a separate container |
| **frontend**            | 5173 | localStorage   | React storefront: browsing, guest & logged-in carts, checkout |

---

## Key Request Flows

**Browse products**
`React → Gateway → product-service → Redis (cache hit) | MySQL (cache miss → populate cache with TTL)`

**Guest cart → login merge**
1. The browser generates a `guestCartId` and stores it in `localStorage`.
2. The cart lives in Redis at `cart:guest:{guestCartId}`.
3. On login, cart-service merges it into `cart:user:{userId}` and deletes the guest cart.

**Checkout and payment**
1. `POST /api/orders` → order-service reads the cart, fetches trusted prices, **reserves stock**, and saves the order as `PENDING_PAYMENT`.
2. `POST /api/payments` → payment-service creates a Razorpay order using the **server-side amount**.
3. The browser opens Razorpay Checkout.
4. Razorpay calls `POST /webhooks/razorpay` → signature verified (HMAC-SHA256 over the raw body) → event de-duplicated → order marked `PAID` → reserved stock committed → email job enqueued.
5. Unpaid orders are expired by a delayed job, which releases the reserved stock.

---

## Tech Stack

| Layer            | Technology |
|------------------|------------|
| Runtime          | Node.js 26 LTS (ES Modules) |
| HTTP framework   | Express.js |
| Gateway          | `http-proxy-middleware`, `express-rate-limit` + Redis store |
| Auth             | `jsonwebtoken`, `bcrypt` |
| Databases        | MySQL 8.4 (`mysql2/promise`, raw SQL), Redis |
| Queues           | BullMQ on Redis |
| Validation       | `zod` (request bodies and environment variables) |
| Logging          | `pino` (JSON logs, `x-request-id` propagation) |
| Payments         | Razorpay (test mode) |
| Storage          | AWS S3 (presigned URLs) |
| Frontend         | React + Vite |
| Containers       | Docker, Docker Compose v2 |
| Deployment       | AWS EC2 + GitHub Actions CI/CD |

---

## Repository Structure

```
miniyou-studio/
├── docker-compose.yml          # all containers + network + volumes
├── .env.example                # compose-level variables (real .env is git-ignored)
├── .gitignore
├── README.md
│
├── frontend/                   # React (Vite) storefront
│   ├── src/
│   │   ├── api/                # HTTP client → http://localhost:8080/api
│   │   ├── features/           # catalog/, cart/, auth/, checkout/
│   │   ├── hooks/
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── services/
│   ├── api-gateway/
│   │   ├── src/
│   │   │   ├── config/env.js           # validates env vars at boot (fail fast)
│   │   │   ├── middlewares/            # authenticate, rateLimiter, requestId
│   │   │   ├── routes/proxies.js       # path prefix → downstream service
│   │   │   ├── app.js                  # Express app (no listen → testable)
│   │   │   └── server.js               # listen + graceful shutdown
│   │   ├── Dockerfile
│   │   ├── .dockerignore
│   │   ├── .env.example
│   │   └── package.json
│   │
│   ├── user-service/           # same skeleton as payment-service below
│   ├── product-service/
│   ├── cart-service/
│   ├── order-service/
│   └── payment-service/
│       ├── src/
│       │   ├── config/                 # env.js, db.js, redis.js
│       │   ├── routes/                 # public routes + /internal/* routes
│       │   ├── controllers/            # HTTP in/out only
│       │   ├── services/               # business logic
│       │   ├── repositories/           # all SQL lives here
│       │   ├── middlewares/            # requireInternalToken, errorHandler
│       │   ├── clients/                # HTTP clients for other services
│       │   ├── queues/emailQueue.js    # BullMQ producer
│       │   ├── workers/email.worker.js # BullMQ consumer (own container)
│       │   ├── app.js
│       │   └── server.js
│       ├── sql/001_init.sql
│       ├── Dockerfile
│       ├── .dockerignore
│       ├── .env.example
│       └── package.json
│
├── infra/
│   ├── mysql/init/00-create-dbs-and-users.sql   # schemas + least-privilege users
│   └── scripts/                                  # seed data and helpers
│
└── .github/workflows/deploy.yml                  # CI/CD to EC2
```

Each service has its **own `package.json` and Docker image**, so dependencies and deployments are independent. There is intentionally **no shared code package** between services, to avoid deployment coupling.

---

## Prerequisites

| Tool              | Version            | Check with |
|-------------------|--------------------|------------|
| Node.js           | 26.x LTS (via nvm / nvm-windows / fnm) | `node -v` |
| npm               | bundled with Node  | `npm -v` |
| Docker Desktop    | current stable, Compose v2 | `docker --version` · `docker compose version` |
| Git               | 2.40+              | `git --version` |
| cURL or Postman   | any recent         | `curl --version` |

- MySQL and Redis run **in containers**; no local install is needed.
- Make sure ports **3306, 6379, 8080, 5173** are free (stop any local MySQL/Redis).
- Windows: enable the **WSL 2** backend in Docker Desktop. Allocate at least 4 GB RAM to Docker.

Needed in later phases: a Razorpay **test-mode** account, ngrok or cloudflared (to expose the local webhook), and an AWS account (S3 + EC2).

---

## Getting Started

> These steps grow as phases are completed.

```bash
# 1. Clone
git clone <your-repo-url> miniyou-studio
cd miniyou-studio

# 2. Create local env files from the examples
cp .env.example .env
# (later) cp services/<service>/.env.example services/<service>/.env

# 3. Start the stack (from Phase 1 onwards)
docker compose up --build -d

# 4. Check everything is running
docker compose ps

# 5. Smoke-test the gateway
curl -i http://localhost:8080/health

# Stop everything (add -v to also delete database volumes)
docker compose down
```

Useful commands:

```bash
docker compose logs -f <service>                         # follow one service's logs
docker compose exec mysql mysql -u root -p               # open a MySQL shell
docker compose exec redis redis-cli                      # open a Redis shell
docker compose up --build -d <service>                   # rebuild one service
```

---

## Environment Variables

- `.env.example` files are **committed** and document every variable.
- Real `.env` files are **git-ignored** and must never be committed.
- Each service validates its variables at startup with `zod` and refuses to boot if any are missing.

| Variable                   | Used by                    | Description |
|----------------------------|----------------------------|-------------|
| `NODE_ENV`                 | all                        | `development` / `production` |
| `PORT`                     | all services               | Port the service listens on inside its container |
| `JWT_SECRET`               | gateway, user-service      | Secret used to sign and verify JWTs |
| `JWT_EXPIRES_IN`           | user-service               | Token lifetime, e.g. `15m` |
| `INTERNAL_SERVICE_TOKEN`   | gateway + all services     | Shared secret proving a request came from inside the platform |
| `MYSQL_ROOT_PASSWORD`      | mysql container            | Root password (dev only) |
| `DB_HOST` / `DB_PORT`      | MySQL-backed services      | `mysql` / `3306` (Docker DNS name, not `localhost`) |
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` | MySQL-backed services | Per-service schema and least-privilege user |
| `REDIS_URL`                | gateway, product, cart, payment, worker | e.g. `redis://redis:6379` |
| `USER_SERVICE_URL` etc.    | gateway, order, payment    | e.g. `http://user-service:4001` |
| `AWS_REGION` / `S3_BUCKET` | product-service            | S3 bucket for product images |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | product-service | Local dev only; use an IAM role on EC2 |
| `RAZORPAY_KEY_ID`          | payment-service, frontend  | Public key (safe for the frontend) |
| `RAZORPAY_KEY_SECRET`      | payment-service            | **Secret**, server-side only |
| `RAZORPAY_WEBHOOK_SECRET`  | payment-service            | Secret for verifying webhook signatures |
| `SMTP_*`                   | notification-worker        | Email transport settings |
| `VITE_API_URL`             | frontend                   | `http://localhost:8080/api` |

---

## Ports

| Component           | Container port | Published to host? |
|---------------------|----------------|--------------------|
| api-gateway         | 8080           | ✅ yes (the only public entry point) |
| user-service        | 4001           | ❌ internal only |
| product-service     | 4002           | ❌ internal only |
| cart-service        | 4003           | ❌ internal only |
| order-service       | 4004           | ❌ internal only |
| payment-service     | 4005           | ❌ internal only |
| MySQL               | 3306           | dev only, for inspection |
| Redis               | 6379           | dev only, for inspection |
| frontend (Vite)     | 5173           | ✅ dev server |

Inside Docker, services reach each other by **service name** (e.g. `http://product-service:4002`) via Compose's built-in DNS. `localhost` inside a container refers to that container itself.

---

## Conventions

- **ES Modules** (`"type": "module"`) everywhere.
- **Layering:** `routes → controllers → services → repositories`. Controllers handle HTTP; services hold business rules; repositories hold SQL.
- **Raw SQL** with `mysql2/promise` and parameterised queries (no ORM).
- **Public routes** live under `/api/...`; **internal routes** under `/internal/...` and require `x-internal-token`.
- **Errors** are returned as JSON: `{ "error": { "code": "...", "message": "..." } }`.
- **Logs** are structured JSON via `pino` and carry `x-request-id` across services.
- **Graceful shutdown:** every service handles `SIGTERM` (closes the HTTP server, DB pool, and Redis connection).
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(cart): merge guest cart on login`.

---

## Security Notes

- The gateway **strips any client-supplied `x-user-*` headers** before setting its own, to prevent identity spoofing.
- Downstream services reject requests without a valid `x-internal-token`.
- Order amounts are always computed **server-side**; prices from the client are never trusted.
- The Razorpay webhook is verified with **HMAC-SHA256 over the raw request body**. The gateway does not parse the body before proxying.
- Webhook events are **idempotent**: a unique constraint on the Razorpay event/payment ID prevents double processing.
- Passwords are hashed with `bcrypt`. Each service has its own MySQL user with access only to its own schema.
- Secrets live in `.env` files (local) or a secrets manager / IAM roles (production), never in git.

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| API gateway as single entry point | One place for rate limiting, authentication and routing; services stay off the public network |
| JWT verified at the edge | Services receive a trusted `x-user-id`; authorisation ("can this user do X?") stays in the owning service |
| Database per service (logical schemas) | Clear ownership; no cross-service joins; each schema can later move to its own instance |
| Stock reserved at order creation | Prevents overselling the last unit; committed on `PAID`, released on payment timeout |
| Webhook as source of truth for payment | The frontend callback can be faked or lost; the signed server-to-server webhook cannot |
| Background email via BullMQ | Webhook responses stay fast; emails retry with backoff and survive restarts |
| Cache-aside for products only | Read-heavy, tolerant of brief staleness; carts, stock checks and payments are never served from cache |
| Microservices vs. modular monolith | Built as microservices for learning; a modular monolith with the same boundaries would be simpler for a small team |

---

## Roadmap

- [x] **Phase 0** — Blueprint, folder structure, local tooling
- [ ] **Phase 1** — Docker Compose skeleton: network, MySQL (per-service schemas/users), Redis, hello-world gateway → service
- [ ] **Phase 2** — User/Auth service: registration, bcrypt, login, JWT; gateway edge verification
- [ ] **Phase 3** — Product catalogue: CRUD, filtering, Redis cache-aside, S3 presigned uploads
- [ ] **Phase 4** — Cart service: Redis carts, guest cart + merge on login
- [ ] **Phase 5** — Order service: checkout, price snapshots, stock reservation, order states
- [ ] **Phase 6** — Payment service: Razorpay orders, webhook HMAC verification, idempotency
- [ ] **Phase 7** — Notifications: BullMQ queue + worker, retries, payment-timeout jobs
- [ ] **Phase 8** — React storefront: browsing, carts, checkout with Razorpay
- [ ] **Phase 9** — Hardening: rate limits, timeouts/retries, health checks, logging
- [ ] **Phase 10** — Deployment: Docker images, EC2, GitHub Actions CI/CD

---

## License

MIT (or choose your own).
