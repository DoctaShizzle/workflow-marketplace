# Template: Design Document Skeleton

Use this template for any brainstorm, design document, or structured idea capture. Works for software architecture, game design, product specs, mod concepts — anything that benefits from written exploration across multiple threads.

---

# [Project Name]

**Status:** Brainstorm | Draft | Approved  
**Last Updated:** YYYY-MM-DD  

*(Structure emerges during brainstorming — sections are optional templates you can adapt or drop)*

## Table of Contents (fill as you go)

```
1. Core Idea / Vision
   - One-sentence summary
   - What problem does this solve? (or: what experience does this create?)
   
2. Scope & Boundaries
   2.1 What's IN scope
   2.2 What's OUT of scope
   
3. Key Components / Features
   3.1 [Component A]
     - Purpose (what it does)
     - How it connects to other pieces
     - Any reference, inspiration, or example
   3.2 [Component B]
     - ...
   
4. Structure / System Design
   *(Adapt this section to your domain)*
   
   For software: components, data models, APIs, infrastructure
   For a game: levels, mechanics, progression, art direction
   For a mod: what it changes, how it fits the base game, dependencies
   For a product: user flows, value proposition, market fit
   
5. Key Design Decisions
   - [Decision] → [Rationale]
   - [Decision] → [Rationale]
   
6. Constraints
   - Technical limits (hardware, engine, tools)
   - Timeline or resource constraints
   - Known technical risks

7. Open Questions
   - [Unresolved items with impact if left unresolved]

8. Alternatives Considered
   - [Rejected approaches + brief rationale]
   
9. Appendices / References
   - Links, images, reference docs
```

## Section Fill-In Guide

Each section gets its own chunk of content across threads. Write in whatever style feels natural — bullet points, prose, ASCII diagrams. The goal is capturing ideas, not perfect formatting.

### What to include per topic:

| Element | Why It Matters |
|---------|---------------|
| **Purpose** | One sentence — what does this piece do or create? |
| **Scope** | In/out boundaries — what's adjacent but excluded? |
| **Dependencies** | What it needs from others, and what depends on it |
| **Key decisions + rationale** | So future-you remembers why choices were made |
| **Open questions** | Separated from resolved items so they're actionable |

### Style Notes

- Bullet points > paragraphs for scannability later.
- ASCII diagrams are fine — rough layouts beat no visuals.
- Sections can be unbalanced. Some topics need 3 lines; others need pages.
- Cross-reference by section number or heading: "see Section 4.2"

## Thread Handoff Template

When closing a thread with incomplete work, paste this into your next thread's opening message:

```markdown
=== THREAD HANDOFF ===
Project: [name]
Date: YYYY-MM-DD HH:MM

## Completed
| Section | Status | Notes |
|---------|--------|-------|
| 1. Vision | Done | Brainstorm notes written |
| 3.1 Feature A | Draft | Bulleted, needs detail |

## Decisions Made
1. [decision] → rationale

## Pending
| Section | Priority | Blocks On | Status |
|---------|----------|-----------|--------|
| 4.x | High | Section 3 done | Not started |

## Open Questions
1. [question] — blocks on: [dependency]

## Next Session Priority
1. [ ] First item to tackle
2. [ ] Second item  
=== END ===
```
