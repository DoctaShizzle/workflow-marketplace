# Workflow: Issue Lifecycle

**WF-ID:** WF-issue-lifecycle  
**Status:** Ready  
**Owner:** github-integration-agent  
**Mode:** Auto + Manual

## Purpose

Defines the complete lifecycle of a GitHub issue from creation to closure within the autonomous workflow system. This workflow is folded into `github-integration-agent` — no separate agent needed.

## Lifecycle Stages

```
NEW/ISSUE CREATED
    │
    ▼
TRIAGE (issue-triage agent or manual)
    │
    ▼
DESIGN (architect-and-adrs)
    │
    ▼
IMPLEMENTATION PLAN (implementation-planner)
    │
    ▼
IMPLEMENTATION (code-implementer - auto mode only)
    │
    ▼
PR REVIEW (pr-reviewer - auto mode only)
    │
    ▼
READY FOR RELEASE
    │
    ▼
CLOSED
```

## Stage Definitions

### Stage 1: NEW/ISSUE CREATED

**Trigger:** User creates issue in GitHub repository

**Auto Mode:**
- github-integration-agent detects new issue via webhook or polling
- Runs initial classification (bug, feature, enhancement, etc.)
- Assigns to triage queue

**Manual Mode:**
- User creates issue normally
- No automatic action

**Output:** Issue in "Triage" state with initial labels

---

### Stage 2: TRIAGE

**Agent:** issue-triage (thin-layer, visible) or github-integration-agent

**Input:** Issue data (title, body, labels, reporter)

**Process:**
1. **Categorize:** Apply type label (bug, feature, refactor, docs, etc.)
2. **Prioritize:** Apply priority label (P0-critical, P1-high, P2-medium, P3-low)
3. **Size:** Apply size label (XS, S, M, L, XL) based on estimated effort
4. **Assign:** Assign to appropriate team/milestone if auto-mode enabled
5. **Template:** Ensure issue follows project template (skills/templates/references/TPL-issue-triage-form.md)

**Auto Mode:**
- Runs issue-triage agent automatically
- Posts triage summary as comment

**Manual Mode:**
- User runs "issue-triage" agent explicitly
- Or user fills out triage form manually

**Output:** Fully triaged issue with all required metadata

**Validation:** Issue has: type, priority, size, assignee (optional), milestone (optional)

---

### Stage 3: DESIGN

**Agent:** architect-and-adrs (thin-layer, visible)

**Input:** Triaged issue

**Process:**
1. **ADR Creation:** Create Architecture Decision Record if needed
2. **Design Doc:** Create detailed design specification
3. **Review:** Design reviewed and approved
4. **Acceptance Criteria:** Define clear pass/fail criteria

**Output:**
- ADR document (if applicable)
- Design specification
- Acceptance criteria checklist

**Validation:** Design doc exists and is approved

---

### Stage 4: IMPLEMENTATION PLAN

**Agent:** implementation-planner (thin-layer, visible)

**Input:** Approved design specification

**Process:**
1. **Chunk:** Break work into logical chunks (max 5 files each)
2. **Order:** Define dependencies between chunks
3. **Estimate:** Estimate effort for each chunk
4. **Verify:** Ensure plan covers all acceptance criteria

**Output:** Implementation plan with phases, chunks, and verification steps

**Validation:** Every acceptance criterion maps to at least one chunk

---

### Stage 5: IMPLEMENTATION (Auto Mode Only)

**Agent:** code-implementer (hidden subagent, orchestrated)

**Input:** Approved implementation plan

**Process:**
1. **Branch:** Create feature branch
2. **Execute:** Process chunks in order
3. **Verify:** Run verification for each chunk
4. **Commit:** Commit changes with conventional commit messages
5. **PR:** Create PR when all chunks complete (or intermediate PRs if needed)

**Output:**
- Code changes in feature branch
- Commit history
- Pull request with description

**Validation:** All chunks executed, all verifications pass

**Manual Mode Equivalent:** Use the core coding and TDD skills to implement and check the change. Chunking produces a plan, not code.

---

### Stage 6: PR REVIEW (Auto Mode Only)

**Agent:** pr-reviewer (hidden subagent, orchestrated)

**Input:** PR number, design specification

**Process:**
1. **Fetch:** Get PR diff and metadata
2. **Design Check:** Verify implementation matches approved design
3. **Scope Check:** Verify no scope creep
4. **Quality Check:** Verify code patterns and conventions
5. **Coverage Check:** Verify all acceptance criteria addressed
6. **Consistency Check:** Run consistency-check skill
7. **Comment:** Post review findings as PR comments

**Output:** Review comments and status (pass/fail/needs_revision)

**Validation:** All checks pass or issues are flagged for human review

**Manual Mode Equivalent:** User runs pr-reviewer manually or reviews code themselves

---

### Stage 7: READY FOR RELEASE

**Trigger:** All PR reviews pass, all checks green

**Process:**
1. **Merge:** PR is merged (by human in auto mode)
2. **Validate:** Post-merge validation (CI/CD passes)
3. **Notify:** Notify stakeholders

**Output:** Merged code in base branch

---

### Stage 8: CLOSED

**Trigger:** Issue requirements satisfied and verified

**Process:**
1. **Verify:** Confirm all acceptance criteria met
2. **Close:** Close issue with resolution note
3. **Archive:** Archive if applicable

**Output:** Closed issue

---

## Auto Mode vs Manual Mode

| Stage | Auto Mode | Manual Mode |
|-------|-----------|-------------|
| Triage | Automatic (issue-triage) | User or explicit invocation |
| Design | User invoked (architect-and-adrs) | User invoked |
| Implementation Plan | User invoked (implementation-planner) | User invoked |
| Implementation | Automatic (code-implementer) | User implements manually |
| PR Review | Automatic (pr-reviewer) | User or explicit invocation |
| Ready for Release | Automatic + human merge | Manual |
| Closed | Automatic verification | Manual |

## Safety Gates

- **CHK-010** runs before every auto-mode operation
- **Protected branches** never modified directly
- **Feature branches** always used for changes
- **Human approval** required for merges in auto mode
- **Scope limits** enforced (max 5 files per chunk)

## Integration Points

- **github-integration-agent** orchestrates this workflow
- **local-orchestrator** can also trigger stages in local mode
- All stages reference existing skills/agents from plugin-core
