---
name: sql-performance
description: "@Query and derived repository methods, @Lock queries, SQL strings, CREATE INDEX migrations, and EXPLAIN output on MySQL and PostgreSQL: index design, execution plans, keyset paging, locking reads without an index, online DDL, HikariCP pool size. Use when code adds or changes a query or an index, a query is slow, or the connection pool runs out."
user-invocable: false
allowed-tools: Read, Grep, Glob
---

# SQL Performance for MySQL and PostgreSQL

Measure first, then fix in this order: round trips (N+1), index fit, query shape, and only then the data model. Identify the database and version first: InnoDB and PostgreSQL store tables differently, so index advice that is right for one can be wrong for the other.

## Step 0: Read the access paths from the code

An index serves every statement that reaches its table, so judge it against all of them, not one query. List them: derived repository methods, `@Query` (JPQL or native), Specifications and Criteria, `JdbcTemplate` and SQL strings in any language, and the SQL Hibernate issues on its own (lazy collection loads by foreign key, derived `deleteBy`, which loads rows and deletes them one by one). For each, note the predicates, sort and limit, selected columns, and caller: hot request path, batch job, or a locking transaction.

- Derived queries hide functions and wildcards: `IgnoreCase` generates `UPPER(col) = UPPER(?)`, which a plain index on `col` can't serve, and `Containing` / `EndingWith` bind `%value%` / `%value`, which no B-tree can seek. MySQL's default `utf8mb4_0900_ai_ci` collation already compares case-insensitively, so `IgnoreCase` there is pure cost. In PostgreSQL, index `upper(col)` to match the generated SQL.
- `Page<T>` adds a count query with the same predicates; `Slice<T>` and `List<T>` don't.
- A client `sort` parameter reaches `ORDER BY` unvalidated; allow-list sortable properties.
- An entity-level `@SQLRestriction` (soft delete, tenant) is appended to every load of that entity, so its column belongs in the indexes those loads use.

Keyword-to-SQL table and the method for turning the list into a minimal index set: `references/access-patterns.md`. The workflow for a whole table: `/java-backend:review-indexes`.

## Step 1: Find the expensive statements

- **MySQL**: the slow query log, or the Performance Schema statement digests (`sys.statement_analysis`). `SHOW PROFILE` / `SHOW PROFILES` are deprecated in favor of the Performance Schema.
- **PostgreSQL**: the `pg_stat_statements` extension. It must be loaded through `shared_preload_libraries`, which needs a server restart.
- **Application side**: count the statements per request in tests (`org.hibernate.SQL` logging or Hibernate statistics). Many small queries usually mean N+1 (`java-backend:jpa-hibernate`), not a missing index.

## Step 2: Read the real plan

- **MySQL**: `EXPLAIN` gives estimates; `EXPLAIN ANALYZE` runs the statement and adds actual timing and row counts per iterator. Since 9.5, plain `EXPLAIN` prints the iterator tree (`Index lookup on ...`, `Sort`, `Filter`), not the `type` / `key` / `Extra` table; `EXPLAIN FORMAT=TRADITIONAL` gives the table. Mapping: `references/mysql.md`.
- **PostgreSQL**: `EXPLAIN (ANALYZE, BUFFERS)` runs the statement and shows actual rows, time, and buffer hits and reads per node. For DML, wrap it in `BEGIN; ... ROLLBACK;`, because `ANALYZE` really executes the statement.
- Compare estimated with actual rows. A large mismatch points to stale or missing statistics (`ANALYZE TABLE` in MySQL, `ANALYZE` in PostgreSQL) before it points to a missing index.

Reading plans per database: `references/mysql.md`, `references/postgresql.md`.

## Step 3: Make the index fit the query

Both databases use B-tree indexes by default, and the same rules apply:

1. **Equality columns first, then one range or sort column.** In PostgreSQL's words, equality constraints on the leading columns plus an inequality on the first column without an equality limit the scanned part of the index; constraints on columns further right are only checked inside it.
2. **Leftmost prefix**: an index on `(a, b, c)` serves `a`, `a, b`, and `a, b, c`, but not `b` alone; a range on `b` ends the usable prefix. `LIKE 'x%'` is a range, `LIKE '%x'` can't seek. Skip scans (PostgreSQL 18+; MySQL only when the query reads nothing but index columns) rescue some cases; don't design for them.
3. **Sort through the index**: `WHERE customer_id = ? ORDER BY created_at DESC LIMIT 20` wants `(customer_id, created_at)`. The database then reads 20 index entries instead of sorting every match.
4. **Covering**: when the index holds every column the query needs, the table isn't read. In InnoDB, every secondary index already contains the primary key. In PostgreSQL, add the columns to the key or as `INCLUDE (...)` payload; index-only scans also depend on the visibility map, which `VACUUM` maintains.
5. **Selectivity is not the ordering rule.** Order columns by how the query constrains them (equality before range), not by distinct-value counts. A low-cardinality column alone rarely makes a useful index, but it is fine as an equality prefix. In PostgreSQL, a partial index (`WHERE status = 'PENDING'`) is often better.
6. **Every index costs writes and memory.** Remove unused and redundant indexes. In MySQL, make an index `INVISIBLE` first to test dropping it safely.
7. **Each row found through a secondary index costs a lookup back to the table** (the InnoDB clustered index by primary key, or the PostgreSQL heap), usually a random read. That is why the optimizer scans the table instead when a predicate matches a large share of rows, and why covering a hot, narrow query (a projection, not an entity) pays off. MySQL softens it with Index Condition Pushdown and Multi-Range Read.
8. **Locking statements need an index.** In InnoDB, `SELECT ... FOR UPDATE`, `UPDATE`, and `DELETE` lock every index record they scan. With no usable index, every row of the table is locked and inserts are blocked until commit. PostgreSQL locks only the rows a `FOR UPDATE` returns. Index the predicate of every `@Lock` query and `@Modifying` update or delete, and use a unique index when the lookup targets one row.
9. **Index foreign keys you join, load, or cascade by.** InnoDB creates that index automatically; PostgreSQL doesn't, so a lazy `@OneToMany` load or a parent delete scans the child table.

