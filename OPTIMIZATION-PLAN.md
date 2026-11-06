# Optimization Plan for Workflow Marketplace (v2 — for review)

**Goal**: Make **skills** the core logic/knowledge layer in both modes — a skill is just instructions the model reads, so it works identically in local and cloud. **Cloud**: thin-layer agents only where a workflow needs explicit guidance (GitHub-integrated autonomous pipelines); otherwise the default agent + auto-detected skills suffice. **Local**: same skills-as-core rule, but we keep more custom agents there, because they run as subagents and a local model can't be relied on to auto-detect skills by itself — each local subagent explicitly points to the skills it must apply. Local subagents stay hidden from the VS Code picker. First fix all drift so docs match reality.

**Revised architecture principles**

1. **Skill = knowledge.** Self-contained, auto-detected, environment-agnostic. No cloud/local variants, no "cloud-compatible flag" — that distinction doesn't exist for skills.
2. **Thin-layer agent = workflow guide.** Only created when a workflow needs explicit orchestration (e.g., the GitHub autonomous pipeline). Visible in the picker, `usage: direct` or `hybrid`. Contains no core logic — it routes to skills.
3. **Local-only subagent = hidden, thin procedure that pins skills.** Used only by `local-orchestrator` on local LLMs. Marked `usage: orchestrated` + `user-invocable: false` so it never appears in the VS Code dropdown. Never set `disable-model-invocation: true` on these — that would block the subagent calls they exist for. Each one MUST declare the skills it applies in its body `Dependencies` (`skills: [...]`), guaranteeing the knowledge loads even when the local model wouldn't auto-detect it. In cloud these agents simply aren't installed; the skills auto-detect on their own.
4. **Reference file = data.** Checklists, templates, knowledge packs, workflow specs live in a skill's `references/` — never standalone.
5. **Cloud mode = default agent + auto-detected skills + (optionally) the github-integration plugin.** No orchestrator skill, no local-only agents installed. **Local mode = local-orchestrator + local skills + hidden subagents.**

---

## Phase A — Hygiene: make docs match reality (do first, everything else builds on this)

### A1. Version sync (violates CONTRIBUTING.md today)
Decision: jump straight to **0.3.0** (MINOR — structural changes land in this plan).

| File | Current | Fix to |
|---|---|---|
| `plugins/plugin-local-llm-core/plugin.json` | 0.2.0 | 0.3.0 |
| `marketplace.json` entry `local-llm-core` | 0.1.1 | 0.3.0 |
| `plugins/plugin-local-llm-core/README.md` | 0.1.0 | 0.3.0 |

### A2. Remove phantom plugins from docs
`plugin-software-engineering` and `plugin-github-integration` are referenced as "draft" in `AGENTS.md`, `USAGE-GUIDE.md` (two tables), and `.vscode/settings.json`, but the directories don't exist. Fix: remove them from "what exists / install" tables and the settings example; add one line: *"Planned plugins are tracked in `playbooks/INDEX.md` (Phases 4–6)."* The real `plugin-github-integration` gets created in Phase E.

### A3. Fix wrong paths
- `USAGE-GUIDE.md` Method 2 copies from `plugins/.../assets/*` → rewrite for the real flat layout (`agents/`, `skills/`).
- `USAGE-GUIDE.md` troubleshooting references `SKILL-workflow-orchestrator.md` → `local-orchestrator` (after Phase C).
- `playbooks/PHASE-08-CleanupAutoModeGate.md`: `plugins/plugin-local-llm-core/assets/main-orchestrator/SKILL.md` → `plugins/plugin-local-llm-core/skills/local-orchestrator/SKILL.md`.
- Playbooks reference `orchestration/`, `catalog.json`, `orchestration/subagents/`, `orchestration/workflows/` → re-map to the real plugin layout (see Phase D/E tables). Delete all `catalog.json` mentions.
- Agents referencing `knowledge-packs/KP-001.md` → `skills/local-orchestrator/references/KP-001.md` (or bare `KP-001`).
- `plugins/plugin-local-llm-core/README.md` references `SKILL-workflow-orchestrator` → `local-orchestrator`.

### A4. Frontmatter audit — findings and canonical schema
Audit of all 11 `.agent.md` + 6 `SKILL.md` files against `ASSETS-SPECIFICATIONS.md`:

