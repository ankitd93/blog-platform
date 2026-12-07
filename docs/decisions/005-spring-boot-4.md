# ADR-005: Spring Boot 4.x (latest stable)

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
Spring Boot 4 (built on Spring Framework 7 and Jakarta EE 11) is the current generation. Open-source support for Spring Boot 3.5 ended in June 2026. Spring Boot has no LTS versions: a new minor release comes about every 6 months, with roughly 12 months of open-source support each.

## Decision
Use the **latest stable Spring Boot 4.x** shown on start.spring.io when the project is generated. Never a SNAPSHOT, milestone (M) or release candidate (RC).

## Why
- The current generation, so no migration later.
- Supports Java 25.
- Plenty to learn: Jackson 3, built-in API versioning, JSpecify null-safety, modular starters.

## Trade-offs
- Newer than most enterprise codebases, so some tutorials and libraries may still target Spring Boot 3. Mitigation: check library compatibility before adding a dependency.
- Minor versions need upgrading roughly yearly to stay supported.
