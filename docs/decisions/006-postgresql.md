# ADR-006: PostgreSQL as the database

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
v1 used MySQL. The rebuild is a fresh choice.

## Options
1. **MySQL:** familiar from v1, widely used.
2. **PostgreSQL:** advanced open-source relational database.

## Decision
PostgreSQL.

## Why
- Learning goal: I want to learn PostgreSQL concepts properly.
- Strong features that fit this project: rich data types, JSONB, built-in full-text search (blog search), powerful indexing, strict SQL standards.
- Very popular for new projects and well supported by Spring Data JPA, Flyway, Testcontainers and AWS.

## Trade-offs
- New to me, so there's a learning curve (planned into Phase 1).
- Some MySQL habits don't carry over (for example, auto-increment vs identity columns and sequences, case sensitivity).
