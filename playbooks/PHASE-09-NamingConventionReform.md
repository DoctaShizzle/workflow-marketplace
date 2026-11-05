# Playbook: PHASE-09-NamingConventionReform

## Metadata

| Field | Value |
|-------|-------|
| Phase | 9 |
| Status | Ready to execute |
| Depends On | All previous phases complete (all new agents exist with proper IDs) |
| Goal | Replace number-based naming convention (AGT-001, KP-002, etc.) with functional-name convention across entire marketplace |

## Objective

Standardize all agent spec, checklist, workflow, knowledge pack, skill pack, and template file names to use descriptive functional names instead of sequential numbers. Keep the ID prefix (AGT-, CHK-, KP-, etc.) for catalog identity but replace numeric suffixes with functional descriptors. This is a rename-only operation — no content changes.

## Naming Convention Standard

### Rules

| Category | Pattern | Example Old → New |
|----------|---------|-------------------|
| Agent specs | `{prefix}-{descriptive-name}.agent.md` | `AGT-001.agent.md` → `AGT-chunk-processor.agent.md` |
| Skills | Keep as `SKILL.md` (no change) | Unchanged |
| Workflows | `WF-{descriptive-name}.md` | `WF-001-Skill.md` → `WF-design-to-code.md` |
| Checklists | `CHK-{descriptive-name}.md` | `CHK-010.md` → `CHK-autonomy-safety.md` |
| Knowledge packs | `KP-{descriptive-name}.md` | `KP-001.md` → `KP-local-llm-constraints.md` |
| Skill packs | `SKL-{descriptive-name}.md` | `SKL-001-Skill.md` → `SKL-chunking-strategy.md` |
| Agent directory | `{descriptive-name}/` (no number) | `chunk-processor/` already correct |
| PLUGIN.md | Keep as `PLUGIN.md` | Unchanged |
| README.md | Keep as `README.md` | Unchanged |
| SKILL.md | Keep as `SKILL.md` | Unchanged |

### ID Format in Frontmatter (in-file metadata)

The **catalog ID** stays numeric (`id: "AGT-001"`) — this is the machine identifier used by catalog.json and the orchestrator. Only the **filename** changes to descriptive. The frontmatter table keeps `| ID | AGT-001 |`.

## Scope: All Files to Rename

### plugin-local-llm-core assets (6 agents)

| Directory | Old File | → New File |
|-----------|----------|------------|
| chunk-processor/ | `AGT-001.agent.md` | `AGT-chunk-processor.agent.md` |
| phased-planner/ | `AGT-002.agent.md` | `AGT-phase-planning.agent.md` |
| context-preservation/ | `AGT-003.agent.md` | `AGT-state-checkpoint.agent.md` |
| incremental-refactorer/ | `AGT-004.agent.md` | `AGT-safe-refactoring.agent.md` |
| design-chunker/ | `AGT-005.agent.md` | `AGT-doc-chunking.agent.md` |
| refining-gate/ | `AGT-006.agent.md` | `AGT-code-readiness-check.agent.md` |

### plugin-local-llm-core assets (knowledge packs, workflows, skills)

| Directory | Old File | → New File |
|-----------|----------|------------|
| knowledge-packs/ | `KP-001.md` | `KP-local-llm-constraints.md` |
| knowledge-packs/ | `KP-002.md` | `KP-safe-refactoring-patterns.md` |
| workflows/ | `WF-001-Skill.md` | `WF-design-to-code.md` |
| skills/ | `SKL-001-Skill.md` | `SKL-chunking-strategy.md` |
| skills/ | `SKL-002-Skill.md` | `SKL-checkpoint-pattern.md` |
| skills/ | `SKL-003-Skill.md` | `SKL-bounded-context.md` |
| skills/ | `SKL-004-Skill.md` | `SKL-diff-based-edit.md` |

### plugin-safety-gates assets (1 checklist)

