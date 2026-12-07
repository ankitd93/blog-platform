# ADR-001: Use a monorepo

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
The project starts as one service (`blog-api`) and will grow into several (for example `notification-service` in Phase 5), plus infrastructure files (Docker Compose, Kubernetes manifests, CI/CD). I work on it alone, and it doubles as a portfolio piece.

## Options
1. **Monorepo:** one repository with every service and the infrastructure in folders.
2. **Polyrepo:** one repository per service, plus one for infrastructure.

## Decision
Monorepo, named `blog-platform`.

## Why
- One link shows interviewers the whole system, the roadmap and the decisions.
- Docker Compose and Kubernetes files can reach every service easily.
- One Git history, one CI setup, one `CLAUDE.md`: less overhead for one person.

## Trade-offs
- Many companies use polyrepos for microservices, so teams can own and deploy services independently. That benefit doesn't apply to a one-person project.
- CI has to work out which service changed in order to build only that one (handled in Phase 3.5).
