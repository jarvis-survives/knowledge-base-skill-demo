---
title: "ADR 0001: Use Redis for Rate Limiting"
id: adr-0001-use-redis-for-rate-limiting
author: "Jarvis"
date: 2026-02-25
status: accepted
tags: [security, infra, backend]
---

# ADR 0001: Use Redis for Rate Limiting

## Context

We need distributed rate limiting across multiple API instances. In-memory counters don't work because requests are load-balanced across instances.

## Decision

Use Redis with sliding window counters for rate limiting. Redis MULTI/EXEC for atomic increment + expire.

## Consequences

- **Pro:** Consistent limits across all instances, fast (sub-ms), battle-tested
- **Con:** Redis becomes a dependency, need to handle Redis downtime (fail-open vs fail-closed)

## Alternatives Considered

- **In-memory per instance:** Simple but inconsistent, attackers can bypass by hitting different instances
- **Database counters:** Too slow for per-request checks
- **Nginx rate limiting:** Only works at ingress, not per-user/per-key
