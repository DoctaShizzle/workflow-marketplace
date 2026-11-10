---
name: consistency-check
description: "Core logic skill: Detects contradictions, duplication, and broken cross-references across workspace files. Can be loaded directly for validation, or orchestrated by agents like pr-reviewer and code-implementer."
usage: hybrid
---

# Skill: Consistency Check

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Safety |
| Dependencies | [] |
| Knowledge Packs | [KP-001] (bounded-context constraints in `../core-constraints/references/KP-001.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Before "let's code" | Run consistency check on all relevant files |
| User says "check for consistency" | Run on current workspace files |
| Multi-session work detected | Verify consistency across session artifacts |
| Before any auto-mode write operation | Run via CHK-010 or directly (cloud + local) |
| GitHub PR with multiple files | Check cross-file consistency before review |
| Design docs reference code that doesn't exist | Flag broken implementation references |
| Multiple ADRs in workspace | Verify no conflicting architectural decisions |

**Keywords:** `check consistency`, "check for contradictions", "verify", "check for duplicates", "cross-check", "cross-file", "cross-reference"

## Purpose
Detect contradictions, duplicated content, and broken cross-references across workspace files. Prevents the common failure mode where design artifacts diverge or become inconsistent across sessions, leading to broken implementation.

## When to Use
- Before transitioning from design to coding
- When merging work from multiple sessions
- Before any auto-mode action that writes files
- When a user explicitly requests a consistency check

## Workflow
1. **Scope files**: Read only the files relevant to the current design (bounded by KP-001 constraints in core-constraints: max 5 files, chunked if needed)
2. **Check each file** against the three consistency criteria:
   - **Contradictions**: Same requirement/property stated differently in multiple places
   - **Duplication**: Copy/paste content across files or sections with different versions
   - **Broken cross-references**: Internal links (`[[ref]]`, `[text](link)`, imports, type references) that don't resolve
3. **Report findings**: Output a prioritized list (not a narrative) of:
   - All contradictions found
   - All duplicated sections/blocks
   - All broken cross-references
4. **Gate behavior**: If any contradictions are found → **stop development until resolved**; warnings for duplication/broken refs can be acknowledged

## Output Format
```yaml
consistency_report:
  status: pass | warn | fail   # fail = contradictions found
  contradictions:
    - location: "fileA.md#Section1"
      conflicting_with: "fileB.md#Section2"
      issue: "Max files per task defined as 5 vs 10"
      severity: high
  duplications:
    - original: "fileA.md#Section1"
      duplicate: "fileB.md#Section1"
      content_hash: "abc123"
      severity: medium
  broken_references:
    - source: "fileA.md:42"
      reference: "[[ref-to-non-existent]]"
      suggested_fix: "Did you mean [[existing-ref]]?"
      severity: medium
```

## Safety Rule
- If **status = fail** (contradictions found): **STOP** — do not proceed to coding or auto-mode. Report all contradictions to user for resolution.
- If **status = warn**: Report warnings but allow user to acknowledge and proceed
- If **status = pass**: All checks passed, proceed normally

## Integration Points
- Called automatically by **local-orchestrator** before "let's code"
- Called by **pr-reviewer** in auto mode before reviewing implementation
- Can be invoked directly by user at any time
