---
name: "context-preservation"
description: "Hidden subagent — maintains state tracking and checkpoint files across phases and sessions. Orchestrated only by local-orchestrator, phased-planner, chunk-processor. Do not invoke directly. Knowledge in checkpoint-pattern skill."
user-invocable: false
---

# Agent: ContextPreservation

> ⚠️ This agent is orchestrated only — it is invoked by another agent (local-orchestrator, phased-planner, chunk-processor) and should not be called directly.

## Metadata

| Field | Value |
|-------|-------|
| Usage | orchestrated |
| Created | 2026-11-05 |
| Category | Memory |
| Complexity | Low |
| Type | Agent |
| Status | Draft |
| VRAM Budget | ~1 GB context for checkpoint management |

## Dependencies
- `skills: [checkpoint-pattern]` (provided by `plugin-core`)

## Purpose
Thin wrapper around checkpoint-pattern skill. Maintains explicit state tracking across phases and sessions using the skill's checkpoint format.

## Trigger Conditions
- Working on a task that spans >1 session
- Any prior phase produced outputs that affect future work
- User mentions "remember", "don't forget", "previous", "earlier"
- Task status is "in progress" and >0 phases completed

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
checkpoint_file: string           # Path to checkpoint file (format defined by checkpoint-pattern)
context_bundle:
  session_summary: string
  completed_phase_summaries: [string]
  key_decisions: [{decision, rationale, phase}]
  active_constraints: [object]
  assumptions_to_preserve: [object]
  remaining_work_state: object
```

## Safety Rules
1. ALWAYS write checkpoint before switching sessions or ending work
2. ALWAYS read checkpoint when returning to a task
3. NEVER proceed on an active task without loading prior context if one exists
4. Use explicit file-based checkpoints, not memory-only state
