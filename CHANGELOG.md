# Changelog

## 2.4.0

Tuned against Claude Opus 5.6 on Java 21+ and Spring Boot 4.

### Added

- `spring-boot-baseline`: what changes in behavior from Jackson 2 (Boot 3) to Jackson 3 (Boot 4), measured with the auto-configured mappers of Boot 3.5.8 and 4.2.0. A missing primitive becomes a 400, enums use `toString()`, class properties are sorted, exceptions are unchecked, databind annotations with the old import are ignored, and `spring.jackson.serialization.write-dates-as-timestamps` stops the application from starting. The new reference `jackson-3.md` has the full table, the configuration that restores each behavior, and what happens to JSON columns, Redis entries, outbox payloads, and hashes during the upgrade.
- `spring-boot-baseline`: Java 21 as the floor, with the features that are final in 21 and the ones that aren't.
- `transactions-consistency` and `jpa-hibernate`: check every writer of a row. Hibernate's default `UPDATE` writes all columns, so an entity change can undo an atomic update or a lock taken elsewhere. Also new: lock on the first read, `FOR NO KEY UPDATE` on PostgreSQL, foreign-key and gap-lock deadlocks, insert-if-absent per database, and why a "redundant" `save()` can be needed.
- `backend-architecture`: how to add constraints to large tables online.
- Eight eval cases. `dirty-checking-overwrites-counter`, `lock-after-load`, `save-publishes-event`, and `boot4-jackson-defaults` are part of the first results on Opus 5.6 in the README: mean Δ -0.02 over nineteen cases, because the model answers nearly every run correctly without the plugin. `boot4-json-column-removed-field`, `boot4-redis-typeless-cache`, `boot4-old-jackson-keys`, and `boot4-flyway-concurrent-index` have not been run yet.
- `check_content.py` rejects unknown frontmatter fields and unquoted values that aren't valid YAML.

### Changed

- `code-review`, `review-pr`, and `review-test` share one report format: a verdict, findings numbered across sections (so you can answer "fix 1 and 3"), each with its failure scenario, and a list of code that looks wrong but isn't. The maintainability score and the strengths section are gone.
- The three agents describe how to review (follow the data, check writers in pairs, walk each failure) instead of repeating the checklists of the skills. They no longer set `maxTurns`, which could cut off a large review.
- `review-pr` reads files from the PR's head instead of the working tree, takes earlier review comments into account, and never switches your branch.
- `review-indexes` and `optimize-query` run in the background and can't ask questions, so they now state their assumptions and list the missing input with the command that produces it.
- `design-solution` asks only what would change the design, in one round, and leaves out sections with nothing to say.
- No skill except `write-test` pre-approves commands beyond read-only `gh` calls.

### Fixed

- The descriptions of `transactions-consistency` and `backend-architecture` were not valid YAML (they started with `@`).
- Corrections after a check against vendor documentation and source, among them: keyset paging needs a different form on PostgreSQL (row value) and MySQL (expanded `OR`), a short `lock_timeout` must not be set for `CREATE INDEX CONCURRENTLY`, `CONCURRENTLY` needs Flyway's transactional lock turned off, an idempotency key is unique per caller, and `code-review` no longer flags a collection fetch join with paging on Hibernate 7.4.
- The `write-test-boot4` and `retryable-charge` graders failed correct answers.

## 2.3.0

### Added

- `backend-architecture`, a knowledge skill preloaded by `code-reviewer` and `data-architect`, on the decisions around the database:
  - Schema changes across rolling deploys: expand and contract, what breaks the version still running (renames, drops, `NOT NULL` without a default), batched backfills, partitioning and retention, soft delete and unique constraints.
  - Caching: evict after the commit, transaction-aware cache managers, and Spring Boot's Redis cache defaults (no TTL, cached nulls, a writer that doesn't lock, so `sync = true` doesn't serialize loads).
  - Outbound calls: no remote calls inside a transaction, timeouts that Spring Boot doesn't set, Spring Framework 7 `@Retryable` defaults and its ordering around `@Transactional`, `@ConcurrencyLimit`.
  - API contracts: keyset versus offset paging, `PagedModel`, Problem Details, Spring Framework 7 API versioning, `Idempotency-Key` responses.
