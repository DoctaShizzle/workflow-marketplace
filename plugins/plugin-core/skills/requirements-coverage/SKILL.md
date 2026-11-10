---
name: requirements-coverage
description: "Core logic skill: Traces requirements to implementation artifacts and detects coverage gaps. Can be loaded directly for coverage analysis, or orchestrated by agents like pr-reviewer."
usage: hybrid
---

# Skill: Requirements Coverage

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Constraints |
| Dependencies | [issue-triage] (agent) |
| Knowledge Packs | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Requirements list available (from issue-triage) | Generate traceability matrix |
| Implementation artifacts exist | Map requirements to code/tests/docs |
| User says "check coverage", "verify requirements", "what's missing" | Run coverage check |
| GitHub issue with acceptance criteria | Map criteria to PR changes |
| ADR with requirements section | Trace to implementation |
| Auto-mode PR created | Verify all issue requirements are addressed |

**Keywords:** `coverage`, "check requirements", "trace", "verify coverage", "what's missing", "requirements traceability", "acceptance criteria", "PR coverage"

## Purpose
Verify that all requirements from the original issue (or design doc) map to implementation artifacts (code, tests, documentation). Detects:
- Requirements with no corresponding implementation (gaps)
- Implementation with no corresponding requirement (scope creep)
- Duplicate or redundant implementation
- Gaps between ADR decisions and actual code

## When to Use
- After implementation is complete (manual or auto mode)
- Before PR review
- When verifying work against original scope

## Traceability Matrix Format

```markdown
| Requirement ID | Description | Implementation Artifact | Status | Notes |
|---------------|-------------|-------------------------|--------|-------|
| REQ-001 | User authentication | `src/auth/service.ts` | ✅ Implemented | Uses JWT + refresh tokens |
| REQ-002 | Rate limiting | `src/middleware/rateLimit.ts` | ✅ Implemented | 100 req/min |
| REQ-003 | Audit logging | NOT FOUND | ❌ Missing | Needs implementation |
```

## Output Format

```yaml
coverage_report:
  overall_status: complete | partial | none
  total_requirements: 10
  covered_requirements: 8
  coverage_percentage: 80
  gaps:
    - requirement_id: "REQ-003"
      description: "Audit logging"
      status: missing
      suggested_action: "Implement in middleware/ or service layer"
  scope_creep:
    - artifact: "src/utils/extra-helper.ts"
      issue: "No matching requirement found"
      suggested_action: "Review if this is needed; if yes, add requirement"
  duplicates:
    - artifact1: "src/auth/jwt.ts"
      artifact2: "src/utils/auth.ts"
      issue: "Both implement JWT logic"
      suggested_action: "Consolidate into one file"
```

## Safety Behavior
- **Coverage gaps are warnings, not fatal errors** — they're reported but don't block execution
- In manual mode: present to user for review and action
- In auto mode: post coverage report as comment on PR
- If coverage < 80%: warn strongly; < 50%: flag as high risk

## Integration Points
- Called by **local-orchestrator** after implementation phases
- Called by **pr-reviewer** in auto mode
- Can be invoked directly by user
