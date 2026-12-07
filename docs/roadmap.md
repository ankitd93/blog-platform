# Roadmap

A fresh rebuild of my first blog API, now full-stack (API + web UI), then step by step into a distributed system. Basic → advanced. Within each phase: learn the concept first, then build it.

Status: ⬜ not started · 🟡 in progress · ✅ done

| # | Phase | Status |
|---|---|---|
| 0 | Fresh start | 🟡 |
| 1 | Core blog API, built right | ⬜ |
| 1.5 | Web UI (frontend) | ⬜ |
| 2 | Containers (Docker) | ⬜ |
| 3 | Cloud (AWS) | ⬜ |
| 3.5 | CI/CD (GitHub Actions) | ⬜ |
| 4 | Scaling (system design) | ⬜ |
| 5 | Events (Kafka) | ⬜ |
| 6 | Orchestration (Kubernetes) | ⬜ |

---

## Phase 0 — Fresh start
**Goal:** a clean, empty-but-working project on the latest stack, safely on GitHub.
- [x] Decide the stack (ADRs 004–007): Java 25 (Temurin), Spring Boot 4.x latest stable, PostgreSQL, Maven
- [x] Install JDK 25 and point `JAVA_HOME` to it
- [x] Create the `blog-platform` repository and folder structure
- [x] Git for Windows installed, `git init`
- [ ] Generate `blog-api` from start.spring.io with only the dependencies we need now
- [x] `.gitignore` and `.gitattributes` from the very first commit
- [ ] Environment-based config in `blog-api` from its first commit
- [x] README: what the project is, plus the story of v1
- [x] First commit and push to GitHub

**Concepts:** Git history is permanent · twelve-factor config · choosing dependencies deliberately

## Phase 1 — Core blog API, built right
**Goal:** the v1 features, rebuilt the way I'd explain them in an interview.

**Design first** (done together in chat, saved in `docs/design/`, before any code):
- [ ] Requirements: features and user stories
- [ ] ER diagram: entities and relationships (`docs/design/er-diagram.md`, Mermaid)
- [ ] PostgreSQL schema: tables, keys, data types, constraints, indexes
- [ ] JPA mapping decisions: relationships, fetch types, cascades
- [ ] API contract: endpoints, requests, responses, errors (`docs/design/api.md`)

**Build:**
- [ ] Domain model: User, Post, Category, Comment and their relationships
- [ ] Database schema with Flyway migrations
- [ ] REST endpoints with DTOs (Java records) and validation
- [ ] Pagination and sorting, with validated sort fields
- [ ] Consistent error responses (Problem Details, RFC 9457)
- [ ] Security: BCrypt password hashing, JWT authentication, role-based access
- [ ] Tests (unit + integration, Testcontainers)
- [ ] Side project: data generator v1 (realistic users, posts, categories, comments)

**Concepts:** PostgreSQL fundamentals (data types, identity columns, constraints, indexes, transactions, MVCC) · ER modelling · layered architecture · entity vs DTO · authentication vs authorization · stateless auth · test pyramid

## Phase 1.5 — Web UI (frontend)
**Goal:** a clean web UI for the blog, built on the API from Phase 1.
- [ ] Decide the frontend stack and record it as an ADR (for example React + TypeScript + Vite, routing, styling, data fetching)
- [ ] Create `blog-ui/` and the basic layout
- [ ] Pages: post list (with pagination), post details with comments, posts by category, search
- [ ] Login and registration with JWT; protected pages for writing and editing posts
- [ ] Call the API safely: CORS on the backend, error and loading states in the UI
- [ ] Basic UI tests

**Concepts:** components and state · client-side routing · how a browser talks to an API (HTTP, CORS) · where to keep a JWT, and why it matters

## Phase 2 — Containers (Docker)
**Goal:** the whole app (UI, API and database) runs with one command.
- [ ] Dockerfile for blog-api (multi-stage build)
- [ ] Dockerfile for blog-ui (build, then serve the static files with nginx)
- [ ] `infra/docker-compose.yml` with blog-ui + blog-api + database
- [ ] Profiles for local vs cloud

**Concepts:** images vs containers · layers · networking · volumes

## Phase 3 — Cloud (AWS)
**Goal:** live on AWS for a few dollars a month.
- [ ] Push the image to ECR
- [ ] Run on one EC2 instance in Mumbai (ap-south-1) with docker-compose
- [ ] Serve the UI (decide: nginx on the same EC2, or S3 + CloudFront)
- [ ] IAM role, security groups, one public IP
- [ ] Budget alert

**Concepts:** regions and AZs · IAM · VPC basics · cost awareness

## Phase 3.5 — CI/CD (GitHub Actions)
**Goal:** a push to `main` builds, tests and deploys automatically.
- [ ] Build and test on every push (API and UI)
- [ ] Build and push the image to ECR
- [ ] Deploy to EC2

**Concepts:** pipelines · artifacts · secrets in CI

## Phase 4 — Scaling (system design)
**Goal:** understand what changes as load grows.
- [ ] Caching with Redis
- [ ] Database indexing and query tuning
- [ ] Rate limiting
- [ ] Structured logs and metrics
- [ ] Data generator v2: high volume (1M+ rows) and a traffic mode
- [ ] Measure before and after: `EXPLAIN ANALYZE`, response times under load

**Concepts:** latency vs throughput · cache strategies · bottlenecks · observability

## Phase 5 — Events (Kafka)
**Goal:** the first event-driven microservice.
- [ ] Kafka in docker-compose
- [ ] blog-api publishes a "post published" event
- [ ] `notification-service` consumes it
- [ ] Idempotency and retries
- [ ] Data generator v3: event bursts to stress-test Kafka

**Concepts:** sync vs async · topics, partitions, consumer groups · delivery guarantees · service boundaries

## Phase 6 — Orchestration (Kubernetes)
**Goal:** run the services on Kubernetes, locally (minikube or kind).
- [ ] Deployments, Services, ConfigMaps and Secrets
- [ ] Health probes, scaling and rolling updates

**Concepts:** desired state · self-healing · service discovery
**Budget note:** EKS costs about $70+/month for the control plane alone, so Kubernetes stays local unless decided otherwise.

---

## Side project — data generator (`tools/data-generator/`)
Grows alongside the main project:
- **v1 (Phase 1):** realistic fake data so pagination, search and the UI feel real.
- **v2 (Phase 4):** high volume for indexing and query tuning, plus a traffic mode for caching and rate limiting.
- **v3 (Phase 5):** bursts of events for Kafka.
Designed together, like everything else.
