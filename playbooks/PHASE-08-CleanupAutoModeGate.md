# Playbook: PHASE-08-CleanupAutoModeGate

## Metadata

| Field | Value |
|-------|-------|
| Phase | 8 |
| Status | Ready to execute |
| Depends On | PHASE-05 (AGT-013 + AGT-014), PHASE-06 (AGT-015 + AGT-018) — all auto-mode agents must exist |
| Files Modified | `plugins/plugin-local-llm-core/assets/main-orchestrator/SKILL.md` |

## Objective

Remove the non-functional auto-mode gate and the orphaned "Internal Implementation Details" section from SKILL.md, making the auto mode fully functional for the first time. This is a cleanup phase that finalizes the transition to dual-mode operation.

## Prerequisites

- AGT-011 through AGT-018 all exist in `plugin-software-engineering` or appropriate plugins
- catalog.json includes all new agents with valid paths
- All agent specs reference each other correctly (no broken cross-references)

## Artifacts to Modify

### 1. SKILL.md — Remove auto-mode gate block

Find the non-functional notice after `### MODE: Auto`:

**Remove this block:**
```markdown
> **NON-FUNCTIONAL** until AGT-011 through AGT-018 are defined in `plugin-software-engineering`.
> This section is preserved and will be enabled by the playbook phase that adds those agents.

```

### 2. SKILL.md — Remove Internal Implementation Details

Find and remove everything from `## Internal Implementation Details` to the end of the file. This includes:

- The `## Internal Implementation Details` heading
- Metadata table (origin: merged from AGT-007)
- "This section documents how the orchestrator works internally" paragraph
- `### Trigger Conditions`
- `### Internal Workflow` with all phases 1–5
- `### Inputs` YAML schema
- `### Outputs` YAML schema
- `### Marketplace Search Algorithm` pseudocode
- `### Quality Metrics`

These were merged from old AGT-007 and describe behavior the orchestrator does not implement. Remove entirely.

### 3. After cleanup — verify the file ends cleanly at:

```markdown
## When NOT to Activate This Skill

- Simple single-question asks ("what's the difference between X and Y?")
- Syntax help, library API questions
- Debugging a specific error (use debugging tools instead)
- Any task that can be completed in one bounded response
```

The auto mode content (the behavior block under `## Auto Mode Behavior`) stays — only the gate and internal details are removed.

## Acceptance Criteria

- [ ] No mention of "NON-FUNCTIONAL" or "preserved" in SKILL.md
- [ ] Auto mode is active when conditions are met (`.marketplace-hooks.md` exists, user requests it, etc.)
- [ ] `## Internal Implementation Details` section no longer exists in file
- [ ] No dead code, orphaned schemas, or pseudocode that doesn't map to actual behavior
- [ ] File ends at `When NOT to Activate This Skill` or similar natural endpoint
- [ ] All auto-mode agent references (AGT-011 through AGT-018) resolve to existing assets in catalog.json

## Notes

- The "Internal Implementation Details" section was the result of a merge from AGT-007 (see metadata in that section). It describes intent classification and marketplace search algorithms that were never implemented — the orchestrator delegates to agents instead.
- This phase is intentionally last because it removes safety scaffolding. Only run when you're confident all auto-mode agents are defined.
