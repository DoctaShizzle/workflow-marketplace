---
name: phased-planning
description: "Core logic skill: Method for decomposing large tasks into phased execution plans with checkpoints. Can be loaded directly for planning, or orchestrated by agents like phased-planner."
---

# Skill: Phased Planning

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Orchestration |
| Dependencies | [chunking-strategy, checkpoint-pattern, markdown-quality-gate] |
| Knowledge Packs | [KP-001] (constraints in `../core-constraints/references/KP-001.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Chunk-processor output has >5 chunks | Requires phased decomposition |
| Task involves architectural decisions (multiple valid approaches) | Use phased planning for option evaluation |
| Any chunk depends on a prior chunk's OUTPUT (not just input) | Phase boundaries needed |
| User mentions "step by step", "phased", "incremental" | Auto-detect phased planning intent |
| GitHub milestones defined | Map milestones to phases |
| PR requires multi-step deployment | Create phase per deployment step |
| Cross-service changes | Phase by service dependency order |

**Keywords:** `phase`, `step by step`, `phased planning`, `incremental`, `multi-phase`, "phase decomposition", "milestone", "deployment phase"

## Purpose
Decompose large tasks into phased execution plans with explicit checkpoints, state transfers, and validation gates. Ensures large tasks survive across limited memory sessions and each phase stays within local-LLM context limits.

## When to Use

- Any chunk-processor plan with >5 chunks
- Cross-chunk dependencies exist
- User wants a structured, multi-phase approach

## Phased Decomposition Workflow

### Step 1 — Requirement Mapping

1. Assign stable IDs to explicit user requirements and capture relevant implicit requirements.
2. Map each requirement to one or more chunks. Use an existing chunk plan if supplied; otherwise apply `chunking-strategy` directly. No local worker is required. Record the evidence expected for each chunk.
3. Map each requirement to the execution phase that implements it and, when needed, the phase that validates it. Keep a requirement-to-phase traceability matrix and resolve every uncovered requirement before proceeding.

### Step 2 — Phase Decomposition

4. Inventory the chunks, their requirement IDs, and their dependencies. Assign every chunk to a primary execution phase; call out any chunk intentionally reused across phases.
5. Group chunks in dependency order into bounded phases. State each phase's entry boundary (what must be true before it starts) and exit boundary (what it hands off).
6. For every phase, define:

   - **Objectives:** What the phase accomplishes.
   - **Chunks:** Which chunk IDs are performed in the phase.
   - **Prerequisites:** Inputs, decisions, completed phases, or workspace conditions required before starting.
   - **Outputs:** Files, decisions, test results, or other artifacts produced or changed.
   - **Exit criteria:** Observable checks that must pass before the phase is complete.

7. Describe state transfer at every boundary: what the next phase needs, where that state is recorded, and what remains open.

### Step 3 — Checkpoint Design

8. Insert an explicit checkpoint at every phase boundary, including the final handoff when work may be resumed later.
9. For each checkpoint, specify:

   - **Save:** Completed work, changed artifact paths, decisions and constraints, open questions, validation results, current phase, and next actions.
   - **Restore:** How to reload the snapshot and recover the listed files and decisions without overwriting unrelated work.
   - **Verify:** How to confirm the restored workspace and state match the snapshot before resuming.
   - **Rollback:** How to return to the last known-good checkpoint if the phase cannot be completed.

10. Use the repository's established checkpoint convention where one exists. Record the checkpoint location or state snapshot contents in the plan.

### Step 4 — Validation Gate Design

11. Define a pre-flight gate before each phase. Check that prerequisites and prior-phase exit criteria are satisfied, required inputs are available, and the workspace is safe to modify.
12. Define post-phase checks that verify outputs, exit criteria, and requirement coverage.
13. Specify failure behavior for every gate: stop before advancing, record the failed check and evidence, then remediate within the phase or mark the plan blocked. If recovery is needed, follow the checkpoint's rollback steps; never silently bypass a failed gate.

## Output Format
Return the execution plan as readable Markdown, not as a fenced YAML or JSON block. Use a short scope statement, tables for traceability and dependencies, and ordered phase sections with headings, bullets, and checklists.

If this workflow creates or edits a persisted Markdown plan or checkpoint file, invoke `markdown-quality-gate` on only those touched files before final handoff and report the gate status, scope, limitations, and any remaining diagnostics. Do not mark the handoff clean or complete if diagnostics remain or the gate is blocked. Markdown returned only in chat is not a touched file and does not change the required output format above.

Every plan must include:

1. **Requirement-to-phase traceability:** A table mapping each requirement ID to its chunks, implementation/validation phase or phases, and completion evidence.
2. **Chunk inventory:** A table listing each chunk's ID, summary, requirement IDs, dependencies, and assigned phase.
3. **Dependency map:** A table or indented list showing chunk and phase dependencies, including what each dependency enables.
4. **Ordered phase sections:** One section per execution phase. Each section states the phase boundary, objectives, chunks, prerequisites, outputs, verifiable exit criteria, pre-flight and post-phase validation gates, and failure behavior.
5. **Checkpoint and state transfer:** At each phase boundary, record what to save, how to restore it, how to verify the restore, how to roll back, and the state handed to the next phase.
6. **Overall rollback strategy:** State how to return to a known-good checkpoint while preserving work that does not belong to the failing phase.

Use the following example as a model; adapt its requirements, chunks, checks, and artifacts to the actual task.

## Example — Cursor Pagination for `GET /orders`

**Scope:** Add cursor-based pagination to `GET /orders` with deterministic ordering, bounded page sizes, tests, and updated endpoint documentation.

### Requirements-to-Phase Traceability

| Requirement | Chunks | Phase(s) | Completion evidence |
|-------------|--------|----------|---------------------|
| R1: A cursor continues after the last returned order, using deterministic ordering. | C1, C2, C3 | Phase 1 implements; Phase 2 verifies. | Contract and pagination tests confirm stable ordering and no duplicate orders across pages. |
| R2: `limit` is restricted to 1–100, and malformed cursors or limits return the documented client error. | C1, C2, C3 | Phase 1 implements; Phase 2 verifies. | Boundary and invalid-input tests pass. |
| R3: First-page, next-page, empty-result, and invalid-input behavior is covered by automated tests. | C3 | Phase 2 | All listed cases have passing automated tests. |
| R4: Endpoint documentation explains the cursor and limit behavior. | C4 | Phase 2 | Documentation matches the implemented contract. |

### Chunk Inventory

| Chunk | Work | Requirements | Depends on | Phase |
|-------|------|--------------|------------|-------|
| C1 | Define cursor semantics, deterministic ordering, limit bounds, and invalid-input behavior. | R1, R2 | — | Phase 1 |
| C2 | Implement cursor handling and limit validation in the endpoint/service. | R1, R2 | C1 | Phase 1 |
| C3 | Add automated tests for first page, next page, empty results, invalid input, and duplicate-free traversal. | R1, R2, R3 | C2 | Phase 2 |
| C4 | Update the endpoint documentation to match the contract. | R4 | C1, C2 | Phase 2 |

### Dependency Map

| Item | Depends on | Enables |
|------|------------|---------|
| C1 | — | C2 and C4 |
| C2 | C1 | C3 and C4 |
| C3 | C2 | Phase 2 completion |
| C4 | C1 and C2 | Phase 2 completion |
| Phase 1 | — | Phase 2 |
| Phase 2 | Phase 1 | Final verification and handoff |

## Phase 1 — Define and Implement Pagination

**Boundary:** Start after the repository, endpoint, and existing order sort key are identified. End when the contract is implemented and the focused implementation checks pass; hand those results to Phase 2.

**Objective:** Define the pagination contract and implement cursor handling and limit validation.

**Chunks:** C1 and C2.

### Prerequisites

- The `GET /orders` handler and its service/data access path are located.
- The existing ordering key and focused test command are identified.
- The starting workspace state is recorded so phase changes can be distinguished from unrelated work.

### Outputs

- A documented cursor/order/error contract.
- Endpoint/service changes that implement that contract.
- Focused implementation-check results and a list of changed files.

### Exit Criteria

- [ ] The contract specifies stable ordering, cursor meaning, the inclusive limit range, and invalid-input behavior.
- [ ] The implementation follows that contract and rejects out-of-range limits and malformed cursors.
- [ ] Focused implementation checks pass, and the changed-file list is recorded.

### Validation Gate

- **Before:** Confirm all prerequisites, the baseline workspace state, and the existing ordering key.
- **After:** Compare the implementation to the C1 contract and run the focused implementation checks.
- **If a check fails:** Stop Phase 1 completion, record the failing check and evidence, and remediate. If it cannot be resolved, save a blocked checkpoint and do not start Phase 2.

### Checkpoint — Phase 1 to Phase 2

- **Save:** C1 contract, changed-file list, decisions, open questions, check command/results, and remaining C3/C4 work.
- **Restore:** Reload the checkpoint and recover only the listed Phase 1 state; do not overwrite unrelated workspace changes.
- **Verify:** Confirm the contract and files match the snapshot, then rerun the focused implementation checks.
- **Rollback:** If Phase 1 cannot be completed, revert only Phase 1-owned changes to the recorded starting state and preserve unrelated edits.

**State transfer to Phase 2:** Provide the cursor contract, changed-file list, implementation-check results, and any unresolved questions. Phase 2 may start only after the Phase 1 gate passes.

## Phase 2 — Verify Behavior and Update Documentation

**Boundary:** Start from the verified Phase 1 checkpoint. End when R1–R4 have passing evidence and the final handoff checkpoint is saved.

**Objective:** Prove the pagination behavior with automated tests and document the user-visible contract.

**Chunks:** C3 and C4.

### Prerequisites

- The Phase 1 checkpoint restores and verifies successfully.
- C1 and C2 are complete, and no unresolved contract decision affects the tests or documentation.

### Outputs

- Automated tests for the required pagination scenarios.
- Updated endpoint documentation.
- Final validation results and a completed requirement-to-phase matrix.

### Exit Criteria

- [ ] Tests cover first page, next page, empty results, invalid limits/cursors, and duplicate-free traversal across pages.
- [ ] All focused tests pass.
- [ ] Documentation accurately describes cursor and limit behavior.
- [ ] Every requirement R1–R4 has recorded completion evidence.

### Validation Gate

- **Before:** Restore and verify the Phase 1 checkpoint; confirm the focused test target and all required inputs are available.
- **After:** Run the pagination tests, inspect the documentation against C1, and confirm the traceability matrix is complete.
- **If a check fails:** Stop the final handoff, record the failure, and remediate in Phase 2. If unresolved, mark the plan blocked and preserve a checkpoint rather than reporting completion.

### Checkpoint — Phase 2 Completion

- **Save:** Final changed-file list, requirement evidence, test command/results, documentation status, and any remaining issues.
- **Restore:** Reload the final snapshot before resuming follow-up work; restore only the recorded task state.
- **Verify:** Confirm saved artifacts are present and rerun the focused tests if the workspace changed after the checkpoint.
- **Rollback:** If Phase 2 changes must be undone, revert only Phase 2-owned changes and return to the verified Phase 1 checkpoint.

**State transfer to final handoff:** Report the completed requirements, output paths, validation results, and any remaining risks or blocked items.

### Overall Rollback Strategy

If a gate fails, stop progression and save the failure evidence. Return to the most recent verified checkpoint, reverting only changes owned by the failed phase and preserving pre-existing or unrelated work. Verify the restored state and rerun the relevant pre-flight checks before resuming. If the checkpoint cannot be restored or the gate still fails, mark the plan blocked and report the evidence instead of advancing.

## Safety Rules

1. NEVER produce a plan without explicit phase boundaries
2. ALWAYS include exit criteria for every phase
3. ALWAYS design state transfer between phases explicitly
4. ALWAYS include at least one validation gate before any implementation phase
5. If requirements >8, defer to local-orchestrator for RequirementsTraceability

## Quality Metrics

- Every requirement traced to at least one phase
- No phase has more than 3 dependencies on prior phases, unless the plan explains why
- Every phase has verifiable exit criteria
- State transfers and checkpoints are complete, restorable, and verifiable
- Every phase has a pre-flight gate, post-phase validation, and explicit failure behavior
