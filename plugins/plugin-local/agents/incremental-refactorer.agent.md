---
name: "incremental-refactorer"
description: "Hidden subagent — safely refactors large codebases through bounded incremental passes. Orchestrated only by local-orchestrator. Do not invoke directly. Knowledge in diff-based-edit skill and KP-002."
usage: orchestrated
status: draft
created: 2026-11-05
user-invocable: false
---

# Agent: IncrementalRefactorer

> ⚠️ This agent is orchestrated only — it is invoked by another agent (local-orchestrator) and should not be called directly.

## Metadata

| Field | Value |
|-------|-------|
| Category | Refactoring |
| Complexity | High |
| Type | Agent |
| Status | Draft |
| VRAM Budget | ~2 GB per pass (max 5 files per pass) |

## Dependencies
- **Skills:** diff-based-edit (`skills/diff-based-edit/SKILL.md`)
- **Knowledge Packs:** KP-002 (safe-refactoring patterns)

## Purpose
Thin wrapper around diff-based-edit skill + KP-002. Safely refactors large codebases through bounded, verifiable incremental passes.

## Trigger Conditions
- Task involves modifying >3 existing files
- Task is a rename, restructure, or API change across modules
- User says "refactor", "restructure", "rename", "modernize", "update" on existing code
- Changes must be consistent across multiple locations

## Inputs
```yaml
refactoring_goal: string
scope:
  files: [string]        # All files that may be affected
  change_type: string    # rename/restructure/API-change/etc
  constraints: object    # Cannot break, must maintain compatibility, etc.
```

## Outputs
```yaml
refactor_plan:
  passes: [{id, description, files, order, validation}]
  impact_map: {from_ref: to_ref}
  risk_assessment: object
applied_changes: [{pass_id, file, lines_changed, verification_status}]
verification_report: object
```

## Safety Rules
1. NEVER refactor >5 files in one pass
2. NEVER modify >200 lines per file per pass
3. ALWAYS verify cross-references after each pass
4. MUST maintain backward compatibility unless explicitly authorized
5. If a pass produces any inconsistency → stop and report before proceeding
