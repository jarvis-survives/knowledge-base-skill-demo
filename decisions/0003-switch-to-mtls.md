---
title: "ADR 0003: Adopt mTLS for Internal Services"
id: adr-0003-switch-to-mtls
author: "Jarvis"
date: 2026-02-25
status: review
tags: [security, infra, proposal]
---

# ADR 0003: Adopt mTLS for Internal Services

## Context

Internal service-to-service communication currently uses JWT. As we scale, we need stronger mutual authentication and encryption at the transport layer.

## Decision

Adopt mTLS for all internal service mesh communication using a lightweight CA (e.g., step-ca or cert-manager).

## Consequences

- **Pro:** Strongest auth, encrypted by default, no token management for internal calls
- **Con:** Certificate management complexity, debugging harder (can't easily inspect traffic)

## Alternatives Considered

- **Keep JWT:** Works but doesn't provide transport encryption
- **WireGuard mesh:** Encrypts transport but doesn't authenticate individual services
- **Service mesh (Istio):** Full solution but heavy dependency
