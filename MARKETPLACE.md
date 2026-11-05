# Workflow Marketplace Registry

Central index of all reusable agents, skills, workflows, templates, and knowledge packs.

## How It Works

You work in **multiple chat threads**, saving progress to MD files between them. This marketplace provides:

1. **A unified detectable skill** (`skills/SKILL-workflow-orchestrator.md`) — the main entry point that handles all your workflows automatically
2. **Supporting skills** for bounded interactions and state management
3. **Templates** for consistent documentation patterns
4. **Knowledge packs** capturing your hardware constraints and safe work patterns
5. **Reference agent specs** (`agents/`) — detailed specifications used when building or debugging the orchestrator, or running as subagent sessions

## Skill Inventory (Detectable)

| ID | File | Purpose | Auto-Triggers When |
|----|------|---------|-------------------|
| SKILL-001 | `skills/SKILL-workflow-orchestrator.md` | Main orchestrator — design, research, dev, docs | Any multi-step task, architecture work, market research, feature development, or documentation refinement |

## Reference Agents (For Subagent Sessions)

These are detailed specifications used when building/debugging the orchestrator or running as focused subagent sessions. They are NOT manually selected.

| ID | Name | Category |
|----|------|----------|
| AGT-001 | ChunkProcessor | Task decomposition into bounded chunks |
| AGT-002 | PhasedPlanner | Multi-phase planning with checkpoints |
| AGT-003 | ContextPreservation | Cross-session state tracking via checkpoint files |
| AGT-004 | IncrementalRefactorer | Safe multi-file refactoring in passes |
| AGT-005 | DesignChunker | Splitting large MD design docs for focused work |
| AGT-006 | RefiningGate | Validation gate before coding phase |
| AGT-007 | WorkflowOrchestrator | Silent orchestrator (logic is in the main skill) |
| AGT-008 | WebResearcher | Structured market research with bounded passes |
| AGT-009 | MarketplaceContributor | Harness for creating new marketplace artifacts and repo-specific hooks |

## Knowledge Packs

| ID | File | Purpose |
|----|------|---------|
| KP-001 | `knowledge-packs/KP-001-LocalLLMConstraints.md` | Your hardware limits, failure modes, mitigation strategies |

## Templates

Templates go in the `templates/` directory. See each for usage details.
