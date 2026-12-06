---
name: requirement-elicitation
description: "Core logic skill: Systematic requirement gathering, analysis, and documentation. Can be loaded directly for requirement sessions, or orchestrated by agents like design-studio."
---

# Skill: Requirement Elicitation

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Constraints |
| Dependencies | [design-documentation, requirements-coverage, markdown-quality-gate]. Design-orchestration is a caller, not a prerequisite. |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "requirements for", "what do we need" | Start structured requirement gathering |
| User presents a problem without clear scope | Elicit and document requirements |
| User says "gather requirements", "stakeholders" | Activate stakeholder analysis |
| User mentions "success criteria", "constraints" | Capture non-functional requirements |
| User says "who cares about this", "who is affected" | Identify and analyze stakeholders |
| Multi-session design work with incomplete requirements | Flag gaps and prompt for elicitation |

**Keywords:** `requirements`, `gather requirements`, `stakeholders`, "success criteria", `constraints`, "what do we need", "who cares", `non-functional`, `functional`

## Purpose
Systematically identify, document, and validate requirements to ensure all design decisions are grounded in actual needs and constraints. Prevents scope creep, missed requirements, and implementation that doesn't solve the real problem.

## When to Use

- Starting a new project or feature
- Refining scope of existing work
- Identifying who is affected by a decision
- Validating that a design meets actual needs
- Any "we need X" or "this should do Y" statement

## Requirement Types

### 1. Functional Requirements

#### What the system should do

#### Template

```
FR-[ID]: [Brief description]
- **Description:** [Detailed description of functionality]
- **Priority:** Must have / Should have / Could have / Won't have (MoSCoW)
- **Stakeholders:** [Who benefits from this]
- **Dependencies:** [Other requirements this depends on]
- **Acceptance Criteria:** [How we know it's satisfied]
```

#### Example for Factorio

```
FR-001: Automated ore smelting
- Description: System should automatically smelt iron ore into iron plates
- Priority: Must have
- Stakeholders: Players, modders
- Dependencies: FR-002 (Power supply)
- Acceptance Criteria: 
  - 1 iron ore → 1 iron plate
  - Processing time < 5 seconds
  - Works with all ore types

FR-002: Power supply
- Description: System should consume power for operation
- Priority: Must have
- Stakeholders: Players
- Acceptance Criteria:
  - Consumes 100kW when active
  - Idle power < 10kW
```

### 2. Non-Functional Requirements

#### How the system should perform

#### Categories

- **Performance:** Speed, throughput, latency
- **Scalability:** Capacity, growth handling
- **Reliability:** Uptime, error handling
- **Usability:** User experience, learnability
- **Maintainability:** Code quality, documentation
- **Compatibility:** Integration with other systems

#### Template

```
NFR-[Category]-[ID]: [Brief description]
- **Category:** Performance / Scalability / Reliability / etc.
- **Description:** [Detailed description]
- **Metric:** [How it's measured]
- **Target:** [Acceptable value]
- **Priority:** Must / Should / Could
```

#### Example for Factorio Mod

```
NFR-PERF-001: Processing throughput
- Category: Performance
- Description: System should handle minimum ore input rate
- Metric: Items per second
- Target: > 10 items/sec per smelter
- Priority: Must

NFR-UX-001: Player learnability
- Category: Usability
- Description: New players should understand the mod
- Metric: Time to first successful use
- Target: < 10 minutes
- Priority: Should

NFR-REL-001: Error recovery
- Category: Reliability
- Description: System should handle input/output blockages
- Metric: Downtime duration
- Target: < 30 seconds
- Priority: Should
```

### 3. Constraints

#### Limitations that must be respected

#### Types

- **Technical:** Existing systems, platforms, standards
- **Business:** Budget, timeline, organizational
- **Legal:** Compliance, licensing, regulations
- **Physical:** Hardware, environment, resources

#### Template

```
CON-[Type]-[ID]: [Brief description]
- **Type:** Technical / Business / Legal / Physical
- **Description:** [Detailed description]
- **Impact:** [How it affects design]
- **Non-Negotiable:** Yes / No
```

#### Example

