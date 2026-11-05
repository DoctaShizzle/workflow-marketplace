# Template: Feature Implementation Plan

Use when transitioning from design to implementation. Maps design decisions to concrete coding steps.

```markdown
# Feature: [Feature Name] — Implementation Plan

**Design Doc:** [link to architecture.md section(s)]  
**Status:** Draft | Approved | In Progress | Complete

## Scope Boundaries

### In Scope
- [ ] [Component/feature 1]
- [ ] [Component/feature 2]
- [ ] [Component/feature 3]

### Out of Scope (Explicitly)
- [ ] [What is NOT being built this iteration]
- [ ] [Deferred to future work]

## Implementation Phases

### Phase 1: Foundation
**Goal:** [What this phase establishes]  
**Files Affected:** [file list — max 5 per pass]

| # | File | Change Type | Description | Estimated Lines |
|---|------|-------------|-------------|-----------------|
| 1.1 | src/x.ts | New | Core module with X | ~100 |
| 1.2 | src/y.ts | New | Supporting helper | ~50 |

**Dependencies:** None (foundation phase)  
**Verification:** [how to check this phase is complete]

### Phase 2: Core Logic
**Goal:** [What this phase builds on Phase 1]  
**Files Affected:** [file list — max 5 per pass]

| # | File | Change Type | Description | Estimated Lines |
|---|------|-------------|-------------|-----------------|
| 2.1 | src/z.ts | New | Main feature implementation | ~150 |
| 2.2 | src/x.ts | Modify | Integrate with Phase 1 components | ~30 |

**Dependencies:** Phase 1 complete  
**Verification:** [how to check this phase is complete]

### Phase 3: Integration & Testing
**Goal:** [Connect to existing system, add tests]

| # | File | Change Type | Description | Estimated Lines |
|---|------|-------------|-------------|-----------------|
| 3.1 | tests/t.spec.ts | New | Feature tests | ~80 |
| 3.2 | src/w.ts | Modify | Wire into existing flow | ~20 |

**Dependencies:** Phase 2 complete  
**Verification:** [how to check this phase is complete]

## Cross-Cutting Concerns (Apply Throughout)

- [ ] Security: Auth checks on new endpoints
- [ ] Error handling: Graceful degradation paths  
- [ ] Logging: Structured logs at key decision points
- [ ] Config: Environment-aware behavior where needed

## Rollback Notes
If anything breaks, revert order: Phase 3 → Phase 2 → Phase 1 (reverse build order).
```
