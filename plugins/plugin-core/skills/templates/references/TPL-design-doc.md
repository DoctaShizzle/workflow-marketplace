---
name: TPL-design-doc
description: "Template: Clean current-state design document. Use this for design specs, architecture docs, and plans. References ADRs for decision context but contains NO historical data."
---

# Template: Clean Design Document (Current State Only)

> **Use this template for:** Design Specs, Architecture Documents, Technical Specifications, Implementation Plans
> **Purpose:** Maintain clean, current-state documentation that references ADRs for decision context
> **Related Skill:** design-documentation (dual-mode)

---

## How to Use This Template

1. **Copy this file** to your project's `docs/design/`, `docs/architecture/`, or `docs/plans/` directory
2. **Fill in the metadata** at the top
3. **Write the current design** in the appropriate sections
4. **Reference ADRs** for significant decisions (in Related ADRs section)
5. **Never add historical data** - keep it clean and current
6. **Update regularly** as the design evolves

---

# [Component/Feature/System Name] - [Document Type]

**Status:** Draft | In Review | Approved | Deprecated
**Version:** [Semantic version: 1.0, 1.1, 2.0, etc.]
**Last Updated:** YYYY-MM-DD
**Author:** [Your Name]
**Owner:** [Team/Individual responsible for this design]
**Related ADRs:** 
- [ADR-001: Decision Title](docs/adr/ADR-001.md)
- [ADR-002: Decision Title](docs/adr/ADR-002.md)

---

## Overview

[2-3 paragraphs maximum. Answer:]
- What is this component/feature/system?
- What problem does it solve?
- What are its key characteristics?

**Example:**
> "The Authentication Service handles user authentication and authorization for the entire platform. It provides JWT-based stateless authentication with refresh token support, addressing the need for secure, scalable authentication that works across our microservices architecture. Key characteristics include OAuth2 compatibility, rate limiting, and audit logging."

---

## Current Design

> **This section contains ONLY the current, approved design - no history, no alternatives, no thinking process.**

### Architecture Diagram

```
[ASCII or Mermaid diagram showing the current architecture]

Example:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   API GW    │────▶│   Auth Svc  │
└─────────────┘     └─────────────┘     └─────────────┘
                                      │
                                      ▼
                              ┌─────────────┐
                              │   User DB   │
                              └─────────────┘
```

Or use Mermaid:
```mermaid
graph TD
    Client -->|HTTPS| API_GW
    API_GW -->|Forward| Auth_Svc
    Auth_Svc -->|Query| User_DB
```

### Components

| Component | Responsibility | Interface | Status |
|-----------|---------------|-----------|--------|
| AuthService | Authentication logic | REST API, JWT tokens | Implemented |
| TokenService | Token generation/validation | Internal API | Implemented |
| UserStore | User data persistence | Database interface | Implemented |
| RateLimiter | Request throttling | Middleware | Planned |

**For each component, include:**
- Single sentence responsibility
- Interface (API, events, etc.)
- Current status

### Data Flow

[Describe how data flows through the system]

**Example:**
```
1. Client sends login request with credentials to API Gateway
2. API Gateway forwards to Auth Service
3. Auth Service validates credentials against User Store
4. On success: Token Service generates JWT + refresh token
5. Tokens returned to client via API Gateway
6. Client includes JWT in subsequent requests
7. API Gateway validates JWT before forwarding
```

### Configuration

[List configurable aspects with their current values]

| Setting | Current Value | Description |
|---------|---------------|-------------|
| tokenExpiry | 1 hour | JWT token lifetime |
| refreshExpiry | 7 days | Refresh token lifetime |
| maxAttempts | 5 | Failed login attempts before lockout |
| rateLimit | 100/min | Max requests per minute |

### Error Handling

[How errors are handled and propagated]

| Error Type | Detection | Handling | Recovery |
|-----------|-----------|----------|----------|
| Invalid credentials | Auth Service | Return 401 | Client retry |
| Expired token | API Gateway | Return 401 | Client refresh |
| Rate limit exceeded | Rate Limiter | Return 429 | Client backoff |

---

## Interfaces

### Public API