- `code-review` and `review-pr` check migrations against rolling deploys, cache eviction timing and TTLs, HTTP timeouts and retries, and page-size bounds.
- `design-solution` lists access patterns before deriving indexes, and covers schema rollout, caching, outbound calls, and API contracts when a design touches them.
- Nine eval cases: `dao-index-audit`, `locking-read-no-index`, `covering-vs-lookup`, `cache-evict-in-transaction`, `rename-column-rolling-deploy`, and four that depend on version-specific facts: `redis-sync-stampede`, `retryable-charge`, `replica-read-your-writes-pg19`, `page-json-contract`. The README publishes the results: mean Δ +0.08. The plugin leads on the three cases that depend on recent facts (`redis-sync-stampede`, `retryable-charge`, `page-json-contract`) and ties on the core pitfalls, which Sonnet now answers on its own.

### Changed

- The `backend-architecture` and `transactions-consistency` descriptions lead with the annotations and APIs found in code (`@Cacheable`, `@Retryable`, `RestClient`, `@Transactional`, `@Version`, `@Lock`, read replicas), so the knowledge loads more often on a plain question. `transactions-consistency` states the PostgreSQL 19 `WAIT FOR LSN` read-your-writes rule in the skill itself instead of only in a reference file.

### Fixed

- The `write-test-boot4` grader no longer fails an answer that mentions the removed `@MockBean` in prose; it now matches only an annotated field or the old import.

## 2.2.0

### Fixed

- `code-reviewer` could not load any skill on demand: its `tools` list lacked `Skill`, so the instruction to load `sql-performance` and `clean-architecture` silently did nothing, and `/java-backend:code-review` and `/java-backend:review-pr` never applied the index rules. It now preloads `sql-performance`, and both `code-reviewer` and `data-architect` list `Skill`. `check_content.py` fails when an agent or fork skill mentions the Skill tool without it, or names a `java-backend:` component that doesn't exist.

### Added

- `/java-backend:review-indexes`: an index audit for one table. It lists every statement the code sends to the table, with its caller, locking, and paging context, matches each against the indexes in the migrations, and proposes the minimal index set, query fixes, a new migration, and the `EXPLAIN` plan to expect.
- `sql-performance`: a Step 0 that reads access paths from the code (derived-query keywords and the SQL they generate, `Page` count queries, client-controlled sort, `@SQLRestriction`); rules on row lookups, locking statements that need an index, and foreign-key indexes. New references `index-lookups.md` (lookups back to the table, covering, ICP, MRR, index dives, skip scan, how InnoDB locks follow the index) and `access-patterns.md` (from repository code to a minimal index set). `index-design.md` adds `LIKE` prefixes, sorting edge cases, and join and foreign-key columns.
- `code-review` and `review-pr` check queries, indexes, and migrations: locking queries without a usable index, `IgnoreCase` / `Containing`, unserved sorts, uniqueness without a constraint, online-DDL safety, and edits to applied migrations.
- PostgreSQL 19: `REPACK` for table bloat, and `WAIT FOR LSN` for read-your-writes on a replica.

### Changed

- Baseline moved to Spring Boot 4.2, MySQL 9.7 LTS, and PostgreSQL 19; every MySQL and PostgreSQL citation was rechecked against those manuals.
- MySQL 9.5+ prints a tree from plain `EXPLAIN`. The plan-reading guidance maps tree nodes to the `type` / `Extra` columns and asks for `FORMAT=TRADITIONAL` when the columns are needed.
- `spring-boot-baseline` lists the versions Boot 4.2.0 manages next to 4.1.1, and the 4.2 deprecations (`RestTemplate`, `TestRestTemplate`). The end-to-end test example uses `RestTestClient`; Testcontainers examples use `mysql:9.7` and `postgres:19`.

## 2.1.0

### Added

- Codex support. Codex reads the existing marketplace: `codex plugin marketplace add xinqilin/java-backend-skills`, then `codex plugin add java-backend@xinqilin`. Tested with codex-cli 0.160.1.
- `code-review`, `review-pr`, `optimize-query`, and `review-test` read their agent's instructions and preloaded skills themselves when no plugin agent runs them, as in Codex. Claude Code behavior is unchanged.

