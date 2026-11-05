# Knowledge Pack: Safe Refactoring Patterns

## Purpose
Collection of verified safe refactoring strategies for working with local LLMs on code changes. Prevents the common failure mode where large refactor operations produce broken or inconsistent output.

## Context Budget by Language

| Language | Lines Per Pass | Files Per Pass | Key Constraint |
|----------|---------------|----------------|----------------|
| TypeScript/JavaScript | 200 lines | 5 files | Import/export graph consistency |
| C# (.NET) | 200 lines | 3 files | Type signatures, partial classes |
| Python | 200 lines | 5 files | Dynamic typing makes cross-file harder to verify |
| Go | 150 lines | 3 files | Package boundaries must not be crossed per pass |
| Rust | 150 lines | 2 files | Borrow checker errors compound across files |

## Safe Refactoring Patterns

### Pattern 1: Rename-Then-Lookup (Not Simultaneous)

**Bad:** "Rename UserService to AuthService across all files" → model may miss some locations.

**Good:** 
```
Step 1: List ALL locations that need the rename (search first)
Step 2: Confirm the list with user
Step 3: Apply rename in PASS groups (max 5 files per pass)
        Pass A: files a,b,c
        Pass B: files d,e
Step 4: Run grep/search to verify no locations were missed
```

### Pattern 2: Signature-First Refactor

When changing function signatures, always do it in order of dependencies:

```
Order: leaf functions first → callers last

Before any signature change:
1. List all call sites (grep for function name)
2. Group by dependency depth:
   Depth 0: Functions with no internal calls being changed
   Depth 1: Functions that call depth-0 functions
   Depth N: All remaining callers
   
3. Apply changes in depth order (leaf → root)
4. Verify each layer before moving to next
```

### Pattern 3: Interface Evolution

When changing an interface/API contract:

```
Phase 1: Add new method/signature alongside old one (backward compatible)
Phase 2: Update all callers to use new API (incrementally)  
Phase 3: Remove old API after confirming no remaining references

Each phase is independent and checkable. Never skip ahead.
```

### Pattern 4: Import/Export Audit

After any multi-file refactor, run this audit:

```yaml
audit_checklist:
  imports:
    - "Verify all imports still resolve"
    - "Check for unused imports added during edit"
    - "Flag circular dependencies introduced"
  exports:
    - "Verify public API surface unchanged (unless intentionally changed)"
    - "Check barrel files re-export correctly"
  types:
    - "Type signatures match across all call sites"
    - "Generic/type parameter constraints still valid"
  compilation:
    - "Build succeeds in the target environment"
```

## Common Refactoring Anti-Patterns (Avoid These)

| Anti-Pattern | Why It Fails | Safe Alternative |
|-------------|--------------|------------------|
| "Replace X with Y everywhere" | Misses edge cases, partial matches | Search first → confirm list → apply in passes |
| Multi-file rename in one pass | Context overflow loses some locations | Group by dependency depth, pass per group |
| Changing interface + all callers at once | Inconsistent state if model drops some updates | Interface-first (add new), then callers, then cleanup |
| Refactoring beyond type signatures | Model can't infer runtime behavior | Stick to what types tell you; ask user about runtime |

## When to Stop Mid-Refactor

Stop and checkpoint when ANY of these occur:
- You've modified >5 files since the last checkpoint
- Any file has been changed by >200 lines
- Cross-references between edited files are incomplete
- The model starts saying "as I mentioned earlier" about something you didn't mention
- User notices any inconsistency
