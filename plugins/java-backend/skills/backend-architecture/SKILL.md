---
name: backend-architecture
description: "@Cacheable / @CacheEvict on Redis, @Retryable, RestClient timeouts, Flyway migrations during rolling deploys, and REST endpoints returning Page (errors, versioning, Idempotency-Key), as Spring Boot 4 and Spring Framework 7 actually behave. Use when code or a design touches caching, outbound calls, schema migrations, or REST endpoints."
user-invocable: false
allowed-tools: Read, Grep, Glob
---

# Backend Architecture Where It Meets the Database

The decisions around the database that outlive a single query: how the schema changes while the service keeps running, what a cache may serve, what a slow dependency may cost, and what the API promises. The principles hold in any language; the Spring specifics are marked.

Boundaries: how a single statement or DDL performs and locks is in `java-backend:sql-performance`; concurrency guards, idempotency-key storage, the outbox, and replica lag are in `java-backend:transactions-consistency`.

## Schema changes across deploys

Details: `references/schema-evolution.md`.

- During a rolling deploy, the old and new versions run against one schema, and Spring Boot runs Flyway or Liquibase at startup. Every migration must work with the code before it and the code after it.
- Make breaking changes in steps, each a separate deploy: add the new structure, write both, backfill, switch reads, stop writing the old one, drop it (expand, migrate, contract).
- Never drop or rename a column that a running version still maps: Hibernate selects every mapped column. `ddl-auto=validate` catches a missing mapped column at startup and ignores extra ones.
- Add a new required column as nullable or with a default first: the old version leaves it out of its `INSERT`s.
- Before the release that stops writing an old `NOT NULL` column, make the column nullable or give it a default. Otherwise that release fails on every `INSERT` until the column is dropped.
- Backfill in primary-key batches, each its own short transaction, from a job rather than a startup migration. Never one `UPDATE` over the whole table.
- Partitioning: every unique key, including the primary key, must contain the partition key columns (MySQL and PostgreSQL), and partitioned InnoDB tables can't have foreign keys. Retention then becomes dropping a partition instead of a bulk `DELETE`.
- Soft delete: a unique constraint still counts deleted rows; use a partial unique index (PostgreSQL) or a generated column (MySQL).

## Caching

Details: `references/caching.md`.

- Update the database, then evict the entry; don't put the new value. Evict after the commit, and give every entry a TTL, which bounds the staleness that remains.
- Spring: `@CacheEvict` evicts when the method returns, which is before the commit when a caller's transaction is still open. On a method that is itself `@Transactional`, the order of the cache and transaction advice is undefined unless `order` is set; it may well evict after the commit, so report a risk, not a certain bug. `TransactionAwareCacheDecorator` defers the eviction to after the commit either way (`RedisCacheManager.builder(...).transactionAware()`); Spring Boot doesn't turn it on.
- `@Cacheable(sync = true)` only asks the cache to lock an entry while one caller loads it. Caffeine does, inside one JVM. Spring Boot's Redis cache doesn't: its default writer takes no lock, so concurrent misses for one key all load, on the same instance and on every other.
- Spring Boot's Redis cache never expires entries unless `spring.cache.redis.time-to-live` is set. Add jitter with a `TtlFunction` so entries written together don't expire together.
- Don't cache data that feeds a write decision, or JPA entities (detached, lazy associations throw).

## Outbound calls

Details: `references/remote-calls.md`.

- No remote calls inside a database transaction: they hold a connection and locks for the whole remote latency, and a rollback can't undo them.
- Every client needs a connect and a read timeout. Spring Boot 4.2 sets neither (`spring.http.clients.*`), and the JDK `HttpClient` then waits forever. All attempts must fit inside the caller's own deadline.
- A timeout doesn't mean the work wasn't done. Retry only idempotent operations, or ones that carry an idempotency key.
- Spring Framework 7 `@Retryable` retries **any** exception 3 times, 1 second apart, by default: narrow `includes` to transient failures and add backoff with jitter. It always wraps `@Transactional`, so each attempt is a new transaction (unless the caller already opened one, which every attempt then joins), and a remote call inside the method repeats. Retry at one layer only.
- `@ConcurrencyLimit` caps concurrent calls to one dependency (a bulkhead). Circuit breakers need a library such as Resilience4j. Make every fallback explicit; never return empty data as if it were real.

## API contracts

Details: `references/api-design.md`.

- Bound page sizes. Use keyset paging for feeds, exports, and large tables; offset pages read every skipped row and shift under inserts. Spring Data's `Window<T>` / `ScrollPosition.keyset()` generates `a < ? OR (a = ? AND id < ?)`. PostgreSQL applies that as a filter and still reads the skipped rows, so there write the row-value query yourself (`java-backend:sql-performance`).
- Don't return `Page<T>` as JSON: return `PagedModel` or set `spring.data.web.pageable.serialization-mode=via-dto`.
- Errors as RFC 9457 Problem Details (`spring.mvc.problemdetails.enabled=true`). Map a unique-constraint violation to 409 rather than 500, and never leak SQL.
- Only breaking changes need a new version. Spring Framework 7 maps them with `@GetMapping(version = "1.2")`; Boot chooses the header, parameter, or path segment through `spring.mvc.apiversion.use.*`.
- `POST` that creates or charges: accept an `Idempotency-Key`, unique per caller and operation, and answer 422 when it is reused with a different payload. Then choose one: store the key in the same transaction as the effect, so a duplicate waits and replays the result; or commit an in-progress row first, which is the only way to answer 409 while the first request still runs, and is what a remote charge needs.

## When to Apply

- Reviewing or writing a Flyway or Liquibase migration, or an entity mapping change that ships with a rolling deploy
- Adding or reviewing `@Cacheable` / `@CacheEvict` or cache configuration
- Adding or reviewing an HTTP client, timeouts, `@Retryable`, or a fallback
- Designing or reviewing REST endpoints: paging, errors, versioning, idempotent writes

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Renaming a column in one migration**: every instance still running the old version fails, even though MySQL renames the column instantly.
- **Assuming `@CacheEvict` runs after the commit**: inside a caller's transaction it runs before the commit, and on a `@Transactional` method the advice order is undefined. A concurrent read can then put the old value back; use a transaction-aware cache manager.
- **Saying `sync = true` serializes loads within one instance on Redis**: with Spring Boot's Redis cache it locks nothing, in one JVM or across them. Only providers that lock per entry (Caffeine) serialize, and only per JVM.
- **Leaving `@Retryable` at its defaults**: it retries every exception, including 4xx responses and non-idempotent calls.
- **Recommending Spring Retry (`org.springframework.retry`) on Spring Boot 4**: Boot no longer manages it; use Spring Framework 7's `@Retryable` and `RetryTemplate`.
- **Assuming HTTP clients have sane default timeouts**: Spring Boot sets none.
- **Returning `Page<T>` from a controller**: its JSON isn't a stable contract.

## Sources

See the Sources section at the end of each reference file.