**Endpoints:**
```
POST   /auth/login          - Authenticate user
POST   /auth/refresh        - Refresh access token
POST   /auth/logout         - Invalidate tokens
GET    /auth/me             - Get current user info
```

**Request/Response Examples:**
```yaml
# POST /auth/login
Request:
  Content-Type: application/json
  {
    "username": "user@example.com",
    "password": "secret123"
  }

Response (Success):
  HTTP 200
  {
    "accessToken": "eyJhbGci...",
    "refreshToken": "dGhpcyBpcy...",
    "expiresIn": 3600
  }

Response (Error):
  HTTP 401
  {
    "error": "invalid_credentials",
    "message": "Username or password is incorrect"
  }
```

### Internal Interfaces

[APIs, events, or contracts used internally]

| Interface | Provider | Consumer | Protocol |
|-----------|----------|----------|-----------|
| validateToken | Auth Service | API Gateway | gRPC |
| getUser | Auth Service | Other Services | REST |
| logEvent | Auth Service | Audit Service | Event bus |

---

## Dependencies

### External Dependencies

| Dependency | Version | Purpose | Critical? |
|------------|---------|---------|-----------|
| Node.js | 18.x | Runtime | Yes |
| PostgreSQL | 14+ | Database | Yes |
| Redis | 7.x | Token cache | No |

### Internal Dependencies

| Dependency | Purpose |
|------------|---------|
| User Service | User profile data |
| Email Service | Password reset emails |
| Monitoring | Metrics and alerts |

---

## Security Considerations

[Security-relevant aspects of the design]

- [ ] Tokens are signed with HS256
- [ ] Passwords are hashed with bcrypt (cost factor 12)
- [ ] Rate limiting prevents brute force attacks
- [ ] All endpoints use HTTPS
- [ ] Sensitive data is encrypted at rest

---

## Performance Characteristics

| Metric | Target | Current | Notes |
|--------|--------|---------|-------|
| Login latency | < 500ms | 350ms | P99 |
| Token validation | < 50ms | 30ms | P99 |
| Concurrent users | 10,000 | 8,500 | Current capacity |
| Throughput | 1000 req/sec | 1200 req/sec | Measured |

---

## Deployment

### Infrastructure

```
[Deployment diagram or description]
```

### Configuration Files

| File | Purpose | Environment |
|------|---------|-------------|
| `config/production.yaml` | Production config | prod |
| `config/staging.yaml` | Staging config | staging |
| `config/development.yaml` | Dev config | local |

---

## Monitoring and Alerts

| Metric | Alert Threshold | Notification |
|--------|-----------------|--------------|
| Error rate | > 1% | PagerDuty |
| Login latency | > 1s | Slack |
| Token failures | > 10/min | Email |

---

## Open Questions

[Questions that need to be resolved, but don't block current work]

- [ ] Should we support multi-factor authentication?
- [ ] Should tokens be revocable?

---

## Next Steps

[What comes next - implementation, testing, etc.]

- [ ] Implement RateLimiter component
- [ ] Write integration tests
- [ ] Load test with 10,000 concurrent users
- [ ] Security audit

---

## Related ADRs

[Links to Architecture Decision Records that document significant decisions]

| ADR | Title | Status | Relevance |
|-----|-------|--------|-----------|
| ADR-001 | Auth Mechanism | Accepted | Core decision on using JWT |
| ADR-002 | Token Expiry | Accepted | 1 hour expiry policy |
| ADR-003 | Rate Limiting Strategy | Accepted | Per-user rate limits |
| ADR-005 | Database Schema | Accepted | User table structure |

> **Note:** ADR files contain the full historical record of decisions, options considered, and rationale. This design document contains only the current state.

---

## Revision History

> **This is NOT a history of design decisions.** This is just a record of when this DESIGN DOCUMENT was updated.

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-11-06 | Stijn | Initial design |
| 1.1 | 2024-11-08 | Stijn | Added rate limiting |

---

*This template is part of the workflow-marketplace design-documentation skill (dual-mode).*
*For ADR template, see: TPL-adr.md*
*For more information, see: plugins/plugin-core/skills/design-documentation/SKILL.md*
