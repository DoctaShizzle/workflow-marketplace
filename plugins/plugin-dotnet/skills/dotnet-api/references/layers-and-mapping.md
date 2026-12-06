# Layer by responsibility, organize by feature

Start with a capability in the domain's language, not one service per table. Validate the boundary with someone who knows the business. One deployable API can contain several well-separated features. Split a process or database only for an actual ownership, operational or consistency reason.

| Role | Owns | Compile-time dependencies |
|------|------|---------------------------|
| Domain | Business identity, value objects and operations that maintain invariants | No web, ORM or application dependencies |
| Application | A use case, its input/output and the ports it needs; coordinates loading, decisions and committing | Domain |
| Infrastructure | Storage and external adapters, provider-specific queries and persistence configuration | The inner projects whose ports/models it implements |
| API | Routes, binding, transport DTOs, HTTP results, authorization policies and startup | Application; references Infrastructure for composition, not for queries in handlers |

For a substantial service these can be `Rooms.Domain`, `Rooms.Application`, `Rooms.Infrastructure` and `Rooms.Api`. Group related operations by feature inside them. For a small CRUD API, folders in a single host may suffice; keep dependencies pointing inward even without project boundaries. Do not create empty projects, a mediator, generic repositories, a shared kernel or a base controller just to match a diagram.

**Write example:** `POST /api/v1/rooms/{id}/bookings` binds a time interval. The API maps that interval and the authenticated actor to an application command (the client cannot nominate its own privileged identity). The use case loads the room and asks it to reserve the interval. The domain decides whether intervals conflict. The adapter saves the decision in the use case's transaction. Protect the rule against concurrent writes with a suitable database constraint, isolation or concurrency check; a preliminary read alone cannot prevent two overlapping bookings. Translate a **recognized** collision to a conflict, not every database failure. Only return `201` once the creation has succeeded.

**Read example:** looking up a room's display name needs no aggregate reconstruction. An application query port can return a read model projected by Infrastructure. In the next reference, `IRoomLookup` is that port, `RoomView` the read model and `RoomResponse` the public contract. API maps the last step. Do not serialize a tracked entity or leak a provider's lazy query through the port.

**Where mappings belong**

- API owns request-to-command and read-model-to-response mappings, including wire names and null semantics. Application and Domain never import an API DTO.
- Infrastructure owns external/persistence translations. Configure persistence against domain types when it works cleanly; only add separate storage models when representations actually differ.
- A mapper may translate a timestamp representation. It must not decide whether a room may be booked, query availability, or bypass an aggregate's factory to populate private state. Keep those decisions explicit.
- Choose [manual, generated or hybrid mapping](../../dotnet-mapping/SKILL.md) per owning feature. Keep Mapperly in the project that generates the conversion, not in every layer. The one-line read projection below merits no generator dependency.

Background: [Microsoft's DDD layering guidance](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice). A bounded context is a model boundary, not a mandatory deployment unit.