| Finding | Files affected | Fix |
|---|---|---|
| Skills have only `name`+`description`; spec requires `usage/status/created/category/type/id` | all 6 `SKILL.md` | Add repo metadata (see canonical schema below) |
| `type`/`category`/`dependencies`/`skills`/`knowledgePacks` in agent frontmatter, but spec says non-standard fields go in the body | chunk-processor, phased-planner, context-preservation, incremental-refactorer, design-chunker, refining-gate, architect-and-adrs, implementation-planner, issue-triage, memory-librarian | Move to body `## Metadata` / `## Dependencies` sections |
| `marketplace-contributor.agent.md` missing `type: agent`; PHASE 4 says update `contributes` array — contradicts flat `agents`/`skills` keys | asset-builder agent + spec | Fix spec + agent to flat keys only |
| marketplace.json example in agent spec uses `path` + `name@publisher`; spec says `source` + simple name | asset-builder agent + spec | One convention: `source` + simple name |
| `agent-safety-gate/SKILL.md` description references "SKILLS-SPECIFICATIONS.md" | safety-gates skill | Fix description |
| Orchestrated-only agents visible in VS Code dropdown (the original annoyance) | context-preservation, design-chunker, refining-gate | Add `user-invocable: false` |

**Canonical frontmatter schema** (to be written into `ASSETS-SPECIFICATIONS.md`, and enforced by the asset-builder agent from now on):

- **Agents** — frontmatter carries only VS Code-native fields: `name` (required, kebab-case, matches filename), `description` (required), `usage` (required: direct|hybrid|orchestrated), `status` (required: draft|ready), `created` (required), plus optional `tools`, `model`, `reasoning-effort`, `argument-hint`, `user-invocable`, `disable-model-invocation`. All repo-internal metadata (`category`, `dependencies`, `skills`, `knowledgePacks`, VRAM budgets) goes in a body `## Metadata` table / `## Dependencies` section.
- **Skills** — frontmatter carries `name` (required, matches directory) + `description` (required) only. Repo-internal metadata (`usage`, `status`, `created`, `category`, `dependencies`, `knowledgePacks`) goes in a body `## Metadata` table. Required body sections: Title, `### Trigger Conditions` (machine-parseable table + Keywords line), Core Content.
- **Visibility rule**: `usage: orchestrated` ⇒ MUST also set `user-invocable: false`. The asset-builder enforces this pair automatically.
- **Skill-pinning rule**: every `usage: orchestrated` agent MUST list the skills it applies under `skills: [...]` in its body Dependencies. The asset-builder refuses to scaffold an orchestrated agent with no skill references unless the user explicitly confirms it is skill-free.
- The asset-builder agent (`asset-builder.agent.md`) gets its PHASE 3 validation updated to check this schema, and its intake questions stay as-is.

---

## Phase B — Finish the `asset-builder` rename (half-done today)

1. Rename `plugins/plugin-asset-builder/agents/marketplace-contributor.agent.md` → `asset-builder.agent.md`; update `name`, `description`, and all body references.
2. Replace `marketplace-contributor` → `asset-builder` in: `AGENTS.md`, `README.md`, `USAGE-GUIDE.md`, `plugins/plugin-asset-builder/plugin.json` (description still says "marketplace-contributor"), `plugins/plugin-asset-builder/README.md`, `playbooks/INDEX.md`, `playbooks/PHASE-06`.
3. Bump `plugin-asset-builder` version 0.1.0 → 0.2.0 in its `plugin.json` AND `marketplace.json` (MINOR: structural/rename).

---

## Phase C — Environment split: `main-orchestrator` → `local-orchestrator`

1. `git mv plugins/plugin-local-llm-core/skills/main-orchestrator` → `skills/local-orchestrator`; update `name: local-orchestrator` in `SKILL.md`.
2. **Scope its triggers to local mode**: change "ALWAYS runs first, on every request" to activate only when running a local/bounded-context model (or when the user invokes it explicitly). Document in the skill: *"In cloud setups, do not install this skill — the default agent + auto-detected skills are sufficient."*
3. Make its routing explicit: its body Dependencies lists the hidden subagents it routes to (`chunk-processor`, `phased-planner`, …) AND the skills those subagents pin (`chunking-strategy`, `phased-planning`, …) — local models need the explicit chain, not just auto-detection.
4. Update references: `AGENTS.md`, root `README.md` (usage-modes table), `USAGE-GUIDE.md`, `plugins/plugin-local-llm-core/README.md`, and the `skills: [main-orchestrator]` fields in architect-and-adrs, implementation-planner, memory-librarian (these move to body Dependencies per Phase A4). (Version bump to 0.3.0 already handled in A1.)
---

