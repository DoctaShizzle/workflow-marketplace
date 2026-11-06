# Workflow: ADR Lifecycle

**WF-ID:** WF-adr-lifecycle  
**Status:** Ready  
**Owner:** architect-and-adrs  
**Mode:** Manual (with auto-mode support planned)

## Purpose

Defines the lifecycle of Architecture Decision Records (ADRs) from proposal to archival. Bundled as reference file for `architect-and-adrs` and `github-integration-agent`.

## Lifecycle Stages

```
PROPOSED
    │
    ▼
DRAFT
    │
    ▼
REVIEW
    │
    ▼
APPROVED
    │
    ▼
IMPLEMENTED
    │
    ▼
DEPRECATED (optional)
    │
    ▼
ARCHIVED
```

## Stage Definitions

### Stage 1: PROPOSED

**Trigger:** User identifies need for architectural decision

**Process:**
1. Identify problem/opportunity requiring architectural decision
2. Research alternatives
3. Identify stakeholders
4. Create proposal document

**Output:** Initial ADR draft (using TPL-adr.md template)

**Template Reference:** `skills/templates/references/TPL-adr.md`

---

### Stage 2: DRAFT

**Process:**
1. Fill out ADR template sections:
   - Title (concise, descriptive)
   - Status: Draft
   - Context (the problem)
   - Decision (chosen solution)
   - Consequences (trade-offs)
   - Alternatives (rejected options with rationale)
2. Assign ADR number (next in sequence)
3. Save as `docs/adr/ADR-00X-<title>.md`

**File Naming:** `ADR-###-<kebab-case-title>.md`

**Example:** `ADR-001-use-mcp-for-github-integration.md`

**Validation:** All required sections complete, ADR number unique

---

### Stage 3: REVIEW

**Process:**
1. **Stakeholder Review:** Circulate ADR to identified stakeholders
2. **Feedback Collection:** Gather comments, concerns, alternative suggestions
3. **Revision:** Address feedback, update ADR
4. **Consensus:** Achieve stakeholder consensus

**Review Criteria:**
- [ ] Problem clearly stated
- [ ] Decision rationale sound
- [ ] Alternatives considered
- [ ] Consequences acceptable
- [ ] Implementation feasible

**Duration:** Typically 2-5 business days depending on complexity

---

### Stage 4: APPROVED

**Trigger:** Consensus achieved, all review criteria met

**Process:**
1. Update Status: Draft → Approved
2. Add Approval Date
3. Add Approver(s) list
4. Commit to repository

**Git Commit:**
```
feat(adr): ADR-00X: <title>

Approved architectural decision for <problem>.

Decision: <one-line summary>
Approvers: @user1, @user2
```

**Validation:** Approval signature/date present, status updated

---

### Stage 5: IMPLEMENTED

**Trigger:** ADR decision implemented in codebase

**Process:**
1. Implement the approved decision
2. Reference ADR in code comments where applicable
3. Update ADR Status: Approved → Implemented
4. Add Implementation Date
5. Add link to implementation (commit, PR, or file path)

**Validation:** Decision is realized in codebase, references present

---

### Stage 6: DEPRECATED (Optional)

**Trigger:** Decision replaced by newer, better solution

**Process:**
1. Identify replacement decision (new ADR)
2. Update Status: Implemented → Deprecated
3. Add Deprecation Date
4. Add Deprecation Reason
5. Add link to replacement ADR (if applicable)
6. Update code comments to reference new decision

**Validation:** Clear migration path, old decision no longer used

---

### Stage 7: ARCHIVED (Optional)

**Trigger:** Deprecated decision completely removed from codebase

**Process:**
1. Verify decision no longer referenced in codebase
2. Update Status: Deprecated → Archived
3. Add Archive Date
4. Move file to `docs/adr/archived/` directory

**File Move:**
```bash
mv docs/adr/ADR-00X-*.md docs/adr/archived/ADR-00X-*.md
```

**Validation:** No references in codebase, file in archived directory

---

## ADR Template (TPL-adr.md)

```markdown
# ADR-###: {Title}

## Status
Proposed | Draft | Review | Approved | Implemented | Deprecated | Archived

## Context
{The problem or opportunity requiring a decision}

## Decision
{The chosen solution}

## Consequences
### Positive
- {Benefits of this decision}

### Negative
- {Trade-offs or downsides}

## Alternatives
### Alternative 1: {Name}
- {Description}
- **Rejected because:** {Rationale}

### Alternative 2: {Name}
- {Description}
- **Rejected because:** {Rationale}

## Related
- {Links to related ADRs, issues, PRs}

## Notes
- {Additional context or discussion points}
```

## ADR Directory Structure

```
docs/
└── adr/
    ├── README.md           # ADR index with status table
    ├── ADR-001-*.md        # Active ADRs
    ├── ADR-002-*.md
    └── archived/           # Archived ADRs
        ├── ADR-003-*.md
        └── README.md
```

## ADR Index (docs/adr/README.md)

| ADR | Title | Status | Date | Deprecated By |
|-----|-------|--------|------|---------------|
| ADR-001 | Use MCP for GitHub | Implemented | 2026-11-06 | - |
| ADR-002 | Skill-First Architecture | Implemented | 2026-11-05 | - |

## Integration with Marketplace

- **architect-and-adrs agent:** Creates ADRs using this workflow
- **github-integration-agent:** Can link ADRs to PRs and issues
- **implementation-planner:** References ADRs when creating implementation plans
- **pr-reviewer:** Validates code against approved ADRs

## Best Practices

1. **Keep ADRs concise** — Focus on the decision, not the discussion
2. **Reference in code** — Link to ADR in code comments at decision points
3. **Update status promptly** — Keep ADR status current with reality
4. **Use consistent numbering** — Sequential, no gaps
5. **Link related ADRs** — Build a web of architectural decisions
6. **Archive, don't delete** — Maintain history even for deprecated decisions

## Anti-Patterns

- ❌ ADRs that never get implemented
- ❌ ADRs with no clear decision
- ❌ ADRs that are too broad (one decision per ADR)
- ❌ ADRs that duplicate existing documentation
- ❌ ADRs without alternatives considered

---

**Note:** This workflow is bundled as a reference file. It provides structure for ADR management but does not create agents — ADRs are created by `architect-and-adrs` agent using the `TPL-adr.md` template.
