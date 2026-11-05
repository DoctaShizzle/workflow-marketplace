# Workflow: Design to Code

## Purpose
The primary workflow for your main work pattern: brainstorm → create design docs → drill down details → refine → code. Maps your exact workflow from MD file creation through implementation.

## Your Workflow Fit

```
You: "Let me design a microservice auth system"

Orchestrator picks WF-001 and executes:

PHASE 1 - Brainstorm (DesignChunker)
PHASE 2 - Create structure (PhasedPlanner + DesignChunker)  
PHASE 3 - Drill down sections (DesignChunker, focused mode)
PHASE 4 - Refine & review (RefiningGate)
PHASE 5 - Ready for code (RefiningGate passes → switch to coding phase)
```

## Phase Details

### Phase 1: Brainstorm

**Trigger:** User starts a new design topic or says "brainstorm"

**Agents:** DesignChunker (analysis mode only — no chunking yet, just scope identification)

**Steps:**
1. Identify architectural domains involved (frontend, backend, data, infra, security)
2. List the high-level components needed
3. Note key decisions that are already made vs open
4. Produce a skeleton outline with sections to fill in later

**Output:** Document skeleton with empty/placeholder sections

### Phase 2: Create Structure

**Trigger:** Skeleton outline is complete or user says "create structure"

**Agents:** PhasedPlanner + DesignChunker (structuring mode)

**Steps:**
1. PhasedPlanner creates the section plan
2. DesignChunker creates manifest for each top-level section
3. For each section: chunk into sub-sections if >10 headings

**Output:** Structured document with manifest, ready for drilling down

### Phase 3: Drill Down (repeated per section)

**Trigger:** User says "work on section X" or "drill down on Y"

**Agents:** DesignChunker (drill-down mode)

**Steps:**
1. Load only the target section via DesignChunker
2. Expand that section with details
3. Identify any cross-references to other sections that need filling
4. Update manifest with what was changed
5. Repeat for next section

**Output:** Completed document sections, one at a time

### Phase 4: Refine & Review

**Trigger:** User says "review this", "is this ready?", or "let's code"

**Agents:** RefiningGate + DocumentationDriller (gap analysis)

**Steps:**
1. RefiningGate checks all readiness criteria
2. If FAIL → report specific gaps and return to Phase 3
3. If PASS → document is ready for implementation phase
4. Generate transition plan for coding phase

**Output:** Readiness report + coded design if approved

### Phase 5: Transition to Code

**Trigger:** RefiningGate passes all criteria

**Agents:** ContextPreservation (save design state)

**Steps:**
1. Save checkpoint of the finalized design document
2. Generate implementation plan from the design
3. Switch to coding agents for implementation

## When This Workflow Fails

| Failure Mode | Mitigation |
|-------------|------------|
| User jumps between sections too fast | DesignChunker always loads manifest for anchor |
| Drilling down causes context overflow | BoundedContext skill enforces section locks |
| Cross-references break during editing | RefiningGate catches broken refs before coding |
| Design is incomplete when coding starts | RefiningGate gate prevents premature coding |
