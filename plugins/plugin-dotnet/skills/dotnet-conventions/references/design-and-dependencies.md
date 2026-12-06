# Design and dependencies

- Follow a use case from its entry point to the code that decides the outcome. Keep HTTP binding, serialization and status codes at the HTTP boundary. Business decisions should be callable without constructing a web host. A small endpoint need not become a stack of pass-through classes.
- Keep dependencies pointed toward the behavior they serve: a pricing rule should not need a database driver. If a decision needs stored data, give it the data or a narrowly defined collaborator. Keep queries, transactions and persistence mapping in code that knows the store. Reuse a repository or specification when it captures a real access pattern, not just to rename an existing method.
- Put invariants where state changes. For instance, a reservation that cannot be extended after expiry should enforce that on every extension path, not only in the HTTP handler. Prefer a value type or value object when equality, units or validation matter to callers.
- Choose records for data with value semantics and classes for identity or controlled mutation. A record containing a mutable list is not deeply immutable. Make nullability express the contract: distinguish a missing value from an empty result; validate external input instead of using `!` to silence analysis.
- Match the repository's `.editorconfig`, nullable context and analyzer configuration. Prefer straightforward expressions and small methods; a new language feature is useful when it clarifies intent, not just because it compiles. Avoid renaming public members or named parameters as incidental cleanup.
- Name types and methods for domain concepts and actions. Use PascalCase for types and public members, camelCase for locals and parameters, and the project's field convention. Use `Async` for task-returning operations unless an existing contract dictates the name.

## Collections and extension methods

Choose a collection contract by how the caller will use it. `IEnumerable<T>` allows streaming but promises neither a count nor repeatable results. If a method calls `Count()` and then loops over a database-backed sequence, it may execute the query twice. Use one pass, or materialize once at the boundary if a snapshot is actually needed. `IReadOnlyList<T>` promises indexing, not immutability: copy mutable backing data if callers must see a stable result.

Use an extension method for a cohesive operation on its receiver, such as adding related services to `IServiceCollection`. Keep the namespace narrow so importing it does not change method resolution across unrelated code. If the operation needs injected dependencies or makes a network call, prefer an explicit service rather than hiding that work behind an innocent-looking conversion.

## Adding projects and packages

Before adding a dependency, check whether the runtime, a referenced project or an existing package already supplies the capability. Inspect sibling projects and inherited build files for target frameworks, nullable settings, analyzers and central package management. Where `Directory.Packages.props` owns versions, follow that policy instead of pinning a second version in the project. Reference a package directly when using its API rather than depending on its incidental presence through another package.

For a shipped library, check whether a new package's types leak into public signatures: callers would then depend on that package too. Restore and build all affected targets and inspect new compatibility, vulnerability or downgrade warnings rather than suppressing them to make restore pass.

Create a separate assembly when an independently shipped component, host or dependency restriction needs that boundary. A namespace is usually enough to organize related code. When considering removal of an apparently unused package, check build targets, analyzers and runtime discovery as well as C# imports.

## Writing a caller-facing API

- Make the failure path readable at the call site. A lookup that routinely misses can expose `bool TryFind(string key, [NotNullWhen(true)] out Item? item)`. The annotation lets callers access `item` safely inside the success branch; only use it if every successful path really supplies a value. An operation that cannot fulfill its contract should not return a fabricated item.
- Distinguish initialization from validation. `required` helps a C# caller initialize a member; it does not validate text read from JSON or configuration. Guard that boundary before constructing a valid domain object. Keep nullable annotations consistent on overloads and interface implementations.
- Choose a `readonly record struct` only when copying is inexpensive and `default` has acceptable semantics. For example, a zero-initialized identifier may be invalid even if its public constructor rejects zero. A constructor check alone does not establish the invariant for a struct.
- Prefer affirmative predicates (`CanRetry`) and names that signal failure semantics (`TryParse` versus `Parse`).

## XML documentation and implementation comments

**Write XML docs for the caller.** Give each public type and member shipped in a library or framework a multiline `<summary>` that explains its purpose. For application code, follow the actual consumer boundary and the project's documentation warnings; a `public` modifier alone does not make an internal helper a published API.

```csharp
/// <summary>
/// Reads entries starting at <paramref name="offset"/> without closing the input stream.
/// </summary>
```

- Use `<param>` and `<typeparam>` for constraints a signature cannot express, such as byte offsets or the role of a generic key. Use `<returns>` to distinguish an empty result from absence, or deferred work from an already materialized result.
- Use `<remarks>` for lifecycle details such as ownership, thread safety, cancellation after a write, or I/O during enumeration. Link related symbols with `<see cref="..."/>`; use `<paramref>` for parameters and `<c>` for literals. Document caller-actionable failures with `<exception cref="...">` and the condition that causes them.
- Add an `<example>` when it prevents likely misuse, such as showing how long a stream must remain open during enumeration. Skip examples that merely repeat the signature. Keep longer examples in maintained sample code when practical.

**Write implementation comments for the next maintainer.** Put the comment beside the decision it explains. For example, `// Persist the cursor after delivery so a failed send is retried on restart.` explains why two operations must stay in that order. A comment saying only `// Save the cursor` does not. Prefer a clearer name or simpler control flow if that removes the need for the comment.

For a workaround, identify the limitation and the condition under which the workaround can be removed; link the tracked issue when available. When changing behavior, update or remove nearby comments and XML examples in the same change. Don't add XML summaries to private methods just to restate their names.

## Readability under review

Let executable rules settle formatting and naming disagreements. When no local pattern exists, use file-scoped namespaces, one primary top-level type per file, explicit accessibility and `readonly` fields for dependencies that never change. Prefer guard clauses for invalid inputs and LINQ for straightforward transformations; use a loop when ordering or mutation carries meaning. If a method trips a complexity rule, simplify the decisions before extracting helpers. Do not merge unrelated wire and persistence models simply to lower a duplication metric: either side may evolve independently.
