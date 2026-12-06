# Compose the host and verify the document

Use the ASP.NET Core Web SDK with implicit usings enabled for these snippets. Add `Microsoft.AspNetCore.OpenApi` compatible with the host major version and `Swashbuckle.AspNetCore.SwaggerUI` for the viewer. Follow the project's package/version policy. **Microsoft generates the document**; the UI reads it. Do not add SwaggerGen, `AddSwaggerGen`, `UseSwagger`, an internal bootstrapper or a second document pipeline.

This composition pairs with [the lookup endpoint](endpoints-and-results.md). Supply your infrastructure implementation of `IRoomLookup`; the sample name `RoomDirectory` stands for that adapter. The example represents a public read route. A protected API must also register its authentication scheme and policies and apply them to the group.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IRoomLookup, RoomDirectory>();
builder.Services.AddProblemDetails();
builder.Services.AddOpenApi("v1", options =>
    options.OpenApiVersion = Microsoft.OpenApi.OpenApiSpecVersion.OpenApi3_1);

var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();

var rooms = app.MapGroup("/api/v1/rooms").WithTags("Rooms").WithGroupName("v1");
GetRoom.Map(rooms);

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.UseSwaggerUI(ui => ui.SwaggerEndpoint("../openapi/v1.json", "Rooms v1"));
}
app.Run();
```

`v1` identifies the **API contract**; `3.1.x` identifies the **OpenAPI specification**. A new resource is not automatically a new API version. If adding a breaking v2 contract, register a second named document and a distinct route group and group name. Explicitly group all version-specific operations: ungrouped endpoints may appear in multiple documents. Add one UI entry per document. Check paths from a deployed path base; a root-relative UI URL can work locally but fail behind a proxy.

Keep startup responsible for configuration, registrations and middleware order. Configure trusted proxy forwarding and HTTPS according to the deployment; place exception handling before downstream work and authentication before authorization. If forms require antiforgery, enable it after authentication and authorization. Do not equate a documented `401` with an actual policy. If docs must be available outside development, separately protect both the JSON endpoint and the UI middleware/assets (for example behind an authenticated internal gateway); protecting one does not protect the other.

## Make the generated contract useful

- Set stable, unique operation names, resource tags, and summaries that explain the operation. Match binding sources, requiredness, media types, nullability, response DTOs and errors to runtime behavior. Favor endpoint metadata and typed results over hand-written document patches.
- Use an operation transformer for metadata that depends on a particular route (such as its authorization policy), a schema transformer for a custom serialized type, and a document transformer for document-wide metadata. Add a bearer scheme only if the host uses bearer authentication; attach requirements to the relevant operations, respecting anonymous exceptions. Transformers must describe what already happens, not change the apparent contract to hide a mismatch.
- For CI, either fetch the document from an isolated test host or use the compatible public `Microsoft.Extensions.ApiDescription.Server` build-time generator. For build-time export set `OpenApiGenerateDocumentsOptions` to `--openapi-version OpenApi3_1`; verify the artifact, not just the runtime option. Startup during generation must not run migrations, contact live services or require production credentials.

## Acceptance checks for the room example

1. In a development test host, register a deterministic lookup adapter. Request a known room; assert `200`, the expected ID and the wire name `name`. Request an unknown **valid** GUID; assert `404`, `application/problem+json` and `status: 404`.
2. Fetch `/openapi/v1.json` and parse JSON. Require `openapi` to start with `3.1.`, a `get` at `/api/v1/rooms/{id}`, required path parameter `id`, `operationId: GetRoomV1`, and `200` JSON and `404` problem content. Resolve schema references and compare public property names to the observed bodies. If versioned, verify v2-only routes are absent.
3. Open `/swagger/index.html` and check that its configured document loads from the same deployment path. In production with the default configuration, neither this UI nor the document should be served. For writes add a real HTTP case for validation, conflict and the success `Location`; for authorization include the challenge headers and policy failures.

Public references: [Microsoft OpenAPI generation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/aspnetcore-openapi?view=aspnetcore-10.0), [using Swagger UI with the Microsoft document](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/using-openapi-documents?view=aspnetcore-10.0), [OpenAPI 3.1 specification](https://spec.openapis.org/oas/v3.1.1.html).
