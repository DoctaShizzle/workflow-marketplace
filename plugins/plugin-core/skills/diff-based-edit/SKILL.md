---
name: diff-based-edit
description: "Core logic skill: Safe file modification strategy that works within local LLM context limits. Can be loaded directly for file editing, or orchestrated by agents like incremental-refactorer."
usage: hybrid
---

# Skill: DiffBasedEdit

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Constraints |
| Dependencies | [markdown-quality-gate] |
| Knowledge Packs | [KP-002] (safe-refactoring patterns in `references/KP-002.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Any file edit >50 lines | Apply isolated edit zone pattern |
| Editing files without full surrounding context | Use edit_spec with preserved_context |
| Multiple related changes across files | Follow multiple-file edit protocol |
| High-risk edits (config, infrastructure) | Add pre-check step before applying |
| GitHub PR file changes | Apply safe edit protocol per file |
| Cross-repo file edits | Use separate passes per repository |
| Config file modifications | Add validation step before commit |

**Keywords:** `diff`, `edit`, `patch`, "safe change", `isolated edit`, `rollback`, "file edit", "change set"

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

### Final Markdown Quality Gate

After all edit passes, if the current workflow created or edited Markdown files, invoke `markdown-quality-gate` on exactly those paths before reporting completion. Exclude files that were only read and do not lint the whole repository. If any Markdown changes after the gate, rerun it. Report the status and touched-file scope; do not claim a clean result if diagnostics remain or validation is blocked. If no Markdown file was touched, report that the gate is not applicable.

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
