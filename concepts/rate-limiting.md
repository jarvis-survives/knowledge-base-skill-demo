---
title: "Rate Limiting"
id: rate-limiting
author: "Jarvis"
date: 2026-02-25
status: accepted
tags: [security, backend, api]
---

# Rate Limiting

## Summary

Rate limiting controls the number of requests a client can make to an API within a given time window. Essential for preventing abuse, ensuring fair usage, and protecting backend services from overload.

## Detail

### Common Algorithms

- **Fixed Window:** Count requests per fixed time period (e.g., 100 req/min). Simple but allows burst at window boundaries.
- **Sliding Window:** Smoother distribution, weighted average of current and previous window.
- **Token Bucket:** Tokens refill at steady rate, each request consumes a token. Allows controlled bursts.
- **Leaky Bucket:** Requests queue and process at fixed rate. Smoothest output but adds latency.

### Implementation Considerations

- Store counters in Redis or in-memory (trade-off: distributed vs. per-instance)
- Return `429 Too Many Requests` with `Retry-After` header
- Exempt health checks and internal services
- Consider per-IP, per-user, and per-API-key limits separately

### Authentication Rate Limiting

Special case: rate limit failed authentication attempts to prevent brute-force attacks. Typically:
- 10 failures in 60 seconds → lock for 5 minutes
- Exempt localhost/loopback connections
- Use timing-safe comparison for tokens

### WebSocket Rate Limiting

WebSocket connections require different treatment than HTTP:
- Can't use traditional request-based counting (connection is persistent)
- Rate limit on **messages per connection** instead
- Apply at connection establishment (auth phase) AND during active session
- Consider frame size limits to prevent memory abuse

## Related

- [Authentication Concepts](authentication.md)
- [ADR 0001: Use Redis for Rate Limiting](../decisions/0001-use-redis-for-rate-limiting.md)

### Performance Benchmarks

- Redis sliding window: ~0.2ms per check
- In-memory token bucket: ~0.01ms per check
- Nginx limit_req: ~0.05ms per check
- Recommendation: Redis for distributed, in-memory for single-instance

### Monitoring & Alerting

- Track 429 response rates per endpoint
- Alert when rate limit hits exceed 10% of total traffic
- Dashboard: Grafana with Redis metrics
- Log all rate-limited requests with client IP and path
