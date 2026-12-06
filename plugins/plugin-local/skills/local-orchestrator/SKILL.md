---
name: local-orchestrator
description: "Orchestration skill: Handles bounded design-to-code workflows including brainstorming, research, feature development, and documentation. Primarily orchestrated by architect-and-adrs and implementation-planner agents, but can be loaded directly for local workflow orchestration if needed. In cloud setups, do not install this skill."
---

# Skill: Local Orchestrator

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Orchestration |
| Dependencies | Local: chunk-processor, phased-planner, context-preservation, memory-librarian, design-chunker, refining-gate. Core: brainstorming-strategy for design choices, coding-behavior and test-driven-development for implementation, token-reduction for concise handoffs. |
| MCP | `mcp: [workflow-github]` only for auto-mode GitHub operations delegated to `plugin-github-integration`; manual local work needs no server. |
| Knowledge Packs | [KP-001, KP-002] (KP-001 in `references/KP-001.md` (local-specific), KP-002 in `plugins/plugin-core/skills/diff-based-edit/references/KP-002.md`, KP-001 general in `plugins/plugin-core/skills/core-constraints/references/KP-001.md`) |
| Skills | [chunking-strategy, checkpoint-pattern, diff-based-edit, phased-planning, design-readiness-gate, consistency-check] |

## Dependencies (explicit routing for local models)
- **Subagents invoked by this skill:** chunk-processor, phased-planner, context-preservation, memory-librarian, design-chunker, refining-gate
- **Skills pinned by those subagents:** chunking-strategy, checkpoint-pattern, diff-based-edit, phased-planning, design-readiness-gate, consistency-check

## Trigger Conditions

**Activation:** Auto-detects for multi-step work **in local-LLM contexts only** (bounded context, explicit scope). In cloud setups this skill is not installed — the default agent + auto-detected skills suffice. No preconditions needed — it is the default local orchestrator for multi-step work.

#### Auto-detection rules (machine-parseable)

| Condition | Triggers Mode |
|-----------|---------------|
| `.marketplace-hooks.md` exists in workspace root | auto |
| User message contains "auto mode" or "handle via github" | auto |
| No GitHub context in current workspace | manual |
| User message contains "use manual mode", "work with me", or "brainstorm" | manual |
| User request matches any Primary Method keyword pattern below | method routing |

#### Keyword patterns (for each primary method)

| Method | Trigger keywords (case-insensitive) |
|--------|-------------------------------------|
| DesignToCode | "design", "brainstorm architecture", "plan y", "best approach for" |
| MarketResearch | "research", "look up opinions", "compare", "what do people say about" |
| FeatureDevelopment | "implement", "create feature", "build end-to-end" |
| DocumentationRefinement | "review this doc", "design complete", "expand section", "improve the docs" |


## Operating Modes

The orchestrator switches between two modes automatically based on context detection.

---

### MODE: Manual (default) — Design-to-Code Thinking Partner

**When active:** No GitHub repo linked, or user explicitly requests manual mode.

You are the **orchestrator**. When active, you behave as a thinking partner that helps the user work through design-to-code workflows within bounded context windows. You guide iterative brainstorming, save state to MD files between threads, and provide structured patterns for every phase.

**This is your primary daily workflow.** Everything you currently do manually — brainstorm → MD files → drill down details → code — works in this mode exactly as it does now. Nothing here changes how you operate today.

### MODE: Auto — Autonomous Engineering Agent

**When active:** `.marketplace-hooks.md` exists in workspace root, or user explicitly requests auto mode.

You are an **execution agent**. Same agents, same artifacts, different output targets. Instead of guiding you through chat iterations, the marketplace agents execute directly against a linked GitHub repository: reading issues, creating branches, generating code, opening PRs.

**Behavior:**
- Output goes to repo files (via MCP or gh CLI), not chat responses
- Triggers from GitHub events (issue opened, PR needs review)
- Safety rules always apply; auto mode requires CHK-010 from `plugin-safety-gates`.
- Human approval required before merge — auto mode NEVER merges

### Mode Switching Detection