Details: `references/index-design.md`; lookups, covering, and locking: `references/index-lookups.md`.

## Step 4: Fix the query shape

- No functions or arithmetic on the indexed column (`YEAR(created_at) = 2024`): rewrite as a range, or index the expression (MySQL functional key parts, PostgreSQL expression indexes).
- Match types: in MySQL, comparing a **string column with a number** (`WHERE varchar_col = 123`) cannot use the index on that column.
- Use keyset pagination instead of large `OFFSET`s, in the form the database can seek with. **PostgreSQL**: the row value, `(created_at, id) < (?, ?)`; it applies the `OR` form only as a filter. **MySQL**: the expanded `created_at < ? OR (created_at = ? AND id < ?)`; after an equality such as `customer_id = ?`, it can't use the row value to narrow the index range. Spring Data's `Window` / `ScrollPosition.keyset()` always generates the `OR` form.
- `NOT IN (subquery)` returns no rows when the subquery yields a `NULL`; use `NOT EXISTS`.
- `OR` across different columns isn't automatically bad: MySQL can use Index Merge and PostgreSQL can combine indexes with bitmap scans. Check the plan before rewriting it into `UNION`.

Details: `references/query-patterns.md`.

## Step 5: Change schemas without outages

- **MySQL**: adding a secondary index is in-place and permits concurrent DML. Many column changes are `INSTANT`, but changing a column's data type copies the table and blocks DML. Every online DDL still needs a brief exclusive **metadata lock**: a long-running transaction on the table blocks the DDL, and the waiting DDL then blocks every later query on that table.
- **PostgreSQL**: plain `CREATE INDEX` blocks writes until it finishes. `CREATE INDEX CONCURRENTLY` doesn't, but it can't run inside a transaction block, and a failed build leaves an `INVALID` index behind that must be dropped. `ADD COLUMN` with a non-volatile default doesn't rewrite the table. Set a short `lock_timeout` for plain DDL, but not for a `CONCURRENTLY` build: that one waits for older transactions by design, and a timeout there is one of the ways to end up with the `INVALID` index.
- Flyway runs each migration in a transaction by default (`spring.flyway.execute-in-transaction=true`) and uses a transactional advisory lock on PostgreSQL. For a script containing `CREATE INDEX CONCURRENTLY`, set `executeInTransaction=false` in that script's configuration file **and** `spring.flyway.postgresql.transactional-lock=false`: otherwise the build waits for the transaction in which Flyway itself holds the lock.

## Step 6: Size the connection pool

A small pool with threads waiting for it beats a large pool that overloads the database. HikariCP's default is 10 connections; start from `(core_count * 2) + effective_spindle_count` and measure. Details, including virtual threads: `references/connection-pool.md`.

## When to Apply

- Reviewing repository methods, native queries, entity indexes, or migrations
- Deciding whether a table's indexes fit the queries the code sends to it
- A slow endpoint, a slow query log entry, or a plan to read
- Designing indexes for new access patterns
- Planning schema changes on large tables
- Connection pool timeouts or pool sizing

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **"Most selective column first" is a myth for composite indexes**: put equality columns first and the range or sort column last.
- **The type-conversion trap runs one way in MySQL**: `varchar_col = 123` can't use the index, while `int_col = '123'` can, because MySQL converts the constant.
- **A CTE isn't an optimization fence in MySQL**: it merges the CTE into the outer query when it can, and materializes it at most once otherwise, however often the query references it. PostgreSQL inlines a non-recursive, side-effect-free CTE that is referenced once, and materializes it otherwise (override with `MATERIALIZED` / `NOT MATERIALIZED`).
- **`COUNT(*)` vs `COUNT(1)`**: no difference in InnoDB; don't spend review comments on it.
- **`EXPLAIN` row counts are estimates**: confirm with `EXPLAIN ANALYZE` before concluding.
- **Expecting `type` / `Extra` columns from MySQL 9.7**: plain `EXPLAIN` prints a tree there. Read the tree, or ask for `FORMAT=TRADITIONAL`; don't ask the user to rerun because the columns are missing.
- **Index advice from MySQL doesn't transfer verbatim**: the clustered primary key, the implicit primary key in every secondary index, and `Using index` are InnoDB concepts. PostgreSQL tables are heaps, and index-only scans need a well-vacuumed visibility map.
- **Never `CREATE INDEX` on a busy PostgreSQL table without `CONCURRENTLY`**: it blocks all writes until it finishes.
- **Don't invent numbers**: never predict "98% faster" or "10% slower writes"; state what to measure and how.
- **Recommending one index per query**: list the table's other access paths first. One composite index often serves several of them through its leftmost prefix, and each extra index costs every write.
- **Assuming a locking query without an index locks one row**: in InnoDB it locks every row it scans. Under the default REPEATABLE READ, that also blocks inserts into the gaps.
- **Indexing `lower(email)` for a Spring Data `IgnoreCase` query on PostgreSQL**: the generated SQL compares `UPPER(...)`, so the expression index never matches.
- **Trusting `@Table(indexes = ...)` as the schema**: it only affects schema generation. The migrations (Flyway, Liquibase) or the live database are the truth.

## Sources

See the Sources section at the end of each reference file.
