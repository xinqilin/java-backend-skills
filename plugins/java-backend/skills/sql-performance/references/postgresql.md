# PostgreSQL Specifics

Baseline: PostgreSQL 19. Features added in 18 or 19 are marked.

## Reading EXPLAIN

```sql
EXPLAIN SELECT ...;                         -- estimates only
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;      -- runs it: actual rows, time, and buffer hits/reads per node

BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE ...;      -- ANALYZE really executes DML
ROLLBACK;
```

- Compare `rows=` (estimated) with `actual ... rows=`. Large gaps point to stale statistics; run `ANALYZE table_name`.
- `loops=` multiplies a node's per-loop time and rows; a cheap node executed 10,000 times inside a nested loop is often the real cost.
- `Buffers: shared hit=... read=...`: `read` means blocks fetched from outside PostgreSQL's buffer cache.
- Common nodes: `Seq Scan`; `Index Scan` (index, then heap); `Index Only Scan` (heap skipped when the visibility map allows); `Bitmap Index Scan` + `Bitmap Heap Scan` (many matches, or several indexes combined with `BitmapAnd`/`BitmapOr`); `Sort`; `Hash Join`; `Nested Loop`.

## Finding slow statements

`pg_stat_statements` tracks planning and execution statistics for every statement. It must be added to `shared_preload_libraries` (server restart), then `CREATE EXTENSION pg_stat_statements;` in the database.

## MVCC, VACUUM, and bloat

- An `UPDATE` writes a new row version, and the old one stays until `VACUUM` removes it once no transaction can see it. Long-running transactions hold back that cleanup.
- **HOT updates** (heap-only tuples) avoid creating new index entries when the update changes no indexed column (BRIN, a summarizing index, excepted) and the page has free space for the new version. Lowering a table's `fillfactor` leaves room for HOT updates on update-heavy tables. `pg_stat_all_tables` reports HOT vs. non-HOT updates.
- Implication for design: indexing a frequently updated column (`updated_at`, `status`) disables HOT for those updates, so every update also writes index entries.
- `VACUUM` makes dead space reusable but rarely returns it to the operating system. To shrink a bloated table, PostgreSQL 19's `REPACK` rewrites it and its indexes; it replaces `VACUUM FULL` and `CLUSTER`, which remain for compatibility. Plain `REPACK` holds an `ACCESS EXCLUSIVE` lock for the whole rewrite, blocking reads and writes, as `VACUUM FULL` always did. `REPACK (CONCURRENTLY)` takes that lock only for the final swap, but needs a primary key or an index-based replica identity, can't run inside a transaction block, and isn't MVCC-safe: a transaction whose snapshot predates it sees the table as empty afterwards.

## Index types

| Type | Use for |
|------|---------|
| B-tree (default) | Equality, ranges, sorting, `LIKE 'prefix%'` (with the right collation or operator class) |
| GIN | `jsonb` containment, arrays, full-text search |
| GiST | Ranges, geometry, exclusion constraints (with `btree_gist` for scalar equality) |
| BRIN | Very large tables whose values correlate with physical order (append-only timestamps) |

Expression indexes (`lower(email)`), partial indexes (`WHERE status = 'PENDING'`), and `INCLUDE` columns for index-only scans are the most useful B-tree features beyond the basics. See `index-design.md`.

## Schema changes on live tables

```sql
-- Plain DDL: fail fast instead of queueing every later query behind the pending lock
SET lock_timeout = '3s';                                 -- default 0 = wait forever
ALTER TABLE orders ADD COLUMN note text;

-- Concurrent build: no short timeout; check pg_stat_activity for long transactions first
SET lock_timeout = 0;
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id);
```

- A plain `CREATE INDEX` blocks writes, but not reads, until it finishes. `CONCURRENTLY` avoids that, at the cost of a slower build.
- `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. With Flyway, mark that script non-transactional (`executeInTransaction=false` in its script configuration) and set `spring.flyway.postgresql.transactional-lock=false`. Flyway's default advisory lock keeps a transaction open on another connection, and `CONCURRENTLY` waits for it.
- A concurrent build waits for transactions that started before it, and `lock_timeout` applies to those waits. With a short limit, one older transaction that outlives it fails the build.
- If a concurrent build fails (a lock timeout, a deadlock, or a uniqueness violation), it leaves an `INVALID` index behind. That index is ignored by queries but still slows writes. Drop it and retry.
- `ALTER TABLE ... ADD COLUMN` with a non-volatile `DEFAULT` stores the default in the catalog and doesn't rewrite the table, even on large tables.
- `lock_timeout` aborts any statement that waits longer than the limit for a lock, and applies to each lock acquisition separately. Set it for migrations with plain DDL, so a statement stuck behind a long-running transaction fails fast and can be retried, instead of waiting indefinitely while holding its place in line.

## Sources

- PostgreSQL 19, Using EXPLAIN: https://www.postgresql.org/docs/19/using-explain.html
- PostgreSQL 19, EXPLAIN (DML with `BEGIN`/`ROLLBACK`): https://www.postgresql.org/docs/19/sql-explain.html
- PostgreSQL 19, pg_stat_statements: https://www.postgresql.org/docs/19/pgstatstatements.html
- PostgreSQL 19, Heap-Only Tuples (HOT): https://www.postgresql.org/docs/19/storage-hot.html
- PostgreSQL 19, Combining Multiple Indexes: https://www.postgresql.org/docs/19/indexes-bitmap-scans.html
- PostgreSQL 19, Index-Only Scans and Covering Indexes: https://www.postgresql.org/docs/19/indexes-index-only-scans.html
- PostgreSQL 19, CREATE INDEX (`CONCURRENTLY`, invalid indexes): https://www.postgresql.org/docs/19/sql-createindex.html
- PostgreSQL 19 source, `lock.c` and `indexcmds.c` (a concurrent build waits for older transactions through the lock manager, where `lock_timeout` applies): https://github.com/postgres/postgres/tree/REL_19_STABLE/src/backend
- PostgreSQL 19, ALTER TABLE (`ADD COLUMN` with defaults): https://www.postgresql.org/docs/19/sql-altertable.html
- PostgreSQL 19, Client Connection Defaults (`lock_timeout`): https://www.postgresql.org/docs/19/runtime-config-client.html
- Flyway, PostgreSQL transactional lock setting (set to `false` for `CREATE INDEX CONCURRENTLY`): https://documentation.red-gate.com/fd/flyway-postgresql-transactional-lock-setting-277579114.html
- PostgreSQL 19, REPACK (`CONCURRENTLY`, locks, restrictions): https://www.postgresql.org/docs/19/sql-repack.html
- PostgreSQL 19, Routine Vacuuming (space returned to the operating system): https://www.postgresql.org/docs/19/routine-vacuuming.html
- PostgreSQL 19, Range Types (exclusion constraints with `btree_gist`): https://www.postgresql.org/docs/19/rangetypes.html
- Flyway, `executeInTransaction` and PostgreSQL lock settings: https://github.com/flyway/flyway/tree/main/documentation/Reference
