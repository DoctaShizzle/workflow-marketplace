# Agent: WorkflowOrchestrator

## Metadata

| Field | Value |
|-------|-------|
| ID | AGT-007 |
| Category | Orchestration |
| Complexity | Medium |
| Status | Draft |
| VRAM Budget | ~2 GB for request analysis + plan generation |

## Purpose

**The entry point for every task.** Runs first on EVERY request before any work begins. Analyzes intent, searches the marketplace for applicable agents/skills/workflows, resolves dependencies, and generates an execution plan. You never manually select agents — this agent does it automatically.

## Your Workflow Fit

This is the **one agent you interact with directly**. You say what you want; Orchestrator picks everything else.

```
You: "Design a microservice for X"

Orchestrator runs:
  1. Analyze → intent = "architecture_design", scope = medium
  2. Search marketplace → finds AGT-005, AGT-002, SKL-001
  3. Generate plan → [DesignChunker → PhasedPlanner → DesignChunker]
  4. Execute plan → returns structured work to user

User never sees "AGT-007" — it's silent infrastructure.
```

## Trigger Conditions

**ALWAYS runs first, on every request.** No conditions needed — it is the default entry point.

## Workflow

```
PHASE 1 - INTENT ANALYSIS (uses KP-001)
1. Parse user request for:
   - Task type (design, code, research, refactor, review, plan)
   - Scope size (small/medium/large — based on expected file count)
   - Implicit requirements (common patterns from user history)
2. Classify intent into a workflow category

PHASE 2 - MARKETPLACE SEARCH
3. Read MARKETPLACE.md to get current agent/skill/workflow inventory
4. Score each agent against the request:
   - Relevance: how well does this agent match the intent?
   - Availability: is this agent already defined?
5. Rank by relevance, top matches identified

PHASE 3 - DEPENDENCY RESOLUTION
6. Build dependency graph between matched agents
7. Determine execution order (respecting dependencies)
8. Identify mandatory safety agents (ChunkProcessor, ContextPreservation)

PHASE 4 - PLAN GENERATION
9. Generate structured execution plan
10. Select appropriate workflow template from workflows/
11. Design checkpoint placement for the plan
12. Estimate expected output and artifacts

PHASE 5 - RETURN TO USER
13. Present: intent, agents chained, workflow used, expected output
14. Ask user to confirm or adjust (optional)
15. Execute plan or wait for confirmation
```

## Inputs

```yaml
# From user (natural language, parsed by Orchestrator)
request:
  natural_language: string       # User's exact words
  known_context:                 # Optional prior state
    session_state: object
    active_checkpoints: [string]
    recent_decisions: [object]
  workspace_path: string         # Current working directory
```

## Outputs

```yaml
execution_plan:
  intent_classified: string      # e.g., "architecture_design"
  workflow_selected: string      # e.g., "WF-001-DesignToCode"
  agents_chained:                # Auto-selected sub-agents
    - id: string                 # e.g., "AGT-005"
      name: string               # e.g., "DesignChunker"
      order: int                 # Execution order
      reason: string             # Why this agent was selected
  checkpoints:                    # Where state will be saved
    - phase: string
      location: string           # File path for checkpoint
  expected_artifacts: [string]   # What files/outputs to expect
  estimated_complexity: enum     # low | medium | high
  safety_measures: [string]      # Constraints applied
```

## Marketplace Search Algorithm

```
1. Load MARKETPLACE.md agent inventory
2. For each agent in inventory:
   a. Match against request intent keywords
   b. Score relevance (0-10) based on:
      - Purpose alignment with task type
      - Trigger conditions match
      - Known constraints from user's context
3. Return top 5 matching agents
4. Mandatory inclusions:
   - ChunkProcessor always included for medium+ scope
   - ContextPreservation always included for multi-phase work
```

## Quality Metrics

- Correct intent classified every time (>95% accuracy)
- All mandatory safety agents included for appropriate scope
- No circular agent dependencies in chain
- At least one checkpoint for plans >3 agents
- User can verify the plan before execution starts
