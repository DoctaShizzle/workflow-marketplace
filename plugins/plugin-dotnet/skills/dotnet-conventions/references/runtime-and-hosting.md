# Runtime and hosting

## Async and resource ownership

Propagate the request or worker cancellation token through I/O calls. Await work before its scope ends; a queued job must own its own scope and lifetime rather than retaining request services. Do not block on tasks or wrap already-asynchronous I/O in `Task.Run`. Use `async void` only where an event signature requires it.

Bound concurrency to what the downstream system and local resources can sustain. Do not use a shared, non-thread-safe unit of work from parallel tasks. Observe failures from all started work. Preserve cancellation as cancellation, not an empty result or an application error.

Dispose what you create and own (`using` or `await using`); do not dispose borrowed streams or container-owned services. State explicitly when returning an object transfers ownership. Use a managed or appropriately long-lived HTTP client instead of constructing a new connection pool for each call.

Use `Task.WhenAll` for independent operations, not for steps whose order enforces a business rule. For example, finish validating the order before reserving inventory. Decide where cancellation can still mean "nothing happened": after a durable write, an abandoned request does not undo the write. If a notification must follow that write, record the work durably or use the repository's established recovery mechanism rather than relying on the request token to finish it. Test the outcome of a retry, not just whether a token was passed.

Default public async operations to `Task` or `Task<T>`. Consider `ValueTask<T>` for a measured hot path that often completes synchronously; consumers should normally await it once. A timeout and caller cancellation may both surface as cancellation exceptions: use the owning token or the dependency's documented semantics before deciding which outcome to report.

When the operation owns a time budget, link it to the caller's token rather than replacing the caller's cancellation. For example, given a validated positive `budget`:

```csharp
using var deadline = CancellationTokenSource.CreateLinkedTokenSource(callerToken);
deadline.CancelAfter(budget);
await writer.FlushAsync(deadline.Token);
```

Keep that source alive until the operation completes. For a long CPU loop, check the token at natural work boundaries; for a callback-based adapter, dispose the token registration when the callback is no longer needed. If several independent operations fail, awaiting `Task.WhenAll` can throw a single exception; retain the combined task and inspect its `Exception` when the caller needs every fault.

**Disposal is part of the API.** An object handed to DI as an existing singleton instance is not the same as one constructed by the built-in container: the registering code owns disposal of that instance. A factory returning a caller-owned disposable should say so. Make repeated disposal harmless, reject operations after cleanup where appropriate, and account for concurrent use if supported. Prefer a `SafeHandle` wrapper to writing a finalizer for a native handle.

## Composition and settings

Register concrete dependencies at startup and inject the smallest contract the consumer needs. Avoid resolving services throughout business code. Use a singleton only if its dependencies and mutable state are safe for its entire lifetime. A singleton worker that needs a scoped dependency should open and dispose a scope per unit of work.

Group related settings under a named section and bind to typed options. Validate required values, ranges and combinations before accepting traffic when bad settings would make the service unusable. Choose a fixed or reloadable options lifetime deliberately; do not promise live reload if the consumer caches the initial value.

Check the host's actual provider order when diagnosing overrides: a checked-in default is not necessarily the effective value. Keep harmless defaults in shared settings, environment differences in overrides and credentials in an approved secret provider. Report missing keys by name, not by dumping configuration values.

For the standard environment provider, `Delivery__TimeoutSeconds` overrides the logical key `Delivery:TimeoutSeconds` when that provider has higher priority. Collections are keyed by index: overriding `Delivery__Regions__0` need not remove `Regions:1` from a lower-priority provider. If a deployment intends to replace a list, check the bound collection with both sources present.

With the built-in options system, use `IOptions<T>` for stable values, `IOptionsSnapshot<T>` for scoped snapshots, or `IOptionsMonitor<T>` when a long-lived consumer must observe supported reloads. Do not inject the scoped snapshot into a singleton. Use `ValidateOnStart()` with actual validation rules when an invalid section should stop startup. In registration extensions, add descriptors to the supplied collection; calling `BuildServiceProvider()` during registration can create a second set of singletons with a separate lifetime.

## Errors and logging

Distinguish rejected input and expected business outcomes from infrastructure faults. Translate them at the boundary that knows the caller's protocol. Never convert an unexpected failure into a successful response. Catch only to recover, translate meaningfully or ensure cleanup; use `throw;` for an unchanged rethrow.

Give one boundary responsibility for logging a failure; avoid logging the same exception at each layer. Use a stable message template and structured properties, passing the exception object for faults. Record enough context to distinguish the operation and outcome without capturing tokens, bodies or personal data. Return safe error details to clients rather than stack traces.

Choose severity by operational consequence. A normal client cancellation is not a server error. A recovered retry might warrant debug information or a warning if repeated retries need attention; exhausted retries that prevent completion belong at the failing boundary as an error. Reserve critical events for failures that threaten the service as a whole.

Use a standard argument exception for a caller that violates a precondition. Introduce a distinct exception type when a caller needs to handle that specific condition without parsing a message. When translating a provider fault, retain the original as the inner exception; do not expose provider details in the public response.

For work spanning several components, attach safe correlation context once with a logging scope. Keep the names of structured properties stable so an operator can query the whole operation. In a batch, prefer an outcome summary to an informational log per record. Consider source-generated logging when measurement identifies logging overhead on a hot path.
