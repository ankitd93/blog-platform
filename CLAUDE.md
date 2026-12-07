# CLAUDE.md — blog-platform

Read this at the start of every session. It describes the project, how I want to work, and where we are.

## 1. What this project is

`blog-platform` is my learning project. It's a **fresh rebuild** of my first personal project, a Spring Boot blog REST API I wrote about four years ago, as a tribute to it. The idea stays the same (users, posts, categories, comments), but everything is built from scratch **my way, with the latest tech stack**, and this time it's **full-stack**: a backend API plus a web UI. It will then grow, one phase at a time, into a small distributed system with Docker, AWS, CI/CD, Kafka and Kubernetes.

It has three goals, in this order:
1. **Learning.** I want to understand every part of it.
2. **Portfolio.** I'll show it in Tech Lead interviews, so code, commits and decisions must be clean and explainable.
3. **Live deployment.** It will run on AWS on a small budget.

The rule behind all three: **understand → decide → then build.** Nothing gets built that I don't understand.

## 2. How to work with me

1. **Explain before changing.** Before any edit, even a small one, say what will change and why, then wait for my OK.
2. **Small steps.** One concept or change at a time. No large multi-file changes in one go.
3. **No surprise work.** Do only what I asked. Suggest other improvements, but don't apply them.
4. **Teach the "why".** When a change involves a concept, explain it briefly in plain words.
5. **I make the decisions.** When there are several options, list them with their trade-offs and let me choose.
6. **Special focus:** system design fundamentals, Kafka, Docker, Kubernetes and AWS. Connect each change to the bigger concept behind it.
7. **Basic → advanced.** Follow the roadmap order. Don't introduce a tool before the foundation it depends on is in place.
8. **Frontend is newer to me.** I'm strong in Java and Spring Boot but still learning JavaScript and React, so explain frontend concepts from the basics, and relate them to backend ideas I know where that helps.

## 3. Hard rules

- **Never commit secrets** (passwords, keys, tokens). Configuration comes from environment variables from day one. Check before every commit.
- **Ask before** adding dependencies, changing build files, or running anything that installs software, deletes files or costs money (AWS).
- **AWS budget:** about $45 in credits. Prefer the cheapest setup: one EC2 instance, the database in Docker, one public IP. Warn me about anything with an ongoing cost (RDS, NAT Gateway, EKS, Elastic IPs, Load Balancers).
- **Git:** small commits with clear messages that say *why*, not only *what*.

## 4. Repository layout

```
blog-platform/
├── CLAUDE.md                  # this file
├── README.md                  # project overview and the story behind it
├── docs/
│   ├── roadmap.md             # phases and progress
│   ├── decisions/             # Architecture Decision Records (ADRs)
│   ├── design/                # ER diagram, schema, API contract (designed before coding)
│   └── learning-notes/        # my notes, one file per concept
├── blog-api/                  # the new Spring Boot blog REST API (built from scratch)
├── blog-ui/                   # (Phase 1.5) the web frontend
├── notification-service/      # (Phase 5) Kafka consumer
├── tools/
│   └── data-generator/        # (Phase 1+) side project: realistic test data and load
├── infra/                     # (Phase 2+) docker-compose, k8s manifests
└── .github/workflows/         # (Phase 3.5) CI/CD
```

When we make an important design decision, write a short ADR in `docs/decisions/` (see the existing ones for the format).

**Design before code.** Data model, schema and API are designed in `docs/design/` first. Implement what the design docs say. If the code needs to differ, stop and ask me, and update the docs.

## 5. The original project (reference only)

- **Location:** `C:\Users\LENOVO\IdeaProjects\blog-api` (outside this repository).
- **Read-only.** Never edit it, never copy it into this repository, and never copy anything from its `application.properties` (it contains a real password).
- **Use it to:** recall the original features and API endpoints, and compare "then vs now" when that helps me learn.
- **Its stack:** Spring Boot 2.6.7, Java 11, MySQL, Spring Data JPA, Spring Security (unconfigured), Lombok, ModelMapper.

**Lessons from v1**, which the rebuild must get right from the start:
- The DB password was hardcoded in `application.properties`. → Config comes from environment variables.
- The default sort field (`"sortBy"`) didn't exist on `Post`, so listing posts without `sortBy` returned a 500 error. → Validate sort fields; test the defaults.
- Passwords were stored as plain text, and every post response included its author's password. → Hash with BCrypt; never expose passwords in DTOs.
- Spring Security was added but never configured. → Configure security deliberately (JWT), with public endpoints like health checks open.
- Development-only settings (`show-sql`, `DEBUG` logging, `ddl-auto=update`) were left on. → Separate profiles; manage the schema with migrations (Flyway).
- No tests. → Tests are written as features are built.

## 6. This machine

- Windows 11, IntelliJ IDEA, Maven 3.9.x.
- **JDK 25 (Temurin)** at `C:\Users\LENOVO\.jdks\temurin-25.0.5.1`, set as the user `JAVA_HOME`. JDK 21 and 1.8 are also installed (the system `JAVA_HOME` still points to 21). If a build shows the wrong Java version, check `mvn -v` first.
- Git for Windows: to be confirmed or installed in Phase 0.
- Node.js: to be installed for the frontend (Phase 1.5).
- Docker: not installed yet (Phase 2).

## 7. Where we are

**Current phase: 0 — Fresh start.** See `docs/roadmap.md` for all phases and the task list.

**Backend stack (decided, see ADRs 004–007):**
- Java 25 (LTS), Eclipse Temurin
- Spring Boot 4.x, latest stable from start.spring.io (never SNAPSHOT, M or RC)
- PostgreSQL. I'm learning it, so explain PostgreSQL-specific concepts as they come up.
- Maven, with the Maven Wrapper (`mvnw`)

The frontend stack is decided at the start of Phase 1.5. Don't assume it before then.