| Directory | Old File | → New File |
|-----------|----------|------------|
| checklists/ | `CHK-010.md` | `CHK-autonomy-safety.md` |

### plugin-asset-builder assets (1 agent)

| Directory | Old File | → New File |
|-----------|----------|------------|
| marketplace-contributor/ | `AGT-009.agent.md` | `AGT-marketplace-contributor.agent.md` |

### NEW agents and artifacts (created in Phases 2–6)

These don't exist yet but will be created by previous phases. All must follow this naming convention:

| Phase | Artifact Type | Expected Name → Target Path |
|-------|---------------|------------------------------|
| Phase 2 | Agent (AGT-010) | `AGT-issue-triage.agent.md` → orchestration/subagents/ |
| Phase 3 | Agent (AGT-011) | `AGT-architect-and-adrs.agent.md` → orchestration/subagents/ |
| Phase 3 | Agent (AGT-012) | `AGT-implementation-planner.agent.md` → orchestration/subagents/ |
| Phase 3 | Template (TPL-015) | `TPL-adr.md` → orchestration/templates/ |
| Phase 3 | Agent (AGT-017) | `AGT-memory-librarian.agent.md` → orchestration/subagents/ |
| Phase 4 | Doc (GH-ABSTRACTION) | `gh-abstraction.md` → orchestration/integrations/ |
| Phase 4 | Doc (GH-MCP-PROVIDER) | `gh-mcp-provider.md` → orchestration/integrations/ |
| Phase 4 | Doc (GH-CLI-FALLBACK) | `gh-cli-fallback.md` → orchestration/integrations/ |
| Phase 4 | Doc (PROVIDER-REGISTRY) | `provider-registry.md` → orchestration/integrations/ |
| Phase 5 | Agent (AGT-013) | `AGT-code-implementer.agent.md` → orchestration/subagents/ |
| Phase 5 | Agent (AGT-014) | `AGT-pr-reviewer.agent.md` → orchestration/subagents/ |
| Phase 5 | Agent (AGT-015) | `AGT-requirement-coverage.agent.md` → orchestration/subagents/ |
| Phase 5 | Agent (AGT-018) | `AGT-consistency-auditor.agent.md` → orchestration/subagents/ |
| Phase 6 | Workflow (WF-002) | `WF-issue-lifecycle.md` → orchestration/workflows/ |
| Phase 6 | Workflow (WF-003) | `WF-adr-lifecycle.md` → orchestration/workflows/ |
| Phase 6 | Workflow (WF-004) | `WF-doc-refactor.md` → orchestration/workflows/ |
| Phase 6 | Workflow (WF-005) | `WF-repo-onboarding.md` → orchestration/workflows/ |
| Phase 6 | Agent (AGT-016) | `AGT-project-board-manager.agent.md` → orchestration/subagents/ |

## Prerequisites

- All new agents from Phases 2–6 exist and are correctly referenced in catalog.json
- No external systems depend on the old file names (e.g., automated tooling, CI/CD)

## Artifacts to Create/Modify

### Step 1: Rename all files in plugin-local-llm-core/assets/

Use git mv to preserve history:

```powershell
# Agents
Move-Item plugins/plugin-local-llm-core/assets/chunk-processor/AGT-001.agent.md AGT-chunk-processor.agent.md
Move-Item plugins/plugin-local-llm-core/assets/phased-planner/AGT-002.agent.md AGT-phase-planning.agent.md
# ... etc for all 6 agents
```

### Step 2: Rename knowledge packs, workflows, skills

Same directory (use different names):

```powershell
Move-Item plugins/plugin-local-llm-core/assets/knowledge-packs/KP-001.md KP-local-llm-constraints.md
Move-Item plugins/plugin-local-llm-core/assets/knowledge-packs/KP-002.md KP-safe-refactoring-patterns.md
# ... etc
```

### Step 3: Rename plugin-safety-gates checklist

```powershell
Move-Item plugins/plugin-safety-gates/assets/checklists/CHK-010.md CHK-autonomy-safety.md
```

