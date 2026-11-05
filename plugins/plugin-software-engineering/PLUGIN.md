# Plugin Manifest: Software Engineering

```json
{
  "id": "plugin-software-engineering",
  "name": "Software Engineering",
  "category": "Full software engineering pipeline",
  "version": "0.1.0",
  "status": "draft",
  "description": "End-to-end processing of GitHub issues into code changes: triage → architecture → planning → implementation → review → coverage → consistency audit.",
  "dependencies": ["plugin-local-llm-core"],
  "installOrder": 2,
  "assets": [
    {
      "id": "AGT-010",
      "type": "agent",
      "name": "IssueTriage",
      "packagePath": "issue-triage/AGT-010.agent.md",
      "sourcePath": null,
      "usage": "direct",
      "installTo": ".agents/",
      "howUsed": "Invoke directly to classify GitHub issues, estimate complexity, and recommend workflows. Produces triage forms feeding AGT-011/AGT-012."
    },
    {
      "id": "AGT-011",
      "type": "agent",
      "name": "Architect",
      "packagePath": "architect/AGT-011.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected when design decisions are needed. Can be invoked directly for architecture work."
    },
    {
      "id": "AGT-012",
      "type": "agent",
      "name": "Planner",
      "packagePath": "planner/AGT-012.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected after triage → architecture. Can be invoked directly to plan any implementation."
    },
    {
      "id": "AGT-013",
      "type": "agent",
      "name": "Implementer",
      "packagePath": "implementer/AGT-013.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected after AGT-012 produces an implementation plan. Can be invoked directly to execute plans."
    },
    {
      "id": "AGT-014",
      "type": "agent",
      "name": "Reviewer",
      "packagePath": "reviewer/AGT-014.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected before any PR creation. Can be invoked directly for code reviews."
    },
    {
      "id": "AGT-015",
      "type": "agent",
      "name": "CoverageAgent",
      "packagePath": "coverage-agent/AGT-015.agent.md",
      "sourcePath": null,
      "usage": "orchestrated",
      "installTo": ".agents/",
      "howUsed": "Used by AGT-014 during review — verifies all requirements are addressed in the diff. Never invoked directly."
    },
    {
      "id": "AGT-018",
      "type": "agent",
      "name": "ConsistencyAuditor",
      "packagePath": "consistency-auditor/AGT-018.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected before implementation or on 'check consistency'. Can be invoked directly to audit workspace files for contradictions/duplication."
    },
    {
      "id": "TPL-015",
      "type": "template",
      "name": "ADR",
      "packagePath": "templates/TPL-015-Adr.prompt.md",
      "sourcePath": null,
      "usage": "orchestrated",
      "installTo": ".agents/templates/",
      "howUsed": "Referenced by AGT-011 when generating Architecture Decision Records. Never invoked directly."
    }
  ]
}
```
