# How Queries Read Through an Index: Row Lookups, Covering, and Locks

An index finds entries; the query usually still needs the row. Most index advice is really about how many row lookups a plan performs, and, in InnoDB, how many rows it locks along the way.

## The lookup back to the table

| | MySQL InnoDB | PostgreSQL |
|---|---|---|
| A secondary index entry holds | The indexed columns plus the **primary key** | The indexed columns plus a pointer (TID) to the heap row |
| Reading the rest of the row | A second B-tree descent: the clustered index, by primary key | A visit to the heap page the TID points to |
| Avoided when | Every column the query needs is in the index (including the primary key, which every secondary index carries) | Same, via an index-only scan, and the heap page is marked all-visible in the visibility map |
| `EXPLAIN` shows | `Extra: Using index` when no lookup happens; in the tree format (plain `EXPLAIN` since 9.5), the access line starts with `Covering index` | `Index Only Scan`, with `Heap Fetches: N` in `EXPLAIN ANALYZE` counting the heap visits that still happened |

Each lookup is a random read when the table doesn't fit in memory. That one fact explains most "why didn't it use my index" questions:

- **The optimizer prefers a full scan when a predicate matches a large share of the table.** The MySQL manual says so directly: an index that would make MySQL access "a very large percentage of the rows" loses to a sequential scan, which needs fewer seeks. A low-cardinality column (a status with three values) used alone is the classic case. A `LIMIT` changes the arithmetic, because only a few lookups are needed.
- **An index that matches the `ORDER BY` but doesn't cover the query is used for the sort only when that is cheaper** than scanning and sorting. `WHERE a = ? ORDER BY b LIMIT 20` on `(a, b)` reads 20 entries and does 20 lookups; without the `LIMIT`, a scan plus sort may win.
- **Covering is what removes lookups**, so it pays off on hot, narrow queries. In JPA that means a projection (interface or DTO) selecting only the indexed columns; an entity query selects every mapped column and can't be covered by a normal index.

## How MySQL reduces lookups

- **Index Condition Pushdown** (`Extra: Using index condition`; tree: `with index condition`): when part of the `WHERE` uses only index columns, InnoDB evaluates it on the index entry and reads the full row only for entries that pass. It applies to secondary indexes with `range`, `ref`, `eq_ref`, and `ref_or_null` access. With `(a, b)` and `WHERE a = ? AND b LIKE '%x%'`, the `b` condition is checked in the index before any lookup.
- **Multi-Range Read** (`Extra: Using MRR`; tree: `Index range scan (Multi-Range Read)`): for range scans on a secondary index, MySQL collects the primary keys first, sorts them, and reads rows in primary-key order, which turns random reads into a more sequential sweep. By default (`optimizer_switch` flags `mrr=on`, `mrr_cost_based=on`) the optimizer uses it when its cost model says it pays off.
- **Index extensions**: InnoDB appends the primary key to every secondary index, and the optimizer uses those columns for `ref`, `range`, sorting, and joins. An index on `(status, created_at)` is internally `(status, created_at, id)`, so it also serves `WHERE status = ? ORDER BY created_at DESC, id DESC`.

PostgreSQL's counterpart to MRR is the **bitmap scan**: `Bitmap Index Scan` collects the locations of matching rows, and `Bitmap Heap Scan` sorts them into physical order before reading, to make the separate fetches cheaper. It is still cheaper than a sequential scan only because not every page has to be visited.

## Large IN lists

To estimate rows for `col IN (v1, ..., vN)` on a non-unique index, MySQL either **dives** into the index twice per value (accurate) or uses index statistics (fast, less accurate). `eq_range_index_dive_limit` (default 200) is the switch point. A `findByIdIn(ids)` or `findAllById(ids)` with thousands of values therefore plans on statistics. Batch large id lists, and run `ANALYZE TABLE` when estimates look off. MySQL 9.7 can also skip index dives entirely for some single-table queries with a single-index `FORCE INDEX` hint.

## Skip scan: rarely the answer

- **MySQL** can skip-scan a composite index without a condition on its first column (`Extra: Using index for skip scan`; tree: `Index skip scan`), but only when the query reads **nothing but index columns**, touches one table, has no `GROUP BY` or `DISTINCT`, and has a range condition on a later column. An entity query that selects every column never qualifies.
- **PostgreSQL** 18+ can skip-scan B-tree indexes when the leading column has few distinct values; `EXPLAIN ANALYZE` shows `Index Searches: N`.
- Design indexes for the leftmost prefix. Treat skip scan as something that rescues an existing index, not a reason to choose a column order.

