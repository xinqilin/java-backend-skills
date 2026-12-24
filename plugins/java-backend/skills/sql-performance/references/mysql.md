# MySQL (InnoDB) Specifics

Baseline: MySQL 9.7 LTS with InnoDB. MySQL 8.4 LTS behaves the same except where noted. Releases after 9.7 are numbered by year and month (26.10.0 shipped in October 2026).

## Reading EXPLAIN

```sql
EXPLAIN FORMAT=TRADITIONAL SELECT ...;  -- the classic table (columns below)
EXPLAIN FORMAT=TREE SELECT ...;         -- iterator tree
EXPLAIN ANALYZE SELECT ...;             -- runs the statement: estimates vs. actual per iterator
```

**Since MySQL 9.5, a plain `EXPLAIN` prints the tree**, not the table: the `explain_format` default changed from `TRADITIONAL` to `TREE`. On 8.4 it still prints the table. Ask for `FORMAT=TRADITIONAL` when you want the columns, or read the tree with this mapping:

| Table (`type` / `Extra`) | Tree node |
|---|---|
| `ALL` | `Table scan on t` |
| `index` | `Index scan on t using idx` |
| `range` | `Index range scan on t using idx over (...)` |
| `ref`, `ref_or_null` | `Index lookup on t using idx (col=...)` |
| `eq_ref` | `Single-row index lookup on t using idx (...)` |
| `const` | `Constant row from t` |
| `Using index` (covering) | The access line starts with `Covering index` |
| `Using index condition` | `, with index condition: (...)` on the access line |
| `Using MRR` | `Index range scan (Multi-Range Read) on ...` |
| `Using index for skip scan` | `Index skip scan on t using idx` |
| `Backward index scan` | `(reverse)` on the access line |
| `Using filesort` | A `Sort: ...` node above the access |
| `Using where` | A `Filter: (...)` node above the access |

`EXPLAIN ANALYZE` runs the statement and reports, per iterator, the estimated cost and rows next to the actual time to first row, total time, rows, and loops.

Columns of `EXPLAIN FORMAT=TRADITIONAL` that matter most:

| Column | Look for |
|--------|----------|
| `type` | Join type, from best to worst: `system`, `const`, `eq_ref`, `ref`, `fulltext`, `ref_or_null`, `index_merge`, `unique_subquery`, `index_subquery`, `range`, `index`, `ALL`. `ALL` on a large table is a full scan; `index` is a full scan of an index |
| `key`, `key_len` | Which index is used, and how many bytes of it. A short `key_len` on a composite index means only its leftmost part is used |
| `rows`, `filtered` | Estimated rows examined, and the percentage left after the table condition |
| `Extra` | `Using index` (covering), `Using index condition` (index condition pushdown), `Using where`, `Using filesort` (sort not served by an index), `Using temporary` |

## Statistics

- `ANALYZE TABLE t;` refreshes index statistics.
- Histograms describe value distribution for columns without an index, or with skewed data: `ANALYZE TABLE t UPDATE HISTOGRAM ON col WITH 64 BUCKETS;`.

## Finding slow statements

