# blog-platform

A full-stack blogging platform (REST API + web UI), built from scratch on a modern stack and grown phase by phase into a small distributed system: Docker, AWS, CI/CD, Kafka and Kubernetes.

> **Status:** Phase 0, fresh start. Design docs and decisions come first; code follows. See the [roadmap](docs/roadmap.md).

## The story

About four years ago, my first personal project was a Spring Boot blog REST API: users, posts, categories and comments. It taught me a lot, and looking back, it also shows how much I didn't know yet.

This project is a tribute to it. It keeps the same idea but rebuilds everything from scratch, the way I'd design it today, and this time with a web UI too. The first version stays untouched, as a reference and as the "before" picture. ([ADR-003](docs/decisions/003-rebuild-from-scratch.md) explains why this is a rebuild and not an upgrade.)

## v1 → v2: lessons learned

| Problem in v1 | How v2 handles it |
|---|---|
| Database password hardcoded in `application.properties` | All configuration comes from environment variables; secrets never enter Git |
| Passwords stored as plain text, and returned in every post response | BCrypt hashing; passwords never appear in any DTO |
| Spring Security added but never configured | Security configured deliberately: JWT authentication, role- and ownership-based access |
| Listing posts without `sortBy` crashed with a 500 error | Sort fields are validated, and the defaults are tested |
| Dev-only settings (`show-sql`, `DEBUG` logging, `ddl-auto=update`) left on | Separate profiles; schema managed with Flyway migrations |
| No tests | Tests written alongside every feature |
| Spring Boot 2.6, Java 11, MySQL | Spring Boot 4, Java 25, PostgreSQL |

## Tech stack

| Area | Choice | Why |
|---|---|---|
| Language | Java 25 (LTS), Eclipse Temurin | [ADR-004](docs/decisions/004-java-25.md) |
| Framework | Spring Boot 4.x | [ADR-005](docs/decisions/005-spring-boot-4.md) |
| Database | PostgreSQL | [ADR-006](docs/decisions/006-postgresql.md) |
| Build | Maven, with the Maven Wrapper | [ADR-007](docs/decisions/007-maven.md) |
| Frontend | Decided at the start of Phase 1.5 | — |

## Roadmap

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

Details, tasks and the concepts behind each phase: [docs/roadmap.md](docs/roadmap.md).

## How this repository works

- **Design before code.** Requirements, data model, schema and API contract are written in [`docs/design/`](docs/design/) before they're implemented.
- **Decisions are recorded.** Every important choice is a short Architecture Decision Record in [`docs/decisions/`](docs/decisions/): context, options, decision, trade-offs.
- **Small, explained commits.** Each commit says *why*, not only *what*.

```
blog-platform/
├── docs/
│   ├── roadmap.md        # phases and progress
│   ├── decisions/        # Architecture Decision Records
│   ├── design/           # requirements, ER diagram, schema, API contract
│   └── learning-notes/   # notes, one file per concept
├── blog-api/             # Spring Boot REST API        (Phase 0–1)
├── blog-ui/              # web frontend                (Phase 1.5)
├── notification-service/ # Kafka consumer              (Phase 5)
├── tools/data-generator/ # realistic test data and load (Phase 1+)
└── infra/                # docker-compose, k8s manifests (Phase 2+)
```

## Running it locally

Coming in Phase 1, once `blog-api` exists.
