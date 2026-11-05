# Template: Thread Checkpoint

Save this when closing a thread. Paste it into your next thread's opening message to resume work seamlessly.

```markdown
=== PROJECT CHECKPOINT ===
Project: [project name]
Checkpoint created: YYYY-MM-DD HH:MM
Previous checkpoint: [link to prior or "initial"]

## Completed Work
### Sections Completed
| Section | File | Lines | Status |
|---------|------|-------|--------|
| X.1 | docs/architecture.md | 50-120 | Final |
| X.2 | docs/architecture.md | 121-200 | Draft |

### Decisions Made
1. [Decision] — Rationale: [brief rationale]

### Data Exported to MD File
- File: [path]
- Sections written: [list]
- Last saved section: [section name, line range]

## Pending Work
| Section | Priority | Blocks On | Status |
|---------|----------|-----------|--------|
| Y.1 | High | X.2 completion | Not started |
| Y.2 | Medium | Security review | Drafting |

## Open Questions (Need Answer/Research)
| Question | Why It Matters | Needed By | Status |
|----------|---------------|-----------|--------|
| [Question] | [impact of not knowing] | [who/how to resolve] | Unresolved |

## Key Constraints to Remember
1. [Hardware: 24GB VRAM means context budget ~3KB reasoning capacity per section]
2. [Domain-specific constraint]
3. [Budget/process constraint]

## Next Thread Priority
Top 3 items for the next session:
1. [ ] First item to tackle
2. [ ] Second item  
3. [ ] Third item (if time permits)

=== END CHECKPOINT ===
```