- Slow query log, or Performance Schema statement digests (the `sys` schema's `statement_analysis` view summarizes them).
- `SHOW PROFILE` / `SHOW PROFILES` are deprecated; use Performance Schema query profiling instead.

## Index features worth knowing

- **Functional key parts**: `CREATE INDEX idx ON users ((lower(email)));` (note the double parentheses).
- **Descending key parts**: `(created_at DESC)` for mixed-direction sorts.
- **Invisible indexes**: `ALTER TABLE t ALTER INDEX idx INVISIBLE;` hides an index from the optimizer while it is still maintained, which makes dropping it reversible.
- **No partial indexes**: use a generated column and index it. A unique index allows multiple `NULL`s, so a generated column that is `NULL` for rows to ignore gives a "unique among active rows" constraint.

## Online DDL

| Operation | Instant | In place | Rebuilds table | Concurrent DML |
|-----------|---------|----------|----------------|----------------|
| Add a secondary index | No | Yes | No | Yes |
| Drop an index | No | Yes | No | Yes |
| Add a column | Yes* | Yes | No* | Yes* |
| Drop a column | Yes* | Yes | Yes | Yes |
| Change a column's data type | No | No | Yes | **No** |
| Extend a `VARCHAR` size | No | Yes* | No | Yes* |

`*` means conditions apply (see the MySQL manual's tables). Extending a `VARCHAR` is in place only while the length prefix stays the same size: crossing 255 **bytes** needs `ALGORITHM=COPY`, which blocks writes. With `utf8mb4` that is the step from 63 to 64 characters, so `VARCHAR(50)` → `VARCHAR(100)` copies the table. State the algorithm and lock explicitly, so MySQL fails fast instead of silently falling back to a blocking copy:

```sql
ALTER TABLE orders ADD INDEX idx_orders_customer_created (customer_id, created_at), ALGORITHM=INPLACE, LOCK=NONE;
```

### Metadata locks: the real outage risk

Online DDL takes a shared upgradeable metadata lock, then upgrades it to an exclusive one briefly: possibly during statement preparation, and always when committing the new table definition. From the MySQL manual:

- The DDL may have to wait for concurrent transactions that hold metadata locks on the table. A long-running or idle open transaction can make it time out.
- While it waits, the **pending exclusive metadata lock blocks every subsequent transaction on that table**.
- The wait is bounded by `lock_wait_timeout`, whose default is 31,536,000 seconds (one year).

So a forgotten open transaction (a connection left in a transaction by a batch job, or a long report query) turns a "non-blocking" index creation into a full table outage. Before running DDL, check for long transactions (`information_schema.innodb_trx`) and set a short `lock_wait_timeout` for the DDL session, so the DDL gives up instead of queueing everyone behind it.

## Locking and timeouts

- `innodb_lock_wait_timeout`: default 50 seconds of waiting for a row lock before error 1205.
- Deadlocks are detected and one transaction is rolled back with error 1213 (SQLSTATE 40001). Retry the whole transaction (`java-backend:transactions-consistency`).

## Sources

- MySQL 9.7, EXPLAIN Statement (`EXPLAIN ANALYZE`, `explain_format`): https://dev.mysql.com/doc/refman/9.7/en/explain.html
- MySQL 9.7, EXPLAIN Output Format (join types, Extra): https://dev.mysql.com/doc/refman/9.7/en/explain-output.html
- MySQL 9.7, ANALYZE TABLE (histograms): https://dev.mysql.com/doc/refman/9.7/en/analyze-table.html
- MySQL 9.7, SHOW PROFILES (deprecated): https://dev.mysql.com/doc/refman/9.7/en/show-profiles.html
- MySQL 9.7, CREATE INDEX: https://dev.mysql.com/doc/refman/9.7/en/create-index.html
- MySQL 9.7, Invisible Indexes: https://dev.mysql.com/doc/refman/9.7/en/invisible-indexes.html
- MySQL 9.7, Online DDL Operations: https://dev.mysql.com/doc/refman/9.7/en/innodb-online-ddl-operations.html
- MySQL 9.7, Online DDL Performance and Concurrency (metadata locks): https://dev.mysql.com/doc/refman/9.7/en/innodb-online-ddl-performance.html
- MySQL 9.7, InnoDB system variables: https://dev.mysql.com/doc/refman/9.7/en/innodb-parameters.html
- MySQL 9.7, Server System Variables (`lock_wait_timeout`): https://dev.mysql.com/doc/refman/9.7/en/server-system-variables.html
- MySQL 9.7 Release Notes, Changes in MySQL 9.5.0 (`explain_format` default changed from `TRADITIONAL` to `TREE`): https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-5-0.html
- MySQL Server 9.7.0 source, `sql/join_optimizer/explain_access_path.cc` (tree node names): https://github.com/mysql/mysql-server/blob/mysql-9.7.0/sql/join_optimizer/explain_access_path.cc
- MySQL 26.10 Release Notes (year.month numbering): https://dev.mysql.com/doc/relnotes/mysql/26.10/en/news-26-10-0.html