## Phase D — Deduplicate: one canonical home per piece of knowledge

### D1. Existing assets — classification and dedup

| Asset | Now | Becomes | Action |
|---|---|---|---|
| `chunking-strategy` skill | skill | **skill (canonical chunking knowledge)** | Absorb design-chunker's manifest pattern + Strategy 3 |
| `chunk-processor` agent | hybrid agent duplicating chunking-strategy | **local-only subagent, hidden** (`usage: orchestrated`, `user-invocable: false`), pins `skills: [chunking-strategy]` | Strip duplicated strategy content; keep only the input/output contract. In cloud the skill auto-detects, no agent needed |
| `design-chunker` agent | orchestrated agent | **local-only subagent, hidden**, pins `skills: [chunking-strategy]` | Knowledge (manifest pattern, Strategy 3) moves into the skill; agent keeps only the doc-chunking procedure |
| `checkpoint-pattern` skill | skill | **skill (canonical checkpoint knowledge)** | Absorb context-preservation's session-init pattern + memory-librarian's asset-creation rules |
| `context-preservation` agent | orchestrated agent | **local-only subagent, hidden**, pins `skills: [checkpoint-pattern]` | Keep snapshot/bundle procedure; all format knowledge stays in the skill |
| `memory-librarian` agent | hybrid agent duplicating orchestrator's MemoryLibrarian method | **local-only subagent, hidden**, pins `skills: [checkpoint-pattern]` | The MemoryLibrarian method moves into the skill; agent keeps the compaction procedure |
| `diff-based-edit` skill | skill | **skill (canonical safe-edit knowledge)** | Absorb KP-002 refactoring patterns (or keep KP-002 as its reference) |
| `incremental-refactorer` agent | hybrid agent duplicating diff-based-edit + KP-002 | **local-only subagent, hidden**, pins `skills: [diff-based-edit]` | Keep the pass-based execution loop; safety patterns stay in the skill/KP-002 |
| `refining-gate` agent | orchestrated agent | **skill `design-readiness-gate`** (new, auto-detected on "let's code" / design→code transition) | Distinct from CHK-010: design-readiness = are the docs complete; CHK-010 = is the autonomous action safe. Cross-reference both |
| `bounded-context` skill | skill | **skill, unchanged** (local-flavored but harmless in cloud — model just has more headroom) | Minor: note it targets bounded contexts |
| `local-orchestrator` skill | main-orchestrator | **local-only orchestrator skill** (Phase C) | Remove its ConsistencyCheck method → becomes `consistency-check` skill (below) |
| `architect-and-adrs` agent | hybrid | **thin-layer workflow agent** (visible; cloud: design workflow, local: guided by local-orchestrator) | Keep procedure, move knowledge to skills (chunking, design-readiness) + TPL-adr reference |
| `implementation-planner` agent | hybrid | **thin-layer workflow agent** | Same treatment; depends on phased planning → keep a `phased-planning` skill |
| `phased-planner` agent | hybrid | **local-only subagent, hidden**, pins new **`phased-planning` skill** | Phase-decomposition/checkpoint knowledge moves to the skill; agent keeps the plan input/output contract |
| `issue-triage` agent | hybrid | **thin-layer agent** (visible; entry point for GitHub auto mode; also usable manually) | Keep, fix frontmatter, reference TPL-issue-triage-form |
| `agent-safety-gate` skill + CHK-010 | skill | **skill, unchanged** (the one safety gate both modes share) | Fix description |

Net effect on `plugin-local-llm-core`: **skills hold all knowledge** = `chunking-strategy`, `checkpoint-pattern`, `bounded-context`, `diff-based-edit`, `phased-planning`, `design-readiness-gate`, `consistency-check`, `local-orchestrator`. **Agents are thin and pin skills**: visible workflow agents = `architect-and-adrs`, `implementation-planner`, `issue-triage`; hidden local subagents (`usage: orchestrated` + `user-invocable: false`, each with `skills: [...]`) = `chunk-processor`, `design-chunker`, `context-preservation`, `memory-librarian`, `incremental-refactorer`, `phased-planner`. References stay under the relevant skills. Cloud installs get the skills only; local installs get skills + hidden subagents + local-orchestrator.

### D2. Planned playbook additions — reclassified (no new thin agents unless a workflow needs guidance)

