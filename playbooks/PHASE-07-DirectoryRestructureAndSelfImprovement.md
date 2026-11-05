# Playbook: PHASE-07-DirectoryRestructureAndSelfImprovement

## Metadata

| Field | Value |
|-------|-------|
| Phase | 7 (last phase) |
| Status | TBD (after all other phases validated) |
| Created | 2026-11-05 |
| Depends On | All previous phases complete, artifacts populated in current locations |

## Objective

Organize the marketplace for long-term maintainability. This is a structural cleanup — not functional work, but essential for discoverability as the marketplace grows to 20+ agents and dozens of artifacts. Also codifies self-improvement rules (Copilot's Phase 7).

## Prerequisites

- All phases 1-6 complete
- Marketplace has grown to its expected size (8-12 new agent specs, multiple workflows, templates)

## Artifacts to Create/Modify

### Target Directory Structure

```
workflow-marketplace/
├── README.md                         ← Updated: dual-mode overview
├── MARKETPLACE.md                    ← Updated: full registry with all agents/workflows/templates/checklists
│
├── orchestration/                    # Core marketplace infrastructure
│   ├── subagents/                    # Agent specs (AGT-XXX)
│   │   ├── AGT-001-ChunkProcessor.md          ← keep existing
│   │   ├── AGT-002-PhasedPlanner.md           ← keep existing
│   │   ├── AGT-003-ContextPreservation.md     ← keep existing
│   │   ├── AGT-004-IncrementalRefactorer.md   ← keep existing
│   │   ├── AGT-005-DesignChunker.md           ← keep existing
│   │   ├── AGT-006-RefiningGate.md            ← keep existing
│   │   ├── AGT-007-WorkflowOrchestrator.md    ← keep existing
│   │   ├── AGT-008-WebResearcher.md           ← keep existing
│   │   ├── AGT-009-MarketplaceContributor.md  ← keep existing
│   │   ├── AGT-010-IssueTriage.md            ← NEW (Phase 2)
│   │   ├── AGT-011-Architect.md              ← NEW (Phase 3)
│   │   ├── AGT-012-Planner.md                ← NEW (Phase 3)
│   │   ├── AGT-013-Implementer.md            ← NEW (Phase 5)
│   │   ├── AGT-014-Reviewer.md               ← NEW (Phase 5)
│   │   ├── AGT-015-CoverageAgent.md          ← NEW (Phase 5)
│   │   └── AGT-016-ProjectBoardAgent.md      ← NEW (Phase 6)
│   │
│   ├── detectable-skills/            # User-facing detectable skills
│   │   └── SKILL-workflow-orchestrator.md  ← UPDATED (Phase 1 adds mode section)
│   │
│   ├── workflows/                    # Workflow definitions (WF-XXX)
│   │   ├── WF-001-DesignToCode.md       ← keep existing (from constraints/)
│   │   ├── WF-002-IssueLifecycle.md      ← NEW (Phase 6)
│   │   ├── WF-003-ADRLifecycle.md        ← NEW (Phase 6)
│   │   ├── WF-004-DocRefactor.md         ← NEW (Phase 6)
│   │   └── WF-005-RepoOnboarding.md      ← NEW (Phase 6)
│   │
│   └── integrations/                 # External service integrations
│       ├── GH-ABSTRACTION.md           ← NEW (Phase 4)
│       ├── GH-MCP-PROVIDER.md          ← NEW (Phase 4)
│       ├── GH-CLI-FALLBACK.md          ← NEW (Phase 4)
│       └── PROVIDER-REGISTRY.md        ← NEW (Phase 4)
│
├── constraints/                      # Knowledge packs, safety rules
│   ├── KP-001-LocalLLMConstraints.md   ← keep existing
│   ├── KP-002-SafeRefactoringPatterns.md ← keep existing
│   └── WF-001-DesignToCode.md          ← MOVED from here to orchestration/workflows/
│
├── practices/                        # Coding patterns, strategies
│   ├── SKL-001-ChunkingStrategy.md     ← keep existing
│   ├── SKL-002-CheckpointPattern.md    ← keep existing
│   ├── SKL-003-BoundedContext.md       ← keep existing
│   └── SKL-004-DiffBasedEdit.md        ← keep existing
│
├── orchestration/templates/          # Documentation templates (TPL-XXX)
│   ├── TPL-001-DesignDoc.md           ← MOVED from design-workflow/templates/
│   ├── TPL-002-ProblemStatement.md     ← keep existing
│   ├── TPL-003-Specification.md        ← keep existing (need to verify path)
│   └── TPL-015-ADR.md                ← NEW (Phase 3)
│
├── orchestration/checklists/         # Safety/validation checklists (CHK-XXX)
│   ├── CHK-010-AutonomySafetyChecklist.md ← NEW (Phase 1)
│   ├── CHK-011-DestructiveChangeReview.md  ← may add in Phase 5+
│   └── CHK-012-CoverageAudit.md        ← may add in Phase 5+
│
├── playbooks/                        # Implementation roadmap + lesson logs
│   ├── INDEX.md                       ← NEW (this file's purpose)
│   ├── PHASE-01-DualModeSystem.md
│   ├── PHASE-02-IssueTriageAgent.md
│   ├── PHASE-03-ArchitectAndPlannerAgents.md
│   ├── PHASE-04-GitHubIntegrationLayer.md
│   ├── PHASE-05-ImplementationAndReviewAgents.md
│   ├── PHASE-06-AutonomousWorkflowsAndBoardAgent.md
│   └── PHASE-07-DirectoryRestructureAndSelfImprovement.md ← this file (restructure guide)
│
├── workspace-hooks/                  # Templates for activating marketplace in repos
│   ├── .marketplace-hooks-template.md  ← NEW
│   ├── .agent.md-template              ← NEW
│   └── .instructions.md-template       ← NEW
│
└── .gitignore                        ← Updated: exclude generated outputs, include marketplace patterns
```

### Self-Improvement Rules (from Copilot's Phase 7)

These rules should be embedded in MARKETPLACE.md as a permanent section:

```markdown
## Self-Improvement Protocol

When the marketplace encounters an unresolvable scenario during auto-mode execution:

1. **Document** — record the scenario, why it failed, and what was attempted
2. **Analyze** — determine which agent capability is missing or insufficient
3. **Create/Improve** — add a new agent spec OR extend existing spec using AGT-009
4. **Update Workflows** — update WF-XXX to incorporate the new/improved capability
5. **Log Lesson** — add entry to `playbooks/LESSONS-{date}.md` with scenario + outcome
6. **Notify** — in manual mode, inform user: "I encountered something I couldn't handle. Here's what happened and what I'm doing about it."

This protocol applies to auto-mode execution ONLY. In manual mode, the orchestrator asks the user how to proceed.
```

## Acceptance Criteria

- [ ] All existing artifacts accounted for — nothing lost in restructure
- [ ] New directory structure is logically grouped by concern (not artifact type)
- [ ] MARKETPLACE.md fully updated with new agents/workflows/templates/checklists
- [ ] Self-improvement protocol documented as permanent rule
- [ ] README.md updated to explain dual-mode + workspace hook activation

## Execution Notes

- This is a move operation, not content changes — existing file contents are preserved
- Move files in this order: create new dirs → move content → update references → verify MARKETPLACE.md
- After restructure, test that SKILL-workflow-orchestrator.md still loads and triggers correctly
- Update all relative path references in agent specs that point to other marketplace artifacts
