---
name: design-orchestration
description: "Core logic skill: End-to-end design workflow from vague idea to implementation-ready specification. Can be loaded directly for design work, or orchestrated by agents like design-studio. Environment-agnostic - works in both local and cloud modes."
usage: hybrid
---

# Skill: Design Orchestration

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Orchestration |
| Dependencies | [brainstorming-strategy, requirement-elicitation, design-documentation, templates, checkpoint-pattern, chunking-strategy] |
| KnowledgePacks | [KP-001] (constraints in `../core-constraints/references/KP-001.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "design X", "plan Y", "architecture for" | Activate full design workflow |
| User presents a vague idea that needs development | Guide through design phases |
| User says "brainstorm architecture", "let me plan" | Start with brainstorming phase |
| Multi-phase task detected | Apply phased planning with design focus |
| User is moving from concept to implementation | Ensure readiness validation |
| Design document creation/editing detected | Apply structured design process |

**Keywords:** `design`, `plan`, `architecture`, `brainstorm architecture`, "let me plan", "design workflow", "from idea to design", `design process`

## Purpose
Guide users through a **structured, repeatable design process** from vague initial idea to implementation-ready specification. Ensures all critical aspects are considered, decisions are documented, and the design is validated before implementation begins. Works identically in both local and cloud modes.

> **⚠️ Environment-agnostic:** This skill is designed for **both local and cloud LLMs**. Unlike local-orchestrator (which is local-only), this skill relies on auto-detection and does not require hidden subagents.

## When to Use
- Starting any design work (features, systems, architectures)
- Refining a vague idea into concrete plans
- Need structured guidance through design phases
- Moving from brainstorming to implementation
- Any multi-session design effort

## Design Phases

The design process follows **6 structured phases**. Each phase builds on the previous one, with explicit checkpoints between phases.

---

### PHASE 1 - SCOPE
**Purpose:** Define the boundaries and context for the design work

**Behavior:**
1. **Identify the core problem** - Extract the essential need from the user's request
2. **Define architectural domains** - Identify which systems/components are affected
   - Example for Factorio: Entity system, Transport system, Crafting system
3. **List known vs. open decisions** - Separate settled choices from exploration needed
4. **Clarify scope** - Ask: "Should I keep this focused on [X], or does it include [Y] and [Z]?"
5. **Check for broad scope** - If the request spans multiple domains, propose chunking

**Output:**
- Clear problem statement
- Defined scope boundaries
- List of architectural domains involved
- Initial open questions

**Exit Criteria:**
- [ ] Problem statement is clear and testable
- [ ] Scope boundaries are explicitly defined
- [ ] Stakeholders are identified (even if just "me")
- [ ] Known constraints are documented

---

### PHASE 2 - BRAINSTORM (Optional but Recommended)
**Purpose:** Generate multiple approaches before committing to one

**Behavior:**
1. **Route to brainstorming-strategy skill** - Apply creativity frameworks
2. **Generate options** - Use SCAMPER, Mind Mapping, or other frameworks
3. **Evaluate options** - Score each option against criteria:
   - Feasibility (can it be implemented?)
   - Impact (does it solve the problem?)
   - Novelty (how innovative?)
   - Complexity (implementation effort)
   - Risk (potential downsides)
4. **Select top candidates** - Identify 2-3 most promising options

**Output:**
- List of generated options with evaluation
- Top 2-3 candidates for further exploration
- Rationale for each candidate

**Exit Criteria:**
- [ ] At least 3 distinct approaches considered
- [ ] Each option has pros/cons analysis
- [ ] Top candidates identified with rationale

**Integration:** Routes to `brainstorming-strategy` skill for framework application.

---

### PHASE 3 - REQUIREMENTS
**Purpose:** Systematically gather and document what's needed

**Behavior:**
1. **Route to requirement-elicitation skill** - Gather functional and non-functional requirements
2. **Identify stakeholders** - Who is affected by this design?
3. **Capture constraints** - Technical, business, legal, physical limitations
4. **Define success criteria** - How will we know the design is good?
5. **Prioritize requirements** - Use MoSCoW (Must, Should, Could, Won't)

**Output:**
- Structured requirements document
- Stakeholder analysis
- Constraint list
- Success criteria

**Exit Criteria:**
- [ ] All stakeholder groups identified
- [ ] Functional requirements have acceptance criteria
- [ ] Non-functional requirements have measurable targets
- [ ] Constraints documented with impact analysis

**Integration:** Routes to `requirement-elicitation` skill for structured gathering.

---

### PHASE 4 - STRUCTURE
**Purpose:** Create the high-level architecture and document structure

**Behavior:**
1. **Define document structure** - Propose sections for the design document
2. **For each section** - Provide 1-line description of content
3. **Map requirements to sections** - Ensure all requirements have a place
4. **Identify cross-references** - Note dependencies between sections
5. **Ask which section to start with** - Let user choose the entry point

**Output:**
- Table of contents with descriptions
- Section-by-section outline
- Cross-reference map

**Exit Criteria:**
- [ ] Complete document structure proposed
- [ ] All requirements mapped to sections
- [ ] Cross-references identified
- [ ] User has selected starting section

---

### PHASE 5 - ITERATIVE SECTION EXPANSION
**Purpose:** Work through each section in detail

**Behavior (for each section):**
1. **Focus on one section only** - Bounded context (see bounded-context skill)
2. **Apply relevant constraints** from KP-001:
   - Max files per task: 5
   - Max lines per file edit: 200
   - Max requirements per list: 8
3. **If section exceeds limits** - Suggest saving to MD file
4. **If cross-references needed** - Note them explicitly in the document
5. **When user indicates readiness** - Move to next section

**Output:**
- Detailed content for each section
- Cross-references to other sections
- Checkpoints between sections (see checkpoint-pattern)

**Exit Criteria:**
- [ ] Each section is complete and self-contained
- [ ] Cross-references are documented
- [ ] Section stays within context bounds

**Integration:** References `bounded-context` and `checkpoint-pattern` skills.

---

### PHASE 6 - READINESS CHECK
**Purpose:** Validate that the design is complete and ready for implementation

**Behavior:**
1. **Route to design-readiness-gate skill** - Run completeness validation
2. **Check structural completeness** - No empty sections/headings
3. **Check component completeness** - Every component has purpose, interface, dependencies
4. **Check decision completeness** - Every decision has rationale and alternatives considered
5. **Check contract completeness** - All interfaces have parameters, return types, error modes
6. **List specific gaps** - If any criterion fails, name the exact missing pieces
7. **If complete** - Transition to implementation workflow

**Output:**
- Readiness report with pass/fail status
- List of gaps (if any)
- Next steps recommendation

**Exit Criteria:**
- [ ] All design decisions are documented
- [ ] All interfaces are defined (parameters, return types, error modes)
- [ ] Data model is complete (types, fields, relationships)
- [ ] If gaps exist: named specifically and prioritized
- [ ] If complete: ready for implementation

**Integration:** Routes to `design-readiness-gate` skill for validation.

---

## Integration with Documentation

**Critical:** All design work MUST use `design-documentation` skill's structured format.

**Document Structure (via design-documentation):**
```
# [Project] Design Document

## Decision Log
### [Date] - [Decision Title]
- Context: [Problem being solved]
- Options Considered: [List with pros/cons]
- Decision: [Chosen option]
- Rationale: [Why this option]
- Consequences: [Expected impacts]
- Related Decisions: [Links]
```

**design-orchestration ensures:**
- Every phase's output is captured in the decision log
- All decisions have explicit rationale
- Cross-references between decisions are maintained
- Historical evolution is preserved

---

## Integration with Existing Skills

| Skill | Integration Point |
|-------|-------------------|
| `brainstorming-strategy` | Phase 2: Option generation |
| `requirement-elicitation` | Phase 3: Requirement gathering |
| `design-documentation` | All phases: Structured logging |
| `templates` | Phase 4: ADR and design doc templates |
| `checkpoint-pattern` | Between phases: State persistence |
| `chunking-strategy` | If scope too large: Split into chunks |
| `bounded-context` | All phases: Context boundary enforcement |
| `design-readiness-gate` | Phase 6: Readiness validation |

---

## Multi-Session Workflow

**When resuming a design session:**
1. **Load checkpoint** from `checkpoint-pattern` skill
2. **Summarize current state** for user:
   ```
   "You were working on [Project Name]
    Current Phase: [Phase Name]
    Active Section: [Section Name]
    Open Questions: [List]
    Next: [Next action]"
   ```
3. **Offer to resume** at the exact point where work stopped

**Checkpoint includes:**
- Current phase
- Completed sections
- Open questions
- Next steps
- Design decisions made so far

---

## Cloud-Specific Guidance

**For cloud models (GPT, Opus, Luna, etc.):**
- All phases work identically - no special handling needed
- Cloud models can hold more context, so:
  - Larger sections can be processed in one pass
  - More cross-references can be maintained in memory
  - Fewer checkpoints needed between sections
- However, **still respect KP-001 constraints** for safety

**Recommended cloud adjustments:**
- Section size: Can be larger (up to model's context limit)
- Cross-references: Can maintain more in memory
- Checkpoint frequency: Can be less frequent (every 5-7 sections vs. every 3)

---

## Quality Metrics

- [ ] All 6 phases are explicitly addressed
- [ ] Each phase has documented exit criteria
- [ ] Decisions are logged with rationale
- [ ] Requirements are traced to design elements
- [ ] Document structure is clear and logical
- [ ] Cross-references are explicitly noted
- [ ] Checkpoints created between major phases
- [ ] Readiness validation passes before implementation

---

## When NOT to Use This Skill

- Simple single-file changes (use diff-based-edit directly)
- Debugging a specific error (use debugging tools)
- Syntax help or library API questions
- Any task that can be completed in one bounded response