## 2.0.0

A rewrite focused on depth for Spring Boot + Spring Data JPA + MySQL/PostgreSQL.

### Breaking changes

- The four plugins (`bill-billing-unit-test-reviewer`, `bill-code-reviewer`, `bill-java-developer`, `bill-java-skills`) are merged into one plugin, **`java-backend`**.
- The marketplace is renamed from `bill-lin-dev-toolkit` to **`xinqilin`**.
- Commands are namespaced: `/java-backend:code-review`, `/java-backend:review-pr`, `/java-backend:review-test`, `/java-backend:write-test`, `/java-backend:optimize-query`, `/java-backend:design-solution`.
- `install.sh` and `uninstall.sh` are removed.
- License changed from MIT to Apache-2.0.

### Upgrading from 1.x

```text
/plugin marketplace remove bill-lin-dev-toolkit
/plugin marketplace add xinqilin/java-backend-skills
/plugin install java-backend@xinqilin
```

If you used `install.sh`, remove the symlinks it created under `~/.claude/agents` and `~/.claude/skills` that point into your clone (with the 1.x `uninstall.sh`, or by hand).

### Added

- `transactions-consistency`: isolation as MySQL InnoDB and PostgreSQL actually implement it, concurrency guards in Spring Data JPA, retries, and DDIA patterns (idempotency keys, transactional outbox, sagas, replica lag, hot keys).
- `jpa-hibernate`: fetching and pagination (including the Hibernate 7.4 change), the persistence context, `save()`/merge, ID strategy vs. JDBC batching, `@Transactional` pitfalls, Open Session in View.
- `sql-performance` (formerly `mysql-optimization`): index design and query patterns for both MySQL and PostgreSQL, per-database plan reading, online schema changes, connection pool sizing.
- `java-testing` and `/java-backend:write-test`: Spring Boot 3 vs 4 test APIs, Testcontainers 2, concurrency tests against a real database.
- `spring-boot-baseline`: what changed in Spring Boot 4.0 and the versions Spring Boot 4.1 manages.
- `data-architect` agent for data-intensive design and query optimization.
- An eval suite comparing Claude with and without the plugin.
- Bilingual picture explainers in `docs/`.

### Changed

- Review and analysis commands run in read-only agents that preload the relevant knowledge; agents and skills answer in the user's language.
- Every behavioral claim was checked against vendor documentation or source code, and reference files list their sources.
- `effective-java` and `clean-architecture` are rewritten around code that touches the database, with our own examples that compile on Spring Boot 4.1. `clean-architecture` treats JPA annotations on domain classes as the default and still reviews a strict layout (a separate persistence model) on its own terms.

### Fixed

Wrong guidance that shipped in 1.x:

- Composite index order is equality columns first and the range or sort column last, not "most selective column first".
- In MySQL, comparing a string column with a number disables its index; the reverse doesn't.
- MySQL materializes a CTE at most once per query.
- `verify(mock).method()` already means `times(1)` and fails when the method wasn't called.
- `Stream.toList()` copies its source; Lombok `@Builder` cannot bypass record validation.
- HikariCP recommends a fixed-size pool (leave `minimum-idle` unset).
- `@MockBean` no longer exists on Spring Boot 4; use `@MockitoBean`.
- The double-checked locking example could return `null` when another thread initialized the field between the two checks.
- `Money` compared amounts with `compareTo` but hashed the raw `BigDecimal`, so equal amounts with different scales hashed differently.
- The Clean Architecture template registered every use case twice (`@Service` plus a `@Bean` method), and its ArchUnit rule failed on the template's own controllers.
- "Charge, then save" was presented as the fix for a payment call; it is a dual write. Payments now commit the intent, call the provider outside the transaction with an idempotency key, then record the result.
- The strict layering template rebuilt JPA entities without `@Version`, so concurrent updates were silently overwritten.

## 1.3.0

- Version bump so marketplace installs receive the 1.2.x content changes; README explains how marketplace updates work.

## 1.2.0

- Gotchas sections in every skill; descriptions rewritten as trigger conditions; long examples moved to `references/`.