| Planned (playbooks) | Phase | Becomes | Rationale |
|---|---|---|---|
| GH abstraction layer + MCP/CLI providers + registry | 04 | `plugins/plugin-github-integration/` with **one thin agent `github-integration-agent`** (visible, `direct`) + provider interfaces as `references/` files under a `github-integration` skill | This IS a case where a thin-layer agent is warranted: it guides the cloud auto workflow |
| `code-implementer` | 05 | **hidden orchestrated subagent** in github-integration plugin (`usage: orchestrated` + `user-invocable: false`), pins `skills: [diff-based-edit, phased-planning]` — invoked only by the workflow agent | procedure, not knowledge; skills pinned because even cloud agents benefit from explicit routing in long pipelines |
| `pr-reviewer` | 05 | **hidden orchestrated subagent**, pins `skills: [design-readiness-gate, consistency-check]` (refining-gate becomes the design-readiness skill) | procedure |
| `coverage-agent` | 05 | **skill `requirements-coverage`** (traceability matrix format is knowledge) | auto-detected when verifying work |
| `consistency-auditor` | 05 | **skill `consistency-check`** (already carved out of local-orchestrator in D1) | knowledge, shared local+cloud |
| `project-board-manager` | 06 | **folded into `github-integration-agent`** (board ops via ProjectProvider) — no separate agent | not enough substance for its own agent |
| WF-issue-lifecycle / adr-lifecycle / doc-refactor / repo-onboarding | 06 | **reference files** under a `skills/autonomous-workflow/` skill in plugin-github-integration; driven by `github-integration-agent` | workflows are data, not native components |
| PHASE-08 cleanup gate | 08 | path fix (A3) + remove NON-FUNCTIONAL block once Phase 5/6 assets exist | unchanged intent |

Playbook files get edited to match: `PHASE-04` targets the new plugin layout, `PHASE-05`/`PHASE-06` use the classifications above, all `orchestration/`+`catalog.json` references removed.

---

## Phase E — Docs final pass

- `README.md`: rewrite usage-modes table around the three-layer model (skills / thin agents / hidden local subagents); fix asset names.
- `USAGE-GUIDE.md`: fix install paths (A3), remove phantom plugins (A2), document "hiding subagents" = `user-invocable: false` (already standard), and add two dedicated chapters with recommendations — **"Local setup (local LLM)"**: install full `plugin-local-llm-core` (skills + hidden subagents + `local-orchestrator`) + `plugin-safety-gates` + `plugin-asset-builder`; **"Cloud setup"**: install `plugin-local-llm-core` skills only (skip `local-orchestrator` and the hidden subagents) + `plugin-github-integration` once it exists + `plugin-safety-gates` + `plugin-asset-builder`. Include a minimal-install table per mode.
- `AGENTS.md`: reflect new names, plugin list (real + planned), and the asset-builder trigger phrases.
- `CONTRIBUTING.md`: point at the canonical schema in A4; version-sync rule already there — now actually true.
- `playbooks/INDEX.md`: update phase table to the D2 classifications; add missing PHASE-07/PHASE-09 or renumber.

---

## Phase F — Verification checklist

- [ ] `plugin.json` version == `marketplace.json` version == plugin README version, for all 3 plugins
- [ ] No references to `plugin-software-engineering`, `plugin-github-integration` (as existing), `assets/`, `catalog.json`, `orchestration/`, `SKILL-workflow-orchestrator`, `marketplace-contributor`, `main-orchestrator` anywhere (`grep -ri`)
- [ ] Every `.agent.md` and `SKILL.md` validates against the canonical schema in A4
- [ ] Every `usage: orchestrated` agent also has `user-invocable: false`, lists `skills: [...]` in its body Dependencies, and none has `disable-model-invocation: true`
- [ ] VS Code dropdown shows only: asset-builder, architect-and-adrs, implementation-planner, issue-triage (+ github-integration-agent after Phase D2)
- [ ] `ASSETS-SPECIFICATIONS.md` and `asset-builder.agent.md` agree on: flat `agents`/`skills` keys, `source`+simple-name in marketplace.json, frontmatter schema, visibility rule, skill-pinning rule
- [ ] Playbooks reference only real/planned paths per D2

## Decisions recorded (from review)

- Local mode keeps its custom agents as hidden subagents that pin skills via `skills: [...]` (see principles + D1).
- USAGE-GUIDE gets dedicated **Local setup** and **Cloud setup** chapters with recommended install lists (Phase E).
- `plugin-local-llm-core` versions jump straight to **0.3.0** (A1); no intermediate 0.2.0 alignment.
