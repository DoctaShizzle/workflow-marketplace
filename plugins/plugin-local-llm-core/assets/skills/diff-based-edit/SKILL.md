---
id: SKL-004
name: diff-based-edit
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Safe file modification strategy that works within local LLM context limits. Ensures edits are precise, verifiable, and recoverable."
dependencies: ["SKL-003"]
knowledgePacks: []
---

# Skill: DiffBasedEdit

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Any file edit >50 lines | Apply isolated edit zone pattern |
| Editing files without full surrounding context | Use edit_spec with preserved_context |
| Multiple related changes across files | Follow multiple-file edit protocol |
| High-risk edits (config, infrastructure) | Add pre-check step before applying |

**Keywords:** `diff`, `edit`, `patch`, "safe change", `isolated edit`, `rollback`
id: SKL-004
name: DiffBasedEdit
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Safe file modification strategy that works within local LLM context limits. Ensures edits are precise, verifiable, and recoverable."
dependencies: [SKL-003]
knowledgePacks: []
---

# Skill: DiffBasedEdit

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Any file edit >50 lines | Apply isolated edit zone pattern |
| Editing files without full surrounding context | Use edit_spec with preserved_context |
| Multiple related changes across files | Follow multiple-file edit protocol |
| High-risk edits (config, infrastructure) | Add pre-check step before applying |

**Keywords:** `diff`, `edit`, `patch`, "safe change", `isolated edit`, `rollback`
id: SKL-004
name: DiffBasedEdit
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Safe file modification strategy that works within local LLM context limits. Ensures edits are precise, verifiable, and recoverable."
dependencies: [SKL-003]
knowledgePacks: []
---

# Skill: DiffBasedEdit

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Any file edit >50 lines | Apply isolated edit zone pattern |
| Editing files without full surrounding context | Use edit_spec with preserved_context |
| Multiple related changes across files | Follow multiple-file edit protocol |
| High-risk edits (config, infrastructure) | Add pre-check step before applying |

**Keywords:** `diff`, `edit`, `patch`, "safe change", `isolated edit`, `rollback`

## Purpose
Safe file modification strategy that works within local LLM context limits. Ensures edits are precise, verifiable, and recoverable.

## When to Use
- Any file edit >50 lines
- Editing files where you don't have full context of the surrounding code
- Multiple related changes across files

## The Pattern

### Step 1: Isolate the Edit Zone

Identify exact line range to modify. Include 3-5 lines before/after as anchor context.

```
BAD: "Replace all instances of 'UserService' with 'AuthService'"
GOOD: "At lines 42-89 in auth-service.ts, replace the class definition..."
      (show exact old text and new text)
```

### Step 2: State What Changes AND What Stays the Same

```yaml
edit_spec:
  file: "src/auth-service.ts"
  line_range: [42, 89]
  changes:
    - type: rename_class
      old_name: "UserService"
      new_name: "AuthService"
      rationale: "Reflects the component's actual responsibility"
  preserved_context:
    - "Lines 1-40 unchanged (imports)"
    - "Lines 90-150 unchanged (dependent functions)"
```

### Step 3: Verify Post-Edit Consistency

After each edit, check:
- [ ] No broken imports remain in the file
- [ ] No orphaned comments reference old names  
- [ ] Related functions still compile (if language supports this)
- [ ] Cross-file references are updated

## Multiple File Edits Protocol

When changes span >1 file:

```
Pass 1: Edit file A only
  ├─ Apply diff
  ├─ Verify consistency within file A
  └─ Checkpoint state

Pass 2: Edit file B only  
  ├─ Load checkpoint from Pass 1 (to maintain context)
  ├─ Apply diff
  └─ Verify cross-references to file A still valid

Final: Cross-reference check across all edited files
```

## Size Limits (Hard Constraints)

| Context | Max Lines | Why |
|---------|-----------|-----|
| Single pass edit | 200 lines | Beyond this, errors compound |
| Multi-pass total scope | N/A | Limited by checkpoint quality |
| Files per pass | 5 max | Each file needs ~1-2K context |

## When NOT to Use This Skill

- Renaming a single symbol everywhere (use IDE rename feature instead)
- Simple formatting changes (apply formatter directly)
- Adding new files with no dependencies (no diff needed, just create)
