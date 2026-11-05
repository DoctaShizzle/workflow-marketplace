# Template: Architecture Decision Record (ADR)

Use for documenting individual architectural decisions. Each decision gets its own ADR file. Reference these from your main design document's "Alternatives Considered" section.

---

# ADR-XXX: [Decision Title]

**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXX  
**Date:** YYYY-MM-DD  
**Context:** [Link to thread checkpoint or prior discussion]

## Context and Problem Statement

What problem does this decision address? Who is affected?
What are the constraints?

```
Example:
Our service needs to handle 10K concurrent WebSocket connections.
Current approach (HTTP polling) adds 2-5s latency that users report as unacceptable.
We need a bidirectional communication channel with sub-second latency.
```

## Decision

What is the chosen approach? Describe it clearly and concisely.

```
Example:
Use Server-Sent Events (SSE) instead of WebSocket for this use case.
The SSE connection will be maintained per client with automatic reconnection.
```

## Alternatives Considered

| Alternative | Pros | Cons | Why Rejected |
|-------------|------|------|--------------|
| WebSocket full duplex | True bidirectional, widespread support | Higher infrastructure complexity, firewall issues | Overkill for unidirectional push pattern needed |
| gRPC streaming | Strong typing, efficient | Client compatibility issues | Most clients are browsers without gRPC SDK |
| Server-Sent Events (chosen) | Simple, HTTP-based, automatic reconnect | Unidirectional only (fine for our use case) | Best balance of simplicity and capability |

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative / Trade-offs
- [Trade-off 1]  
- [Trade-off 2]

### Mitigation (for negatives)
- [How to address the trade-offs]

## Dependencies

- This decision depends on: [other decisions that must be in place]
- This decision enables: [downstream choices that depend on this]

## Notes

Additional context, links to research, or relevant data.