```
CON-TECH-001: Factorio mod API
- Type: Technical
- Description: Must use Factorio's Lua modding API
- Impact: Limits to Lua language, specific hooks
- Non-Negotiable: Yes

CON-BIZ-001: Development timeline
- Type: Business
- Description: Initial release within 3 months
- Impact: Limits feature scope
- Non-Negotiable: Yes
```

## Stakeholder Analysis

### Stakeholder Identification
```
| Role | Name/Group | Interest | Influence | Impact |
|------|-------------|----------|-----------|--------|
| Primary | Players | Fun gameplay | High | High |
| Primary | Mod users | Easy to use | Medium | High |
| Secondary | Modders | Extensible API | Medium | Medium |
| Secondary | Server admins | Performance | High | Medium |
```

### Stakeholder Interviews (for elicitation)

#### Template

```
Stakeholder: [Name/Role]
Date: [Date]
Interviewer: [Name]

**Context:**
- What is your role/relationship to this project?
- What are your main goals?

**Current State:**
- How do you currently solve this problem?
- What are the pain points?

**Requirements:**
- What do you need from this solution?
- What would make this a success?
- What would make this a failure?

**Constraints:**
- What limitations must we respect?
- What are your non-negotiables?

**Priorities:**
- What's most important to you?
- What can we trade off?
```

## Elicitation Techniques

### 1. The 5 Whys
**Purpose:** Find root causes and true requirements

#### Example

```
User: "We need faster ore processing"
1. Why? → "Because players get bored waiting"
2. Why? → "Because current processing is slow"
3. Why? → "Because we're using basic smelters"
4. Why? → "Because we haven't optimized"
5. Why? → "Because we don't know how"

True Requirement: "Need guidance on optimizing smelting speed"
```

### 2. Use Case Analysis
**Purpose:** Understand how the system will be used

#### Template

```
Use Case: [Name]
- **Primary Actor:** [Who initiates]
- **Secondary Actors:** [Who else is involved]
- **Preconditions:** [What must be true first]
- **Main Success Scenario:** [Step-by-step happy path]
- **Extensions:** [Alternative flows, error handling]
- **Postconditions:** [What's true after]
```

### 3. User Stories
#### Template

`As a [role], I want [feature] so that [benefit]`.

#### Examples

```
As a Factorio player, I want automated ore processing so that I don't have to manually insert items.

As a modder, I want a clean API so that I can extend the mod's functionality.

As a server admin, I want configurable performance settings so that I can optimize for my hardware.
```

## Output Format

### Requirements Document

```markdown
# Requirements Document: [Project Name]

**Version:** 1.0
**Date:** YYYY-MM-DD
**Author:** [Name]
**Status:** Draft / In Review / Approved

## Executive Summary
[1-2 paragraphs summarizing the project]

## Stakeholders
[Stakeholder analysis table]

## Functional Requirements
[List of FRs with full details]

## Non-Functional Requirements
[List of NFRs by category]

## Constraints
[List of constraints by type]

## Dependencies
[External dependencies, other systems]

## Assumptions
[Things we're assuming to be true]

## Open Questions
[Unresolved items that need clarification]

## Priority Matrix
| Requirement | Priority | Complexity | Risk | Value |
|-------------|----------|------------|------|-------|
| FR-001 | Must | Medium | Low | High |
```

If this requirements document is saved to or edited in a Markdown file, invoke `markdown-quality-gate` on only the file(s) created or edited by this workflow before handoff. Markdown returned only in chat is not a touched file. Report the gate status, exact scope, limitations, and remaining diagnostics; do not claim a clean handoff if diagnostics remain or validation is blocked.

## Integration Points

- **design-documentation:** Requirements should be logged in decision history
- **design-orchestration:** Requirements feed into design scope
- **requirements-coverage:** Validate implementation against requirements
- **bounded-context:** Ensure requirements fit within context limits

## Quality Metrics

- [ ] All stakeholder groups identified
- [ ] Functional requirements have acceptance criteria
- [ ] Non-functional requirements have measurable targets
- [ ] Constraints documented with impact analysis
- [ ] Requirements prioritized (MoSCoW)
- [ ] Traceability to design decisions established
