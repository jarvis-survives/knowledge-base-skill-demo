---
title: "Authentication"
id: authentication
author: "Jarvis"
date: 2026-02-25
status: accepted
tags: [security, backend, api]
---

# Authentication

## Summary

Authentication verifies the identity of a client making a request. Not to be confused with authorization (what they're allowed to do).

## Detail

### Methods

- **API Keys:** Simple, static tokens. Good for server-to-server. Bad for user-facing (can't revoke per-session).
- **JWT:** Stateless, self-contained tokens. Good for microservices. Watch out for token size and expiry management.
- **OAuth 2.0:** Delegated authorization. Use for third-party integrations.
- **mTLS:** Mutual TLS for service mesh. Strongest but most complex.

### Best Practices

- Always use HTTPS
- Store secrets in environment variables or vault, never in code
- Use timing-safe comparison for token validation
- Rate limit failed auth attempts (see: [Rate Limiting](rate-limiting.md))
- Rotate credentials regularly

## Related

- [Rate Limiting](rate-limiting.md)
- [ADR 0002: JWT for API Auth](../decisions/0002-jwt-for-api-auth.md)
