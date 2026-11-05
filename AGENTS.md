---
name: agent-plugin-marketplace
description: "Agent plugin marketplace for workflow-marketplace repo. Contains local-llm core plugin (context overflow mitigation, bounded workflows, phased planning) and MarketplaceContributor for creating/updating marketplace assets. Always active."
type: instructions
---

# Agent Plugin Marketplace

This workspace is an **agent plugin marketplace** — a collection of reusable agent plugins that fix common LLM flaws (context overflow, lost state, dropped requirements).

## Local LLM Core Plugin (`plugin-local-llm-core`)

The only plugin you need for basic workflow orchestration. It provides:

- **chunk-processor** (AGT-001): Splits large tasks into bounded chunks
- **phased-planner** (AGT-002): Decomposes tasks into phased execution plans with checkpoints
- **context-preservation** (AGT-003): Manages checkpoint files between phases
- **incremental-refactorer** (AGT-004): Multi-file refactors with safety gates
- **design-chunker** (AGT-005): Splits large design docs into bounded chunks
- **refining-gate** (AGT-006): Validation gate before coding phase
- **WorkflowOrchestrator** (main orchestrator SKILL.md): Auto-detects mode, routes to agents, applies constraints

### Knowledge Packs
- **KP-001** — LocalLLMConstraints: Context overflow mitigation patterns
- **KP-002** — SafeRefactoringPatterns: Incremental refactoring strategies

## MarketplaceContributor

When you need to create or update marketplace assets, invoke the **MarketplaceContributor**:

> "Use MarketplaceContributor to create/update a marketplace asset"
> "Invoke the MarketplaceContributor for this PLUGIN spec"
> "Create an agent spec using MarketplaceContributor"

The MarketplaceContributor writes:
- PLUGIN manifests (`PLUGIN.json` files)
- Agent docs (`.agent.md` files)
- Skill definitions (`SKILL.md` files)
- Checklists (`.md` checklists)
- Marketplace Manifest (`marketplace.json`)

## How This Works

All plugin assets live under `plugins/`:
```
plugins/
├── plugin-local-llm-core/     # Core orchestration (ready)
├── plugin-software-engineering/   # Draft agents
├── plugin-github-integration/     # GitHub integration (draft)
└── plugin-safety-gates/         # Safety checklists (ready)
```

Assets reference each other by ID in `catalog.json`. The orchestrator uses catalog.json to resolve dependencies and route work.
