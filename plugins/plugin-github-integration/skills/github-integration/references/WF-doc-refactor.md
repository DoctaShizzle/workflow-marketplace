# Workflow: Documentation Refactor

**WF-ID:** WF-doc-refactor  
**Status:** Ready  
**Owner:** github-integration-agent  
**Mode:** Auto + Manual

## Purpose

Defines the process for refactoring documentation to align with code changes, ensuring consistency between documentation and implementation. This workflow is triggered automatically when code changes affect documented behavior.

## Trigger Conditions

| Trigger | Mode | Action |
|---------|------|--------|
| PR contains code changes + doc changes | Auto | Validate doc updates match code changes |
| User requests "refactor docs for <feature>" | Manual | Run documentation refactor workflow |
| Code review identifies doc drift | Manual | Flag for documentation update |
| ADR approved with implementation implications | Auto | Generate doc update suggestions |

## Workflow Stages

### Stage 1: Identify Documentation Drift

**Input:** Code changes (diff) + existing documentation

**Process:**
1. Parse code diff to identify changed behaviors
2. Cross-reference with existing documentation:
   - README.md files
   - API documentation
   - Usage guides
   - Configuration files
3. Identify gaps where code and docs differ

**Output:** List of documentation drift issues

**Tools Used:**
- `github-integration` skill (RepositoryProvider for file access)
- `consistency-check` skill (for cross-file analysis)

---

### Stage 2: Classify Changes

For each drift issue, classify as:

| Classification | Severity | Action |
|---------------|----------|--------|
| **Breaking** | Critical | Must update docs before merge |
| **Behavioral** | High | Update docs before or with code |
| **Additive** | Medium | Update docs in same PR or follow-up |
| **Cosmetic** | Low | Update docs in follow-up PR |

**Classification Criteria:**
- **Breaking:** API changes, removed features, changed defaults
- **Behavioral:** Modified logic, different outcomes, new constraints
- **Additive:** New features, new parameters, new methods
- **Cosmetic:** Internal refactoring, performance improvements, bug fixes

---

### Stage 3: Generate Documentation Updates

**Process for each classification:**

#### Breaking Changes
1. Create new documentation sections for changed behavior
2. Deprecate old documentation
3. Add migration notes
4. Update all cross-references

#### Behavioral Changes
1. Update affected documentation sections
2. Add version notes ("Changed in vX.X")
3. Update examples to reflect new behavior

#### Additive Changes
1. Add new sections for new features
2. Update feature lists and indices
3. Add usage examples

#### Cosmetic Changes
1. Update internal notes (not user-facing docs)
2. Update implementation details

**Output:** Suggested documentation changes

---

### Stage 4: Validate Updates

**Process:**
1. **Cross-check:** Verify every code change has corresponding doc update
2. **Testability:** Ensure examples in docs are valid and testable
3. **Completeness:** Check all affected docs are updated
4. **Consistency:** Verify terminology and style match existing docs

**Validation Checklist:**
- [ ] All changed APIs documented
- [ ] All new features documented
- [ ] Examples updated and working
- [ ] Cross-references valid
- [ ] Version notes accurate

---

### Stage 5: Apply Updates (Auto Mode)

**Process:**
1. Create documentation update PR (separate from code PR)
2. Link to original code PR
3. Request review from docs maintainers
4. Merge after approval

**Auto Mode Constraints:**
- Only creates PR, does NOT merge automatically
- Human review required for all documentation changes
- Maximum 5 files modified per auto doc update

### Stage 5: Suggest Updates (Manual Mode)

**Process:**
1. Present suggested changes to user
2. User reviews and applies changes manually
3. User commits and creates PR

---

## Documentation Types

### Type 1: API Documentation

**Location:** `docs/api/` or in-code docstrings

**Update Strategy:**
- Auto-generate from code where possible
- Manual updates for behavior descriptions
- Versioned API docs for breaking changes

**Template:** OpenAPI/Swagger format

### Type 2: Usage Guides

**Location:** `docs/guides/` or `docs/usage/`

**Update Strategy:**
- Update examples to match new behavior
- Add new usage patterns
- Deprecate old patterns

**Template:** Step-by-step with code examples

### Type 3: Configuration

**Location:** `docs/config/` or README.md

**Update Strategy:**
- Update configuration options
- Add new parameters
- Document defaults

**Template:** Options table with descriptions

### Type 4: Architecture Decisions

**Location:** `docs/adr/` (see WF-adr-lifecycle.md)

**Update Strategy:**
- Reference in documentation
- Link from docs to ADRs
- Keep ADRs and docs in sync

### Type 5: Tutorials

**Location:** `docs/tutorials/`

**Update Strategy:**
- Update existing tutorials to use new features
- Create new tutorials for new features
- Mark tutorials as deprecated if no longer valid

---

## Auto Mode Integration

### With code-implementer
When `code-implementer` creates code changes:
1. Identify documentation files affected by changes
2. Generate doc update suggestions
3. Include suggestions in PR description
4. Link to WF-doc-refactor for full workflow

### With pr-reviewer
When `pr-reviewer` reviews a PR:
1. Check for documentation drift
2. Flag missing documentation updates
3. Suggest using WF-doc-refactor

## Manual Mode Usage

```
"github-integration-agent, refactor docs for feature-x"
"use WF-doc-refactor to update README for the new API"
"check if docs match the code changes in PR #123"
```

## Quality Gates

- **CHK-010** runs before any auto documentation modification
- **Max 5 files** modified per auto doc update
- **Human approval** required for all documentation changes
- **Validation** required before suggesting updates

---

**Note:** This workflow is bundled as a reference file. It guides documentation updates but does not perform them automatically without explicit approval.
