# Playbooks Index — Implementation Roadmap

This directory contains the phased implementation roadmap for growing the Workflow Marketplace from its current design-to-code thinking framework into a dual-mode system (manual design-to-code + autonomous engineering).

## Phases (in order)

| # | Phase | Goal | Status |
|---|-------|------|--------|
| 1 | DualModeSystem | Add explicit manual/auto mode to SKILL-workflow-orchestrator.md; create safety gate checklist | **DONE** |
| 2 | IssueTriageAgent | Create AGT-010 — classifies GitHub issues, estimates complexity, recommends workflows | TBD |
| 3 | ArchitectAndPlannerAgents | Create AGT-011 + AGT-012 — design docs, ADRs, implementation plans; adds TPL-015 (ADR template) | TBD |
| 4 | GitHubIntegrationLayer | Build GH integration abstraction: Issue/Project/Repo/PR providers with MCP primary + CLI fallback | TBD |
| 5 | ImplementationAndReviewAgents | Create AGT-013 + AGT-014 + AGT-015 — code execution, review, coverage verification | TBD |
| — | MemoryLibrarian (AGT-017) | Patch into Phase 3+ — compaction must create assets (ADRs, decision logs), not summaries | TBD |
| — | ConsistencyAuditor (AGT-018) | Patch into Phase 5+ — detect contradictions/duplication across session artifacts | TBD |
| 6 | AutonomousWorkflows | Define WF-002 through WF-005 (agent chains); create AGT-016 (ProjectBoardAgent) | TBD |
| 7 | DirectoryRestructureAndSelfImprovement | Organize marketplace for discoverability; codify self-improvement protocol | DONE |
| 8 | CleanupAutoModeGate | Remove non-functional gate and orphaned internal details from SKILL.md; enable auto mode | TBD |

## Phase Dependencies

```
PHASE 1 ───────────────────────────────┐
                                        ▼
                              All other phases depend on this
                                        │
                     ┌──────────────────┼──────────────────┐
                     │                  │                   │
              PHASE 2          PHASE 3 (parallel)     PHASE 4 (parallel)
              ↑ needed for    ↑ needed for           ↑ needed before
              Phase 5+        Phase 5                Phase 5+
                                        │
                                        ▼
                                   PHASE 5
                              ↑ needed for
                                  Phase 6
                                        │
                                        ▼
                                   PHASE 6
                                        │
                                        ▼
                                   PHASE 7
                                        │
                                        ▼
                                   PHASE 8 (last)
                                     Enable auto mode
```

## How to Use These Playbooks

- Each playbook is self-contained: objectives, prerequisites, artifacts, acceptance criteria, notes
- Execute phases sequentially — validate each before starting the next
- Phases 2-4 can run in parallel after Phase 1 since they don't depend on each other
- AGT-009-MarketplaceContributor can read and execute any playbook file
