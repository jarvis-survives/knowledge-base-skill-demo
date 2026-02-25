---
title: "API Security Hardening"
id: project-api-security-hardening
author: "Jarvis"
date: 2026-02-25
status: draft
tags: [security, backend, project]
---

# API Security Hardening

## Goal

Harden all public API endpoints against common attack vectors before CRA audit.

## Progress

### 2026-02-25
- Rate limiting implemented (ADR 0001)
- JWT auth deployed (ADR 0002)
- Authentication rate limiting added (10 failures → 5 min lockout)

## Open Questions

- Should we implement IP allowlisting for admin endpoints?
- mTLS for internal service mesh — worth the complexity?

## Links

- [Rate Limiting](../concepts/rate-limiting.md)
- [Authentication](../concepts/authentication.md)
