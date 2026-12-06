# Code review

Select the [code-reviewer agent](agents/code-reviewer.agent.md) or ask for the [code-review skill](skills/code-review/SKILL.md) directly. Give it a working-tree change, a base and head, a PR diff, or named files. Include the intended behavior if it isn't clear from the change.

**Try it:** `Review my staged changes. A cancelled order must not trigger billing. Show the highest-impact findings first and tell me which tests support your verdict.`

The reviewer reports in chat. It does not change source, post PR comments or approve a merge. No GitHub connection is required. For a remote PR it cannot read, supply the patch or a local comparison.

For .NET work, install [plugin-dotnet](../plugin-dotnet/README.md) alongside this plugin. The review uses its conventions only where its .NET and C# version requirements are met. Other stacks need no companion plugin.
