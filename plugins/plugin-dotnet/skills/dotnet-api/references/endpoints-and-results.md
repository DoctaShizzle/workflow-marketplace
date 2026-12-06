# One operation, one registration, one HTTP contract

Give each operation a feature-local registration method and a static handler. The host supplies the resource group; the operation registers a relative path. Use explicit calls rather than assembly scanning, an endpoint registry or resolving services from `HttpContext`. A simple lookup illustrates the seam; separate these types by owner in a multi-project API:

```csharp
using Microsoft.AspNetCore.Http.HttpResults;

internal sealed record RoomView(Guid Id, string DisplayName);
internal interface IRoomLookup
{
    Task<RoomView?> FindAsync(Guid id, CancellationToken cancellationToken);
}

internal sealed record RoomResponse(Guid Id, string Name);

internal static class GetRoom
{
    internal static void Map(RouteGroupBuilder rooms) =>
        rooms.MapGet("/{id:guid}", HandleAsync)
             .WithName("GetRoomV1")
             .WithSummary("Look up a room by ID")
             .ProducesProblem(StatusCodes.Status404NotFound);

    private static async Task<Results<Ok<RoomResponse>, ProblemHttpResult>> HandleAsync(
        Guid id, IRoomLookup lookup, CancellationToken cancellationToken)
    {
        var room = await lookup.FindAsync(id, cancellationToken);
        if (room is null)
            return TypedResults.Problem(statusCode: 404, title: "Room not found");

        return TypedResults.Ok(new RoomResponse(room.Id, room.DisplayName));
    }
}
```

Typed results describe the success schema. A general problem result can carry different statuses; declare the actual problem statuses on the endpoint. A `guid` route constraint makes malformed IDs **unmatched routes**, not validation failures from the handler. If the contract requires `400` for malformed IDs, choose binding without that constraint and test the failure path.

## Inputs and policy

- Put identity in the route, filtering and paging in query parameters, and structured write input in a request record. Use explicit binding attributes for ambiguous scalars, headers, services or form fields. Bound list sizes and use deterministic ordering. Pass the request cancellation token to asynchronous work.
- Validate transport shape at the API edge (a local check returning `TypedResults.ValidationProblem`, or configured built-in validation on a compatible host). Reject invalid input **before** invoking the writer. Domain invariants still apply to non-HTTP callers. Test omitted fields, malformed bodies and invalid values separately: binding failures can occur before any handler runs.
- Configure the actual authentication handler and authorization policies in the host. Apply `.RequireAuthorization("policy-name")` on the group or operation; mark intended public exceptions explicitly. Check resource ownership when a valid identity alone is insufficient. OpenAPI security metadata is not enforcement.
- For multipart uploads, bind form fields/files and declare the accepted media type; enforce size limits and treat client filenames/content types as untrusted. Use generated storage names. Configure antiforgery middleware and tokens for cookie-authenticated form uploads; don't disable protection globally to make a sample run. For downloads, return a streamed file with the promised media type and ownership/lifetime; document binary content and test bytes and headers, not a JSON string.

## Results: standardize HTTP, not the application

There is no standard .NET domain `Result<T>` required by HTTP. For the lookup, nullable is sufficient because absence is the only expected alternative. For a reservation use case with several expected outcomes, use a small application-owned set of cases such as `Booked(id)`, `RoomMissing` and `Overlap`. Map each case explicitly at the endpoint. Do not put status codes, Problem Details, exceptions-as-data, or a universal `Success/Data/Errors` wrapper in the domain.

| Outcome | HTTP behavior |
|---------|---------------|
| Successful read or list | `200` with the public DTO or collection (an empty list is not a missing resource). |
| Created a resource | `201` with a `Location` resolving to its read route; use a named route and verify the generated link. |
| Successful operation with no representation | `204` and no body. Use `202` only if processing was accepted, not completed. |
| Invalid input / missing resource / state conflict | Normally `400` / `404` / `409`. Use `422` only as a deliberate documented distinction. |
| Missing identity / insufficient permission | Challenge (`401`) / forbid (`403`) through the configured authentication scheme; preserve required headers. |
| Unexpected failure | Central exception handling; log internally and return a safe `500`. A request abort is not a business error. |

Follow [HTTP semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110) and [Problem Details (RFC 9457)](https://www.rfc-editor.org/rfc/rfc9457). For JSON problem bodies use `application/problem+json`, an HTTP status consistent with the body, and a safe title. Use stable problem type URIs for failures clients must distinguish; clients should not branch on localized prose. Field errors can be a documented extension. Never expose stack traces, SQL or secrets. Not every empty status or authentication challenge automatically has a problem body: configure and verify it before documenting one.