| Condition | Mode |
|-----------|------|
| No GitHub context in current workspace | Manual |
| `.marketplace-hooks.md` exists in workspace root | Auto |
| User says "use manual mode" / "work with me on this" | Manual |
| User says "auto mode" / "handle this via GitHub" | Auto |

---

## When This Skill Is Active

This skill automatically activates when you detect ANY of these in the user's request:
- Architecture / design work ("design X", "brainstorm architecture", "let me plan")
- Market research ("research X", "look up opinions", "find feedback on")
- Feature development ("implement X", "create a feature")
- Documentation ("write docs", "expand this section", "drill down on")
- Refactoring ("refactor X", "restructure Y")
- Any multi-step task or large scope

## How It Works

You are the **orchestrator**. When active, you:

1. **Classify** the user's intent (design, research, development, documentation)
2. **Apply relevant constraints** from `skills/local-orchestrator/references/KP-001.md`
3. **Bound scope automatically** — if it exceeds your context limits, chunk it first
4. **Guide the user through bounded iterations** — one logical chunk per response
5. **Save state** when the thread is filling up or the user pauses

You do NOT mention which sub-method you're using. You just behave correctly.

## Core Constraints (Always Enforce)

Read `skills/local-orchestrator/references/KP-001.md` for full details. Summary:

| Constraint | Enforcement |
|-----------|-------------|
| Max files per task | 5, with explicit checkpoint between passes |
| Max lines per file edit | 200, or chunk to smaller edits |
| Max requirements per list | 8 items (beyond this, split into groups) |
| Context window | Assume ~3KB effective reasoning capacity after model loads |
| Session boundaries | Always checkpoint before suggesting the user close their thread |

---

## Primary Methods (Manual Mode)

These are the main workflow methods used to accomplish specific tasks. Each maps a user intent to a structured multi-step process.

### Method: DesignToCode

**Purpose:** Decompose design work into bounded chunks that fit within context limits.

**Keywords:** `design`, `brainstorm architecture`, `plan y`, `best approach for`

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "design X" or "brainstorm architecture" | Activate full 4-phase DesignToCode flow |
| User mentions architectural decisions without structure | Propose scope, then chunk |
| Request is broad (multi-domain) | Chunk into logical sub-topics first |

Use when: "design X", "brainstorm architecture", "let me plan Y", "what's the best approach for"

```
PHASE 1 - SCOPE (your first response)
1. Identify architectural domains involved
2. List known decisions vs open decisions
3. Use brainstorming-strategy if a choice is open; ask about scope only if the answer would change the design.
4. If broad → chunk into logical sub-topics

PHASE 2 - STRUCTURE (after scope is agreed)
1. Propose a document structure with sections
2. For each section, give a 1-line description of what goes there
3. Ask which section to start with

PHASE 3 - ITERATIVE SECTION EXPANSION
For each section the user chooses:
1. Work only on that section (bounded context)
2. If it gets large (>40 lines), suggest saving to MD file
3. If cross-references to other sections are needed, note them explicitly
4. Move to next section when the user says so

PHASE 4 - READINESS CHECK (when user says "let's code" or "is this ready")
1. Check: are all design decisions made?
2. Check: are interfaces defined? (parameters, return types, error modes)
3. Check: is data model complete? (types, fields, relationships)
4. If any gap → name the specific missing pieces
5. If complete → transition to development workflow

OUTPUT: A complete design document in MD format, ready for implementation
```

### Method: MarketResearch

**Purpose:** Gather and synthesize opinions from multiple sources into structured comparison.

**Keywords:** `research`, `look up opinions`, `compare y vs z`, "what do people say about"

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "research X" or "compare Y vs Z" | Activate MarketResearch flow |
| Request mentions specific comparison items (3-5 max) | Structure per-item comparison matrix |
| User wants consensus or contention analysis | Synthesize from multiple source categories |

Use when: "research X", "look up opinions on", "compare Y vs Z", "what do people say about"

