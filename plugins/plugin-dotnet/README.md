# .NET conventions

Use [dotnet-conventions](skills/dotnet-conventions/SKILL.md) to implement or review a change in a .NET 8+ project using C# 12+. It works with the project's own API style, libraries and build settings. No companion agent or other plugin is required.

**Try it:** `Use dotnet-conventions to review the cancellation and tests for the endpoint in my current diff.`

The skill checks which projects the diff affects, follows cancellation from the request to the operation, then recommends tests for observable behavior. For a framework extension point it also considers whether a callback or call order is itself a promise to consumers.

Use [dotnet-mapping](skills/dotnet-mapping/SKILL.md) for manual, Mapperly-generated or hybrid projections. **Try it:** `Use dotnet-mapping to review a slot response where Start and End are reversed. Keep the current mapping approach and show the test that catches the swap.`

Use the references directly for [package and collection choices](skills/dotnet-conventions/references/design-and-dependencies.md), [XML documentation and implementation comments](skills/dotnet-conventions/references/design-and-dependencies.md#xml-documentation-and-implementation-comments), [cancellation after a write and configuration overrides](skills/dotnet-conventions/references/runtime-and-hosting.md), or [mapping, registration and test discovery](skills/dotnet-conventions/references/testing-conventions.md).
