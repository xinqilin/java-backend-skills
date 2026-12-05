# API Contracts Over a Database

An HTTP API outlives the code behind it. The decisions here are the ones that are expensive to change once clients depend on them, and that decide what the database has to do for every request.

## Pagination

| | Offset pages (`Pageable`, `Page`) | Cursor (keyset) |
|---|---|---|
| Fits | UIs that jump to page N, small or filtered result sets | Feeds, infinite scroll, exports, sync jobs, large tables |
| Database cost | Reads and discards every skipped row; `Page` adds a count query | Reads only the next rows, if an index matches the sort |
| Under concurrent inserts | Rows shift between pages: duplicates and gaps | Stable |
| Spring Data | `Page<T>` / `Slice<T>` with `Pageable` | `Window<T>` with `ScrollPosition.keyset()` |

- Bound the page size. Spring Data accepts up to `spring.data.web.pageable.max-page-size` (default 2000); lower it to what the endpoint can serve.
- Keyset scrolling needs a stable sort whose properties are non-null; end it with the id so it is unique, and give it a matching index (`java-backend:sql-performance` → `query-patterns.md`). Hand the position to clients as an opaque cursor, not as raw column values they will start to depend on.
- Don't serialize `Page` directly: Spring Data warns that `PageImpl`'s JSON isn't a stable contract. Return `PagedModel` (`org.springframework.data.web`), or set `spring.data.web.pageable.serialization-mode=via-dto` (Boot's default is `direct`).
- Allow-list client-controlled sort properties (`sql-performance` → `access-patterns.md`).

## Errors

- Use RFC 9457 Problem Details (`application/problem+json`): `ProblemDetail`, `ErrorResponse`, and a `@ControllerAdvice` extending `ResponseEntityExceptionHandler`. In Boot, `spring.mvc.problemdetails.enabled=true` renders Spring MVC's own exceptions that way; it is `false` by default.
- Map database outcomes to stable errors instead of leaking SQL: a unique-constraint violation (`DataIntegrityViolationException`) becomes 409, and an optimistic-lock failure becomes 409 or a retry. Clients code against status and `type`, not against messages.

## Versioning

- Additive changes (a new optional field or endpoint) need no new version, as long as clients ignore fields they don't know. Removing or renaming a field, or changing its type or meaning, does need one. It is the API form of expand and contract (`schema-evolution.md`): add the new shape, move clients, then remove the old one.
- Spring Framework 7 maps versions natively: `@GetMapping(version = "1.2")` for one version, `"1.2+"` for that version and later supported ones, and no value for any version. Spring Boot configures the source of the version with `spring.mvc.apiversion.use.header`, `.query-parameter`, `.path-segment`, or `.media-type-parameter`.
- With versioning enabled, a request without a version is rejected with 400 unless you configure a default or make it optional, and an unsupported version also gets 400. Deprecated versions can announce themselves with `Deprecation` and `Sunset` headers (RFC 9745, RFC 8594).

## Idempotent writes

- `PUT` to a client-chosen id is idempotent by itself. For `POST`, accept an `Idempotency-Key` header. Store the key with the result under a unique constraint, in the same transaction as the effect (`java-backend:transactions-consistency` → `distributed-data.md`), and replay the stored response on repeats.
- The IETF draft for the header (draft-ietf-httpapi-idempotency-key-header-09, not yet an RFC) suggests these responses:
  - 400 when the key is missing on an operation that requires it.
  - 422 when a key is reused with a different payload; compare a fingerprint of the request.
  - 409 when a retry arrives while the first request is still being processed.
- Document how long keys are kept; a retry after expiry is a new request.

## Say what consistency the API gives

- If reads can come from a replica or a cache, say that they may lag, or give read-your-writes where users expect it: route the user's reads to the primary, or wait for the replica (PostgreSQL 19 `WAIT FOR LSN`, `java-backend:transactions-consistency` → `distributed-data.md`).

## Sources

- Spring Data Commons reference, Web support (`PagedModel`, `VIA_DTO`, `PageImpl` serialization warning): https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html
- Spring Data Commons reference, Scrolling (`Window`, keyset positions, non-null sort properties): https://docs.spring.io/spring-data/commons/reference/repositories/scrolling.html
- Spring Boot 4.2 application properties (`spring.data.web.pageable.max-page-size`, `serialization-mode`, `spring.mvc.problemdetails.enabled`, `spring.mvc.apiversion.*`): https://docs.spring.io/spring-boot/4.2/appendix/application-properties/index.html
- Spring Boot 4.2 reference, Servlet Web Applications (Problem Details): https://docs.spring.io/spring-boot/4.2/reference/web/servlet.html
- Spring Framework 7.1 reference, API Versioning (resolvers, validation, deprecation headers): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc-versioning.adoc
- Spring Framework 7.1 reference, Mapping Requests, API Version (`version` attribute): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc/mvc-controller/ann-requestmapping.adoc
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- IETF draft, The Idempotency-Key HTTP Header Field (-09): https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