### Step 4: Rename plugin-asset-builder agent

```powershell
Move-Item plugins/plugin-asset-builder/assets/marketplace-contributor/AGT-009.agent.md AGT-marketplace-contributor.agent.md
```

### Step 5: Update all references (the heavy part)

Every file that references old filenames must be updated. Affected files:

| File | What to change |
|------|----------------|
| `catalog.json` | All `packagePath` and `sourcePath` values |
| `plugins/plugin-local-llm-core/PLUGIN.md` | All `packagePath` and `sourcePath` values (for existing agents) |
| `plugins/plugin-asset-builder/PLUGIN.md` | AGT-009 sourcePath |
| `AGENTS.md` | All file references in directories |
| `README.md` | Directory structure example tree |
| `CONTRIBUTING.md` | Any file path references |
| `USAGE-GUIDE.md` | Any file path references |
| `playbooks/INDEX.md` | Directory structure example |
| `playbooks/PHASE-02-IssueTriageAgent.md` | Target paths for AGT-010, AGT-017 |
| `playbooks/PHASE-03-ArchitectAndPlannerAgents.md` | Target paths for AGT-011, AGT-012, TPL-015 |
| `playbooks/PHASE-04-GitHubIntegrationLayer.md` | N/A (no file refs) |
| `playbooks/PHASE-05-ImplementationAndReviewAgents.md` | Target paths for AGT-013–016, AGT-018 |
| `playbooks/PHASE-06-AutonomousWorkflowsAndBoardAgent.md` | Workflow and agent target paths |
| `playbooks/PHASE-07-DirectoryRestructureAndSelfImprovement.md` | Full directory tree structure |
| `playbooks/PHASE-08-CleanupAutoModeGate.md` | N/A (references SKILL.md) |

### Step 6: Ensure new agents use new naming convention

When Phases 2–6 create AGT-010 through AGT-018, they must write to files named using the convention above (`AGT-issue-triage.agent.md`, etc.), NOT `AGT-XXX.agent.md`. Update each phase's playbook with correct target filenames.

## Acceptance Criteria

- [ ] All existing agent files renamed from `AGT-NNN.agent.md` to `AGT-{name}.agent.md`
- [ ] All knowledge packs renamed from `KP-NNN.md` to `KP-{name}.md`
- [ ] All workflows renamed from `WF-NNN-Skill.md` to `WF-{name}.md`
- [ ] All skill packs renamed from `SKL-NNN-Skill.md` to `SKL-{name}.md`
- [ ] All skills have machine-parseable `### Trigger Conditions` section with auto-detection tables and keyword patterns
- [ ] Main orchestrator SKILL.md keeps its filename (no rename needed) but gets frontmatter injection too
- [ ] All checklists renamed from `CHK-NNN.md` to `CHK-{name}.md`
- [ ] catalog.json updated with all new paths (every packagePath + sourcePath)
- [ ] plugin-local-llm-core/PLUGIN.md updated with all new paths
- [ ] plugin-asset-builder/PLUGIN.md updated with new AGT-009 path
- [ ] All playbooks updated with correct target filenames for new agents
- [ ] Root-level docs (AGENTS.md, README.md, CONTRIBUTING.md, USAGE-GUIDE.md) updated
- [ ] No file in the repo still references old number-based filename pattern
- [ ] New agents created during this phase execution use descriptive names

## Execution Order

1. Rename existing files first (Steps 1–4)
2. Update PLUGIN.md manifests (Step 5a)
3. Update catalog.json (Step 5b)
4. Update playbooks with new agent naming (Step 6)
5. Update root docs (Step 5c)
6. Final verification: grep for old patterns to confirm nothing missed

## Warning

This is a **massive rename** — every file in the repo that references old filenames must be updated simultaneously. Any missed reference will break catalog lookups or agent discovery. Use a search-and-replace pass at the end to verify no number-based file names remain (except inside AGT-007, which was deleted and only referenced historically).