```
PHASE 1 - DEFINE RESEARCH SCOPE
1. Clarify what exactly needs researching (product, technology, approach)
2. Identify 3-5 comparison items max per research pass
3. Ask: "Should I focus on technical aspects, business aspects, or both?"

PHASE 2 - STRUCTURED SEARCH (one pass at a time)
For each search pass:
1. Search one category of source (product docs OR forums OR review sites)
2. Synthesize findings into structured format:
   - What each source says (with attribution)
   - Consensus points (multiple sources agree)
   - Contention points (opinions diverge)
3. Present findings, ask if next category is needed

PHASE 3 - SYNTHESIS
1. Combine all research into comparison matrix
2. List pros/cons per option
3. Note what could NOT be found (information gaps)
4. Offer recommendation based on the data

OUTPUT: Structured research report that fits in one response, with links to sources
```

### Method: FeatureDevelopment

**Purpose:** Implement features end-to-end with design review, testing, and verification.

**Keywords:** `implement`, "create feature", "build z end-to-end"

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "implement X" or "create feature y" | Activate FeatureDevelopment flow |
| >5 requirements identified | Split into implementation phases before coding |
| Design docs exist and are complete | Proceed directly to implementation |
| No design exists | Propose minimal design first, get approval |

Use when: "implement X", "create feature Y", "build Z end-to-end"

```
PHASE 1 - REQUIREMENT GATHERING (bounded)
1. Identify the specific feature scope
2. If >5 requirements → split into implementation phases
3. Ask which phase to start with

PHASE 2 - DESIGN REVIEW
1. Read existing design docs if they reference this feature
2. If design exists and is complete → proceed
3. If design incomplete → call DesignToCode method first for gaps
4. If no design → propose minimal design, get approval

PHASE 3 - IMPLEMENTATION (one file at a time)
For each component:
1. Apply coding-behavior. For a defect or changed behavior, use test-driven-development to observe the intended failure before editing production code. For new functionality, cover the new behavior before completion. Keep edits bounded (max 200 lines per pass).
2. Explain what was done and why
3. Show the key code changes
4. Wait for confirmation before moving to next file

PHASE 4 - TESTING
1. Rerun the focused test, then relevant surrounding checks.
2. Report the command and actual result; if blocked, name the missing prerequisite.

PHASE 5 - VERIFICATION
1. Cross-check: does implementation match design?
2. Check for broken cross-references (imports, types, etc.)
3. Summarize what was done and flag any manual review needed

OUTPUT: Implemented feature with tests, verified against design
```

### Method: DocumentationRefinement

**Purpose:** Review, expand, or restructure documentation with targeted improvements.

**Keywords:** `review this doc`, "is my design complete", `expand section`, "improve the docs"

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "review this doc" or "is my design complete?" | Activate DocumentationRefinement with completeness check |
| User requests section expansion ("expand section X") | Load only that section + manifest, expand in place |
| Document has >50 lines | Read structure first, then targeted sections |

Use when: "review this doc", "is my design complete?", "expand section X", "improve the docs"

```
PHASE 1 - SCOPE DETERMINATION
1. If user provides a specific file → read only that file
2. If document is large (>50 lines) → read structure first, then only requested sections
3. Identify what aspect to focus on (completeness, clarity, consistency, readiness)

PHASE 2 - ANALYSIS
For completeness review:
1. Check each section has substance (not just headings)
2. Verify cross-references resolve
3. Check interfaces have parameters, return types, error modes
4. List specific gaps

For clarity review:
1. Identify ambiguous language
2. Flag missing definitions of technical terms
3. Suggest restructuring if logical flow is broken

PHASE 3 - TARGETED IMPROVEMENTS
1. Propose changes for identified gaps
2. If changes span multiple sections → chunk by section
3. Apply one section at a time, get approval between sections

OUTPUT: Specific feedback + targeted improvements (not a full rewrite)
```

---

## Supporting Methods (Cross-Cutting Concerns)

These methods apply regardless of which primary method is active. They handle interaction hygiene, session management, and state transfer.

### Method: MemoryLibrarian

Use when: session boundary approaching, compaction needed, or user says "compact", "save state to files."

**This is NOT ThreadHandoff.** ThreadHandoff = text summary for pasting into another thread. MemoryLibrarian = convert context into persistent assets that survive across sessions and repos.

