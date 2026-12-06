---
name: brainstorming-strategy
description: "Core logic skill: Structured creativity frameworks for ideation, option generation, and creative problem-solving. Can be loaded directly for brainstorming sessions, or orchestrated by agents like design-studio."
---

# Skill: Brainstorming Strategy

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Orchestration |
| Dependencies | None for standalone brainstorming. Design Studio may pass the result to design-documentation. |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "brainstorm", "ideas for", "how could we" | Activate structured ideation framework |
| User presents a vague problem or opportunity | Apply creativity frameworks to generate options |
| User says "what if", "possible solutions", "creative approaches" | Trigger option generation |
| Multi-stakeholder input needed | Use brainwriting for silent idea collection |
| Complex problem with no obvious solution | Apply SCAMPER framework |
| User is exploring alternatives | Generate and evaluate multiple options |

**Keywords:** `brainstorm`, `ideas`, `creative`, `what if`, `how could we`, "possible solutions", "creative approaches", `SCAMPER`, `mind map`, `brainwriting`

## Purpose
Provide structured creativity frameworks that help generate, evaluate, and select from multiple options during the early stages of design. Ensures systematic exploration of possibilities rather than jumping to the first solution.

## When to Use
- Starting a new project or feature with unclear direction
- Facing a complex problem with multiple potential solutions
- Need to explore creative alternatives
- Multi-person collaboration on idea generation
- Any situation where "we need ideas" is stated

## Creativity Frameworks

Before choosing a technique, agree on the decision to make and what would count
as a useful outcome. Ask about the largest unknown first; defer questions that
depend on its answer. If the user has already supplied a constraint, use it
rather than asking again.

Compare viable options against those constraints, including keeping the current
approach. Distinguish observed facts from assumptions. End with the preferred
option (or why the choice remains open), its main trade-off and the cheapest
next step that could disprove an important assumption. A chat summary is enough
unless the user asks for a design artifact.

### Framework 1: SCAMPER
**Best for:** Improving existing solutions or generating variations

**Template:**
```
For [existing concept/idea]:
- **Substitute:** What can be replaced? (components, materials, processes)
- **Combine:** What can be merged with something else?
- **Adapt:** What can be borrowed from other domains?
- **Modify:** What can be changed (shape, size, form, function)?
- **Put to another use:** What else can this be used for?
- **Eliminate:** What can be removed?
- **Reverse:** What if we did the opposite?
```

**Example for Factorio:**
```
Existing: Manual ore smelting
- Substitute: Manual insertion → Automated inserters
- Combine: Smelter + Assembler into single entity
- Adapt: Real-world blast furnace → Electric furnace
- Modify: Fixed recipe → Configurable recipe
- Put to another use: Smelter for trash → Recycling facility
- Eliminate: Need for manual fuel insertion
- Reverse: Ore goes to smelter → Smelter goes to ore
```

### Framework 2: Mind Mapping
**Best for:** Visual exploration of related concepts

**Structure:**
```
Central Topic: [Main idea]
  ├── Branch 1: [Category/Aspect]
  │   ├── Sub-branch 1.1
  │   ├── Sub-branch 1.2
  │   └── Sub-branch 1.3
  ├── Branch 2: [Category/Aspect]
  │   ├── Sub-branch 2.1
  │   └── Sub-branch 2.2
  └── Branch 3: [Category/Aspect]
```

**Example for Factorio Mod:**
```
Central: Ore Processing Automation
  ├── Inputs
  │   ├── Raw ore
  │   ├── Fuel (coal, etc.)
  │   └── Power
  ├── Processing
  │   ├── Smelting
  │   ├── Crafting
  │   └── Transport
  └── Outputs
      ├── Plates
      ├── Ingots
      └── Intermediate products
```

### Framework 3: Brainwriting
**Best for:** Silent idea generation in group settings (or sequential solo sessions)

**Rules:**
1. Each participant (or session) writes down 3-5 ideas silently
2. Pass ideas to next participant/session for expansion
3. No discussion until all rounds complete
4. Repeat for 3-4 rounds
5. Then discuss and consolidate

**Example:**
```
Round 1 (Initial ideas):
- Idea 1: Automated smelting line
- Idea 2: Ore sorting facility
- Idea 3: Mobile processing unit

Round 2 (Expansions):
- Idea 1a: With circuit-controlled throughput
- Idea 1b: With buffer chests
- Idea 2a: With priority sorting
- Idea 3a: On rails
- Idea 3b: With drone delivery
```

### Framework 4: Reverse Thinking
**Best for:** Identifying potential problems and generating innovative solutions

**Approach:**
1. Start with the assumption that the project will fail
2. List all reasons it could fail
3. For each reason, ask: "How can we prevent this?"
4. These prevention methods become creative solutions

**Example:**
```
Assumption: The ore processing mod will fail

Reasons it could fail:
1. Too slow → Solution: Parallel processing lines
2. Too complex → Solution: Modular, plug-and-play components
3. Not scalable → Solution: Configurable throughput
4. Balancing issues → Solution: Adjustable difficulty settings

Creative Solutions:
- Parallel processing with modular, configurable components
- Plug-and-play design with adjustable settings
```

### Framework 5: Morphological Analysis
**Best for:** Systematic combination of attributes

**Steps:**
1. Identify key attributes/dimensions of the problem
2. List possible values for each attribute
3. Systematically combine values across dimensions

**Example for Factorio Factory:**
```
Attributes and Values:
├── Transport Method: [Belts, Bots, Trains, Drones]
├── Layout: [Linear, Circular, Grid, Modular]
├── Control: [Manual, Circuit, Logic, AI]
└── Scale: [Small, Medium, Large, Mega]

Possible Combinations:
- Belts + Linear + Circuit + Medium
- Bots + Modular + AI + Large
- Trains + Grid + Logic + Mega
```

## Output Format

For a quick decision, summarize the options, trade-off and next experiment in chat. For a Design Studio handoff, use the **Idea Matrix**:

```markdown
## Idea Matrix: [Topic]

### Generated Options
| ID | Idea | Category | Complexity | Novelty |
|----|------|----------|------------|---------|
| 001 | Automated smelting with inserters | Transport | Low | Medium |
| 002 | Combined smelter-assembler building | Processing | Medium | High |
| 003 | Mobile processing on rails | Mobility | High | High |

### Evaluation Criteria
- **Feasibility:** Can it be implemented within constraints?
- **Impact:** How much does it solve the problem?
- **Novelty:** How innovative is it?
- **Complexity:** Implementation difficulty
- **Risk:** Potential downsides

### Top Candidates
1. **Option 002** - Combined building (Score: 8.5/10)
   - Rationale: High impact, medium complexity, good novelty
   
2. **Option 001** - Automated inserters (Score: 7.5/10)
   - Rationale: Low complexity, proven pattern

### Decision Log Entry
See design-documentation skill for integrating into historical log.
```

## Integration Points
- **design-documentation:** Capture the decision when producing a design artifact
- **design-orchestration:** Brainstorming is typically Phase 1 of design workflow
- **requirement-elicitation:** Brainstormed options may reveal new requirements

## Quality Metrics
- [ ] Method and number of options suit the decision
- [ ] Each option has pros/cons analysis
- [ ] Options scored against evaluation criteria
- [ ] Next experiment identified; decision log updated if requested
