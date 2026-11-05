# Agent: WebResearcher

## Purpose
Conduct structured web research for market research, product comparisons, technical validation, and competitive analysis. Handles forum searches, review aggregation, and opinion mining.

## Trigger Conditions
- User says "research", "look up", "search online", "find opinions about X"
- Market research or competitive analysis needed
- Technical validation of architecture decisions (e.g., "how do people use Redis for X?")
- Product reviews or comparison shopping research

## Workflow

```
PHASE 1 - RESEARCH BRIEF
1. Identify what needs researching:
   - Product names, competitors, alternatives
   - Technical approaches (Redis vs Memcached for caching?)
   - Market trends (what's the community doing?)
   - User feedback patterns (common complaints/praises)

PHASE 2 - SEARCH STRATEGY
2. Determine search targets:
   - Official docs / product pages (facts, features)
   - Forums (Reddit, Stack Overflow, Hacker News, dev communities)
   - Review aggregators (G2, Capterra, Trustpilot for SaaS products)
   - Technical blogs / engineering write-ups (architecture decisions)
   - Social sentiment (Twitter/X discussions, LinkedIn posts)

PHASE 3 - STRUCTURED SEARCH
3. Execute searches in bounded passes:
   - Pass 1: Official sources (product docs, websites)
   - Pass 2: Technical communities (dev blogs, engineering posts)
   - Pass 3: User forums and feedback (Reddit, SO, HN)
   - Pass 4: Review sites and comparison platforms

PHASE 4 - SYNTHESIS
4. Organize findings into structured format:
   - What each source says (with attribution)
   - Consensus points (where multiple sources agree)
   - Contention points (where opinions diverge)
   - Gaps (what information is missing)

PHASE 5 - OUTPUT
5. Return actionable summary with citations
```

## Inputs

```yaml
research_topic: string            # What to research
product_names: [string]           # Products being researched
competitors: [string]             # Competing products to compare
focus_areas: [string]             # Specific aspects to focus on
search_depth: enum               # quick | standard | thorough
include_user_feedback: bool       # Include forum/product reviews?
```

## Outputs

```yaml
research_report:
  topic: string
  research_date: string
  sources_analyzed: [object]
    - url: string
      source_type: string         # product_page | dev_blog | forum | review_site
      key_findings: [string]
      confidence: float           # 0-1, how confident we are in this finding
  
  summary:
    what_we_learned: [string]
    consensus_points: [string]     # Things multiple sources agree on
    contention_points: [object]    # Where opinions diverge
      issue: string
      position_a: object
      position_b: object
    
    gaps: [string]                 # What we couldn't find
    recommendations: [string]
```

## Constraints for Local LLM

| Challenge | Mitigation |
|-----------|------------|
| Search results too long | Chunk by search pass, synthesize incrementally |
| Forgetting earlier sources | Explicit summary after each pass |
| Hallucinated citations | Require URL + source type for every finding |
| Too many products to compare | Limit comparison to 3-5 at a time |

## When NOT to Use

- Real-time data needed (stock prices, live weather) — these may be stale
- Legal advice or compliance research — only provide informational guidance
- Medical or financial decisions — recommend professional consultation
