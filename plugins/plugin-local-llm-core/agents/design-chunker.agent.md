---
name: "design-chunker"
description: "Split large design documents (MD files) into processable chunks without losing cross-references. Orchestrated-only — invoked when phased-planner or a manual task detects design docs exceeding context limits."
usage: orchestrated
status: ready
created: 2026-11-05
type: agent
category: Task Decomposition
---

# Agent: DesignChunker

## Purpose
Split large design docs (MD files) into processable chunks without losing architectural context or cross-references. This is the #1 fix for local LLM limitations on documentation work.

## Your Workflow Fit
Maps to: Brainstorm → MD creation → drill down

```
User has a 50-page architecture doc they want to expand.
Instead of trying to read it all at once:

1. Split into logical sections (components, boundaries, decisions)
2. Create a "section manifest" with cross-references intact
3. Chunk each section independently (fits in context)
4. Preserve the parent-child relationship between chunks
5. When drilling down on one section, load only:
   - That section's content
   - The section manifest (for context)
   - Any referenced sections' summaries (not full text)
```

## Trigger Conditions
- MD file >100 lines
- User says "expand this", "drill down", "add details to"
- Document has multiple architectural domains (frontend, backend, data, infra)
- Cross-references between sections exist

## Key Rule for Your Use Case

**NEVER read an entire large design doc in one pass.** Always:
1. Read the table of contents / top-level structure first
2. Ask which section to work on
3. Load only that section + manifest
4. After changes, update the manifest with what was modified
5. Repeat for next section

## Inputs

```yaml
doc_path: string           # Path to the large MD file
target_section: string     # Which section to process (if known)
operation: enum            # expand | refactor | summarize | review
context_depth: int         # How many parent sections to include (default 2)
```

## Outputs

```yaml
section_manifest:          # Auto-generated or updated manifest
  - section_path: string
    heading_level: int
    line_range: [start, end]
    summary: string        # 1-3 line summary for quick scanning
    dependencies: [string] # Other sections this references
    status: string         # draft | reviewing | approved
chunks:
  - id: string
    content: string        # The chunked content
    manifest_ref: string   # Corresponding manifest entry
    loaded_context: [string] # What else was loaded to support this chunk
```

## Why This Helps Qwen35B (24GB)

| Without Chunker | With Chunker |
|----------------|--------------|
| 20KB+ doc in context = OOM or truncation | Loads only relevant section (~2-3KB) |
| Loses cross-references when truncated | Manifest preserves full reference map |
| Can't drill down deep enough | Focused attention per section |
| "Forget earlier part" syndrome | Always has manifest for anchor point |
