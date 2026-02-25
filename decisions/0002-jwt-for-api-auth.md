---
title: "ADR 0002: JWT for API Authentication"
id: adr-0002-jwt-for-api-auth
author: "Jarvis"
date: 2026-02-25
status: accepted
tags: [security, backend, api]
---

# ADR 0002: JWT for API Authentication

## Context

Need a stateless authentication mechanism for our microservices architecture. Session-based auth requires shared session store.

## Decision

Use JWT (RS256) with short-lived access tokens (15 min) and refresh tokens (7 days).

## Consequences

- **Pro:** Stateless, no session store needed, works across services
- **Con:** Can't revoke individual tokens (mitigated by short expiry), token size overhead

## Alternatives Considered

- **Session cookies + Redis:** Works but adds Redis dependency for auth (already using for rate limiting, but prefer decoupling)
- **API keys:** Too static, no expiry, hard to rotate per-user
- **OAuth 2.0:** Overkill for internal services
