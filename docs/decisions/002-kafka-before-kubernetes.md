# ADR-002: Learn Kafka before Kubernetes

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
The roadmap covers both Kafka and Kubernetes after Docker. The question is which comes first.

## Options
1. **Kubernetes right after Docker,** while the container concepts are fresh.
2. **Kafka first** (with the first microservice split), then Kubernetes.

## Decision
Kafka first (Phase 5), Kubernetes after (Phase 6).

## Why
- Kubernetes solves the problems of **several** services: discovery, independent scaling, self-healing. With a single service, those problems don't exist yet, so the concepts would be learned without a reason.
- Phase 5 creates a second service, which gives Kubernetes something real to orchestrate.
- Kafka runs as one more container in Docker Compose, so it follows Docker naturally.
- Kafka, microservices and distributed systems are my priority learning areas.

## Trade-offs
- Kubernetes starts later, so the Docker details will be less fresh. Kubernetes uses the same images, so they get revisited anyway.
