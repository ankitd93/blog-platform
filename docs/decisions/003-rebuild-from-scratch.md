# ADR-003: Rebuild from scratch, with v1 as reference

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
My first personal project, a Spring Boot blog REST API from about four years ago, taught me a lot. It runs on an old stack (Spring Boot 2.6.7, Java 11) and has design problems I now recognise: a hardcoded password, plain-text passwords exposed in responses, unconfigured security and no tests.

## Options
1. **Upgrade v1 in place:** fix the problems and migrate it to the latest stack.
2. **Rebuild from scratch:** keep the idea and features, write new code on the latest stack, and use v1 only as a reference.

## Decision
Rebuild from scratch. v1 stays outside this repository, untouched, as a reference.

## Why
- Learning is the first goal. Building every layer myself teaches more than patching old code.
- Every design choice can be made deliberately and explained in an interview.
- The latest stack from day one, with no migration baggage (for example `javax` → `jakarta`).
- v1's secret never gets anywhere near this repository's history.
- It's a tribute: v1 is the "before" picture that shows how far I've come.

## Trade-offs
- Slower than upgrading. Features that already worked in v1 have to be rebuilt.
- Migrating an old codebase is a real-world skill too, and this path skips it.