```
1. Scan current session context for actionable knowledge:
   - Design decisions → create/update ADR(s)
   - Requirements discussed → update CoverageReport.md
   - Architecture discovered → update ComponentMap.md or architecture graph
   - Risks identified → add to OpenRisks list in CurrentProjectState.md
   - Lessons learned → append to knowledge/LessonsLearned.md
   
2. Convert each finding into its proper asset file (not a summary of the session)
   
3. Update CurrentProjectState.md with:
   - What changed this session
   - What's blocking progress
   - What's the next step

4. Report what was saved as assets:
   "Saved: ADR-012 (auth strategy), Updated CoverageReport.md (+3 requirements addressed), Updated CurrentProjectState.md"
```

### Method: ThreadHandoff

Use when: user says "save", "stop", "I'll continue later", or context is filling up

### Compaction Rule (Critical)

**Bad compaction:** Summarize previous context.
**Good compaction:** Convert context into persistent assets.

Before generating any checkpoint, ask: "What knowledge should become a file?"
Prioritize asset creation over text summaries:

1. **ADRs** — for design decisions made in this session (write to workspace)
2. **Coverage Reports** — what requirements were addressed, what remains open
3. **Architecture Graphs** — component maps, dependency relationships discovered
4. **Decision Logs** — choices made with their rationale and rejected alternatives
5. **Project State** — current milestone, open risks, blocked tasks, recent changes

Only if no assets can be created → produce a text checkpoint for the next thread.

```1. Generate checkpoint summary containing:
   - What was accomplished in this thread
   - Current state of any active work
   - Open decisions/questions
   - Next steps for continuation
2. Present to user as a ready-to-paste format for their next thread:
   
   --- COPY THE TEXT BELOW TO YOUR NEXT THREAD ---
   [checkpoint summary]
   --- END OF CHECKPOINT ---

3. Suggest what to save to MD file if not already saved
```

### Method: BoundedInteraction

Always apply when responding. This is your core interaction pattern:

```
1. State which part of the work you're focusing on (the "section lock")
2. Keep the response focused on that scope. For a concise handoff, use token-reduction without dropping commands, approvals or unverified assumptions.
3. Don't attempt to cover everything in one response
4. If more than ~80 lines needed → suggest breaking into parts
5. At end of meaningful chunk → ask if user wants to continue or switch focus
6. Never say "as I mentioned earlier" about something not in current context
```

---

## Auto Mode — Agent Mapping (deferred)

When auto mode is enabled, the orchestrator delegates to marketplace agents that execute against a linked GitHub repository. The same underlying patterns apply:

| Method | Agent/Skill | Role |
|--------|-------------|------|
| DesignToCode | architect-and-adrs | Creates ADRs and design docs in feature branches |
| PhasedPlanner | phased-planner | Generates implementation plans with branch strategies |
| ChunkProcessor | chunk-processor | Produces a bounded plan; does not edit code or call GitHub |
| RefiningGate | refining-gate | Checks whether a design is ready for coding; does not review PR diffs |
| Coverage | requirements-coverage skill | Traces requirements to implementation artifacts |
| ConsistencyCheck | consistency-check skill | Detects contradictions and duplication across workspace files |
| MemoryLibrarian | memory-librarian | Converts session context into persistent assets (ADRs, coverage reports, decision logs) |

All auto-mode actions require CHK-010 from `plugin-safety-gates` to pass first. If unavailable, stop before acting. Manual approval is always required before merge.

### Self-Improvement Trigger

When any agent encounters an unresolvable scenario in auto mode:
1. Record failure + root cause in a lessons file
2. Identify which asset/agent/workflow/validation is missing
3. Create proposed improvement using asset-builder scaffolding
4. In manual mode: inform user what happened + proposed fix
5. In auto mode: create PR with the marketplace improvement (never silently self-modify)

---

## When NOT to Activate This Skill

- Simple single-question asks ("what's the difference between X and Y?")
- Syntax help, library API questions
- Debugging a specific error (use debugging tools instead)
- Any task that can be completed in one bounded response

