# Plugin Manifest: Local LLM Core

```json
{
  "id": "plugin-local-llm-core",
  "name": "Local LLM Core",
  "category": "Core constraint mitigation",
  "version": "0.1.0",
  "status": "ready",
  "description": "Installs everything that fixes local LLM flaws (context overflow, lost state, dropped requirements). The only plugin you need for basic workflow orchestration.",
  "dependencies": [],
  "installOrder": 1,
  "assets": [
    {
      "id": "SKILL-workflow-orchestrator",
      "type": "skill",
      "packagePath": "main-orchestrator/SKILL.md",
      "sourcePath": "orchestration/detectable-skills/SKILL-workflow-orchestrator.md",
      "usage": "hybrid",
      "installTo": ".agents/skills/",
      "howUsed": "Auto-detected as main entry point for any multi-step task. Handles mode switching (manual/auto), skill routing, and safety gates. Can also be invoked directly."
    },
    {
      "id": "AGT-001",
      "type": "agent",
      "name": "ChunkProcessor",
      "packagePath": "chunk-processor/AGT-001.agent.md",
      "sourcePath": "orchestration/subagents/AGT-001-ChunkProcessor.md",
      "usage": "orchestrated",
      "installTo": ".agents/",
      "howUsed": "Used by AGT-002 and AGT-007 to split large tasks into bounded chunks. Never invoked directly."
    },
    {
      "id": "AGT-002",
      "type": "agent",
      "name": "PhasedPlanner",
      "packagePath": "phased-planner/AGT-002.agent.md",
      "sourcePath": "orchestration/subagents/AGT-002-PhasedPlanner.md",
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected for multi-phase work. Can be invoked directly to plan complex projects."
    },
    {
      "id": "AGT-003",
      "type": "agent",
      "name": "ContextPreservation",
      "packagePath": "context-preservation/AGT-003.agent.md",
      "sourcePath": "orchestration/subagents/AGT-003-ContextPreservation.md",
      "usage": "orchestrated",
      "installTo": ".agents/",
      "howUsed": "Used by AGT-002 and AGT-007 during phased execution. Manages checkpoint files between phases."
    },
    {
      "id": "AGT-004",
      "type": "agent",
      "name": "IncrementalRefactorer",
      "packagePath": "incremental-refactorer/AGT-004.agent.md",
      "sourcePath": "orchestration/subagents/AGT-004-IncrementalRefactorer.md",
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected when safe refactoring is needed. Can be invoked directly for multi-file refactors."
    },
    {
      "id": "AGT-005",
      "type": "agent",
      "name": "DesignChunker",
      "packagePath": "design-chunker/AGT-005.agent.md",
      "sourcePath": "orchestration/subagents/AGT-005-DesignChunker.md",
      "usage": "orchestrated",
      "installTo": ".agents/",
      "howUsed": "Used by AGT-011 to split large design docs into bounded chunks. Never invoked directly."
    },
    {
      "id": "AGT-006",
      "type": "agent",
      "name": "RefiningGate",
      "packagePath": "refining-gate/AGT-006.agent.md",
      "sourcePath": "orchestration/subagents/AGT-006-RefiningGate.md",
      "usage": "orchestrated",
      "installTo": ".agents/",
      "howUsed": "Validation gate used by AGT-007 and AGT-014 before coding phase. Never invoked directly."
    },
    {
      "id": "AGT-007",
      "type": "agent",
      "name": "WorkflowOrchestrator",
      "packagePath": "workflow-orchestrator/AGT-007.agent.md",
      "sourcePath": "orchestration/subagents/AGT-007-WorkflowOrchestrator.md",
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Core orchestrator logic, runs silently in background. Can be invoked directly for complex coordination scenarios."
    },
    {
      "id": "AGT-009",
      "type": "agent",
      "name": "MarketplaceContributor",
      "packagePath": "marketplace-contributor/AGT-009.agent.md",
      "sourcePath": "orchestration/subagents/AGT-009-MarketplaceContributor.md",
      "usage": "direct",
      "installTo": ".agents/",
      "howUsed": "You invoke it to create/update marketplace assets. It writes PLUGIN specs, agent docs, and checklists. Not auto-detected."
    },
    {
      "id": "KP-001",
      "type": "knowledge-pack",
      "name": "LocalLLMConstraints",
      "packagePath": "knowledge-packs/KP-001.md",
      "sourcePath": "constraints/KP-001-LocalLLMConstraints.md",
      "usage": "hybrid",
      "installTo": ".agents/knowledge-packs/",
      "howUsed": "Auto-loaded as context for any local LLM work. Referenced directly when you need constraint guidance."
    },
    {
      "id": "KP-002",
      "type": "knowledge-pack",
      "name": "SafeRefactoringPatterns",
      "packagePath": "knowledge-packs/KP-002.md",
      "sourcePath": "constraints/KP-002-SafeRefactoringPatterns.md",
      "usage": "orchestrated",
      "installTo": ".agents/knowledge-packs/",
      "howUsed": "Referenced by AGT-004 during refactoring operations. Never invoked directly."
    },
    {
      "id": "SKL-001",
      "type": "skill",
      "name": "ChunkingStrategy",
      "packagePath": "skills/SKL-001-Skill.md",
      "sourcePath": "practices/SKL-001-ChunkingStrategy.md",
      "usage": "hybrid",
      "installTo": ".agents/skills/",
      "howUsed": "Auto-detected when chunking patterns are needed. Referenced directly for specific techniques."
    },
    {
      "id": "SKL-002",
      "type": "skill",
      "name": "CheckpointPattern",
      "packagePath": "skills/SKL-002-Skill.md",
      "sourcePath": "practices/SKL-002-CheckpointPattern.md",
      "usage": "hybrid",
      "installTo": ".agents/skills/",
      "howUsed": "Auto-detected when checkpoint patterns are needed. Referenced directly."
    },
    {
      "id": "SKL-003",
      "type": "skill",
      "name": "BoundedContext",
      "packagePath": "skills/SKL-003-Skill.md",
      "sourcePath": "practices/SKL-003-BoundedContext.md",
      "usage": "hybrid",
      "installTo": ".agents/skills/",
      "howUsed": "Auto-detected when bounded context patterns are needed. Referenced directly."
    },
    {
      "id": "SKL-004",
      "type": "skill",
      "name": "DiffBasedEdit",
      "packagePath": "skills/SKL-004-Skill.md",
      "sourcePath": "practices/SKL-004-DiffBasedEdit.md",
      "usage": "hybrid",
      "installTo": ".agents/skills/",
      "howUsed": "Auto-detected when diff-based edits are needed. Referenced directly."
    },
    {
      "id": "WF-001",
      "type": "workflow",
      "name": "DesignToCode",
      "packagePath": "workflows/WF-001-Skill.md",
      "sourcePath": "constraints/WF-001-DesignToCode.md",
      "usage": "hybrid",
      "installTo": ".agents/workflows/",
      "howUsed": "Auto-detected when design-to-code work is needed. Can be invoked directly as a workflow guide."
    }
  ]
}
```
