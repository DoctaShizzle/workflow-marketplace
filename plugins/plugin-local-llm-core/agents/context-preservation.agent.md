---
name: "context-preservation"
description: "Maintain state tracking and checkpoint files across phases and sessions so decisions are not lost. Orchestrated-only — invoked by phased-planner or chunk-processor when multi-session work is detected."
usage: orchestrated
status: draft
created: 2026-11-05
type: agent
category: Memory
---

# Agent: ContextPreservation

## Metadata

| Field | Value |
|-------|-------|
| Category | Memory |
| Complexity | Low |
| Status | Draft |
| VRAM Budget | ~1 GB context for checkpoint management |

## Purpose

Maintain explicit state tracking across phases and sessions. Prevents the #2 failure mode: losing track of decisions, constraints, and completed work between limited-memory sessions.

## Trigger Conditions

Call ContextPreservation when:
- Working on a task that spans >1 session
- Any prior phase produced outputs that affect future work
- User mentions "remember", "don't forget", "previous", "earlier"
- Task status is "in progress" and >0 phases completed

## Workflow

```
PHASE 1 - STATE SNAPSHOT
1. Identify all artifacts from completed phases
2. For each artifact, determine what downstream work depends on it
3. Create structured checkpoint file using TPL-004 format

PHASE 2 - CONTEXT BUNDLE
4. Create summary of completed decisions and their rationale
5. List remaining work with current state
6. Enumerate constraints discovered during execution
7. Note any assumptions that must be preserved

PHASE 3 - SESSION INITIALIZATION CHECK
8. On new session start, verify checkpoint files exist
9. If missing or stale: warn user and recreate from available artifacts
10. Load context bundle into working state
```

## Inputs

```yaml
completed_work:
  phases: [string]      # Completed phase names
  outputs: [object]     # Artifacts produced
  decisions: [object]   # Key decisions with rationale
  constraints: [object] # Discovered constraints
remaining_work: [string]  # What is left to do
```

## Outputs

```yaml
checkpoint_file:           # TPL-004 format file path
context_bundle:
  session_summary: string
  completed_phase_summaries: [string]
  key_decisions: [{decision, rationale, phase}]
  active_constraints: [object]
  assumptions_to_preserve: [object]
  remaining_work_state: object
  next_steps: [string]
```

## Safety Rules

1. ALWAYS write checkpoint before switching sessions or ending work
2. ALWAYS read checkpoint before starting a new session on same task
3. NEVER proceed without loading prior context if one exists
4. Use explicit file-based checkpoints, not memory-only state
5. If checkpoint files exist but are >30 minutes old, verify they are still valid

## Quality Metrics

- All completed phase outputs accounted for in checkpoint
- No active constraint forgotten in context bundle
- Session initialization takes <30 seconds of LLM processing time
