# ADR-007: Maven as the build tool

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
The main Java build tools are Maven and Gradle. I have years of Maven experience.

## Options
1. **Maven:** declarative XML, familiar, standard in enterprise Java.
2. **Gradle:** build logic as code (Kotlin), faster incremental builds and build cache.

## Decision
Maven, with the Maven Wrapper (`mvnw`) so the build doesn't depend on whatever Maven is installed.

## Why
- **Focus my learning effort.** This project already adds React, PostgreSQL, Spring Boot 4, Docker, AWS, Kafka and Kubernetes. Gradle isn't one of my focus areas, so it would add learning without moving me toward my goals.
- Very common in enterprise Java.
- Enough for a project of this size.

## Trade-offs
- Gradle's speed and flexibility would help a much larger build. Easy to learn later if a job or the project needs it.
