# Choosing tests by the promise they protect

| Situation | Recommended starting point | Example |
|-----------|----------------------------|---------|
| Ordinary application or API | **Primarily classical:** exercise real domain collaborators; assert a returned value, changed state or externally visible outcome. Substitute slow, nondeterministic or costly boundaries. | With a fixed clock, extend an active reservation and assert its new expiry. The test should survive rearranging private calls. |
| Reusable library or framework | **Mix classical and London-style tests according to the contract.** Use classical tests for algorithms and results; use interaction tests when an extension author or consumer relies on an interaction. | Assert the computed retry delay by value. Separately, if the framework promises one completion notification, register a recording listener and assert exactly one notification with the documented result. |

Recommend a style and explain which regression it catches. Ask the developer for confirmation if it is unclear whether an interaction is a supported contract or just today's implementation. Do not enforce a mock quota or verify private call order. An application may still need an interaction assertion, for example when rejecting a request must **not** send a payment.

- Give the test a name that states the scenario and expected outcome. Arrange the smallest valid input, exercise the public operation and assert the relevant result. Prefer parameterized cases for meaningful boundaries, not many equivalent inputs.
- Prefer a real deterministic collaborator over a mock graph. For time, random values and external I/O, use controlled inputs or a small fake. Use an integration test with the real provider when serialization, routing, transactions, query translation or DI registration is the behavior at risk.
- Return `Task` from async tests and await both the operation and any async exception assertion. Coordinate with explicit signals instead of sleeps. Test cancellation separately from failure when the caller depends on the distinction.
- For a defect, reproduce the wrong observable result before the fix where feasible. Exercise a relevant failure or edge case as well as success. Do not test that a private method, property or class merely exists to obtain a failing test or increase coverage.
- Run affected tests with the repository's runner and check that assertions would fail for the regression described. When public contracts or shared fixtures change, include affected consumers. Report skips or unavailable integration dependencies rather than treating them as passes.

## What to exercise at common boundaries

- **Mapping:** Use distinguishable inputs. If both origin and destination are `"North"`, swapping their assignments still passes. Give them different values and assert each public output; include a missing optional field or a unit conversion when it changes the contract. Test wire names through serialization when names on the wire, not CLR property names, are the promise.
- **Registration:** Call the actual registration entry point on a fresh service collection. With the built-in container, enable scope and build validation, then create a scope and resolve the service as a caller would. If per-scope reuse matters, compare resolutions within a scope and across scopes. Counting service descriptors alone misses broken factories and lifetime mistakes.
- **Compatibility:** A structural assertion is reasonable when structure *is* the external contract (for example a discovery attribute used by a host). Prefer exercising discovery with a small fixture; avoid reflection assertions about private fields or the number of helper methods.

## Verify the changed test is running

Follow the target test project's runner, framework version and assertion library. Use its data-driven cases (for example, xUnit theories or MSTest data rows) when each input illustrates a different boundary. Keep mutable fixture state isolated, especially when tests run in parallel. Do not add a new mocking or assertion package just for one case.

Run the relevant project and filter with its supported syntax. Confirm the changed cases were **discovered and executed**: a successful command with zero matches proves nothing. For a renamed or newly parameterized test, inspect the reported cases, not just the exit code. Widen the run if shared setup, serialization settings or registrations changed.

## Fixtures, doubles and assertions

- In MSTest, use the installed version's supported `TestContext` injection when the test needs runner output or cancellation. Prefer constructor injection where supported; don't use the context to share mutable data between cases. In xUnit, use a fact for a single scenario and a theory for data variants. Use a class or collection fixture for deliberately shared expensive setup; reset mutable resources so parallel tests cannot affect one another.
- Choose a stub for a controlled answer, a fake for working behavior, and a recording spy or mock for an interaction that matters. For example, pass `Options.Create(settings)` to code that just consumes settings, but bind configuration and exercise validation when testing startup. A mock that always returns valid settings cannot detect a misspelled configuration key.
- Exercise a lightweight mapper through the use case that consumes its result. If that path already checks nested, nullable and converted values, a second test per mapped property adds little. Add a focused mapper case when a transformation cannot practically be observed through that path.
- Assert one logical outcome. It may take several assertions to describe it. If the operation should reject a duplicate, assert the specific failure contract; accepting *any* exception allows a null dereference to pass. Await the assertion itself when the framework returns a task.
- After a test change, inspect diagnostics in the touched test files as well as the run result. A passing assertion does not validate fixture lifetime, a suppressed nullable warning or an unobserved task. Report the command, executed cases and unresolved diagnostics; distinguish "not run" from "passed."