## Locks follow the index (InnoDB)

InnoDB locks the index records a locking statement **scans**, not just the rows that match its `WHERE`:

- `SELECT ... FOR UPDATE` / `FOR SHARE`, `UPDATE ... WHERE`, and `DELETE ... WHERE` lock every index record the search encounters. The locks are normally next-key locks, which also block inserts into the gap before each record. This is the default REPEATABLE READ behavior. Under READ COMMITTED, InnoDB locks no gaps (apart from foreign-key and duplicate-key checks), and for `UPDATE` and `DELETE` it releases the locks on non-matching rows after evaluating the `WHERE`. A scan without an index still reads every row, and many services run the default REPEATABLE READ.
- The MySQL manual: "If you have no indexes suitable for your statement and MySQL must scan the entire table to process the statement, every row of the table becomes locked, which in turn blocks all inserts by other users to the table."
- A search through a **unique** index for a single row takes only an index record lock.
- When the search uses a secondary index and the locks are exclusive, InnoDB also locks the matching clustered index records.

Consequences for Spring Data JPA code:

- `@Lock(PESSIMISTIC_WRITE)` on `findByExternalRef(ref)` with no index on `external_ref` makes every call lock the whole table until commit. A unique index turns that into a single-row lock.
- A `@Modifying` `update ... where status = :s` without a usable index locks every row it scans, not only the rows with that status.
- Atomic conditional updates (`java-backend:transactions-consistency`) are only cheap when their `WHERE` hits an index, ideally the primary key.

**PostgreSQL** is different. A top-level `SELECT ... FOR UPDATE` locks only the rows it actually returns, and there are no gap locks. A missing index there costs time, not extra locks. Under REPEATABLE READ and SERIALIZABLE, locking a row that changed after the transaction started raises an error, which the caller must retry.

## Sources

- MySQL 9.7, How MySQL Uses Indexes (large share of rows, covering, character sets): https://dev.mysql.com/doc/refman/9.7/en/mysql-indexes.html
- MySQL 9.7, Comparison of B-Tree and Hash Indexes (`LIKE`, `AND` groups, large-percentage rule): https://dev.mysql.com/doc/refman/9.7/en/index-btree-hash.html
- MySQL 9.7, Avoiding Full Table Scans: https://dev.mysql.com/doc/refman/9.7/en/table-scan-avoidance.html
- MySQL 9.7, ORDER BY Optimization (non-covering index used only when cheaper): https://dev.mysql.com/doc/refman/9.7/en/order-by-optimization.html
- MySQL 9.7, Index Condition Pushdown Optimization: https://dev.mysql.com/doc/refman/9.7/en/index-condition-pushdown-optimization.html
- MySQL 9.7, Multi-Range Read Optimization: https://dev.mysql.com/doc/refman/9.7/en/mrr-optimization.html
- MySQL 9.7, Use of Index Extensions: https://dev.mysql.com/doc/refman/9.7/en/index-extensions.html
- MySQL 9.7, Range Optimization (index dives, skip scan): https://dev.mysql.com/doc/refman/9.7/en/range-optimization.html
- MySQL 9.7, Server System Variables (`eq_range_index_dive_limit` default 200): https://dev.mysql.com/doc/refman/9.7/en/server-system-variables.html
- MySQL 9.7, Clustered and Secondary Indexes: https://dev.mysql.com/doc/refman/9.7/en/innodb-index-types.html
- MySQL 9.7, Locks Set by Different SQL Statements in InnoDB: https://dev.mysql.com/doc/refman/9.7/en/innodb-locks-set.html
- MySQL 9.7, Transaction Isolation Levels (gap locking under READ COMMITTED): https://dev.mysql.com/doc/refman/9.7/en/innodb-transaction-isolation-levels.html
- PostgreSQL 19, Index-Only Scans and Covering Indexes (visibility map): https://www.postgresql.org/docs/19/indexes-index-only-scans.html
- PostgreSQL 19, Using EXPLAIN (`Heap Fetches`, `Index Searches`, bitmap scans): https://www.postgresql.org/docs/19/using-explain.html
- PostgreSQL 19, Explicit Locking (`FOR UPDATE`): https://www.postgresql.org/docs/19/explicit-locking.html
- PostgreSQL 19, SELECT (locking clause locks only returned rows): https://www.postgresql.org/docs/19/sql-select.html
