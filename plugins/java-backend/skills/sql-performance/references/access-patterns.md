# From Data Access Code to Access Patterns

An index is judged against **every statement that reaches its table**, not one query. This file lists where those statements come from in a Spring Data JPA codebase (and in plain SQL strings in any language), what SQL each produces, and how to turn the list into a minimal set of indexes. `/java-backend:review-indexes` runs this as a workflow.

## Where the statements come from

| Source | How to find it | What reaches the database |
|---|---|---|
| Derived repository methods | Methods on interfaces extending `Repository`/`JpaRepository` | SQL built from the method name (table below) |
| `@Query` (JPQL, or SQL with `nativeQuery = true`) | The annotation on repository methods | The JPQL translated by Hibernate, or the native SQL as written |
| Specifications, Criteria, Query by Example, Querydsl | `Specification`, `CriteriaBuilder`, `Example.of`, `JPAQueryFactory` | One SQL shape per **combination of predicates actually built** by callers |
| `JdbcTemplate`, `JdbcClient`, SQL strings in any language | String literals containing the table name | The SQL as written; check bind types against column types |
| Inherited `CrudRepository` methods | `findById`, `findAllById`, `existsById`, `deleteById` | Primary key lookups, an `IN` list for `findAllById` |
| SQL Hibernate issues on its own | Mappings, not methods: `@OneToMany(mappedBy)`, `@ManyToOne`, `@BatchSize`, cascades | Lazy collection loads `where <fk> = ?`; batch fetching loads several owners' collections per statement; cascade and orphan removal delete children by primary key |
| Restrictions added to every query | `@SQLRestriction` on the entity or collection (soft delete, tenant) | The fixed predicate is appended to entity and collection loads, and can't be turned off at runtime |

## Derived query keywords and their index impact

| Keyword | SQL predicate | Seekable on a B-tree index? |
|---|---|---|
| `Is`, `Equals`, (none) | `col = ?`, or `col IS NULL` when the argument is `null` | Yes. A `null` argument silently changes the query shape |
| `Between`, `LessThan`, `GreaterThan(Equal)`, `After`, `Before` | Range | Yes, as the last useful column |
| `In` | `col IN (?)` | Yes; very long lists change how MySQL estimates rows (`index-lookups.md`) |
| `StartingWith` | `col LIKE 'value%'` | Yes in MySQL. In PostgreSQL only with the C collation or a `text_pattern_ops` / `varchar_pattern_ops` index |
| `EndingWith`, `Containing` | `col LIKE '%value'`, `col LIKE '%value%'` | **No**: a leading wildcard can't seek. Consider full-text search, or a prefix match if the product allows it |
| `IgnoreCase` | `UPPER(col) = UPPER(?)` | **No** for a plain index on `col`. MySQL: the default `utf8mb4_0900_ai_ci` collation already compares case-insensitively, so drop `IgnoreCase`. PostgreSQL: index `upper(col)`; an index on `lower(col)` doesn't match the generated SQL |
| `Not`, `NotIn`, `NotLike` | `<>`, `NOT IN`, `NOT LIKE` | Rarely useful: they match most of the table |
| `IsNull`, `IsNotNull`, `True`, `False` | `IS NULL`, `= true` | `IS NULL` can use an index; booleans alone rarely help (low cardinality) |
| `OrderBy...` | `ORDER BY` | Served by the index only if the equality columns come first (`index-design.md`) |
| `First`, `Top<N>` | `LIMIT` | Makes an index that delivers the order cheap, even when it doesn't cover the query |

Query by Example with `ignoreCase()` generates `LOWER(col)`, not `UPPER(col)`. Match the expression the code actually generates.

## Paging and sorting

- `Page<T>` runs the content query plus a **count query** with the same predicates, unless the first page already holds every row. `Slice<T>` and `List<T>` skip it. The count can't use `LIMIT`, so it reads every matching index entry.
- `Pageable` resolved from a web request carries the client's `sort` parameter **without validation** (Spring Data's own documentation says so), including `,ignorecase`, which sorts by `LOWER(col)`. Only mapped properties pass, but any of them can reach `ORDER BY`, and no index set can serve them all: allow-list the sortable ones.
- Deep `OFFSET`s read and discard every skipped row; see keyset pagination in `query-patterns.md`.

## Context per access path

Record these for each statement before deciding anything:

- **Caller and frequency**: a request path (and which endpoint), a batch job, an admin screen, a message consumer. Hot paths must be served by an index; a nightly report can scan. Ask when the frequency isn't visible; never invent it.
- **Locking**: is it a locking read (`@Lock`, `FOR UPDATE`), a `@Modifying` update or delete, or a derived `deleteBy` (which loads the rows, then deletes them one by one)? In InnoDB, locking statements lock what they scan, so they need an index even when they are rare (`index-lookups.md`).
- **Result size and columns**: one row, a page, or unbounded. Entity or projection: only a projection can be covered.
- **Data distribution, when known**: a predicate that matches a large share of the table won't use the index, whatever you create.

## From the list to a minimal index set

1. **Write the ideal index per access path**: equality columns (any order among them), then at most one range or sort column, then (optionally, for hot narrow projections) the remaining selected columns for covering.
2. **Merge by leftmost prefix**: `(a)` is redundant next to `(a, b)` unless it is unique. Order the equality columns so that one index's prefix serves as many paths as possible. In InnoDB, every secondary index already ends with the primary key, so `(status, created_at)` also serves `ORDER BY created_at, id`.
3. **Rank by need**: locking paths and hot paths first; then frequent reads; rare paths can scan.
4. **Price the writes**: every index is updated on insert and on updates of its columns, and in PostgreSQL an indexed column that changes disables HOT updates. Five well-merged indexes beat ten single-purpose ones.
5. **Diff against what exists**: missing (no index serves a must-serve path), redundant (a prefix of another non-unique index), unused (no path uses it; confirm with `sys.schema_unused_indexes` or `pg_stat_user_indexes` before dropping, and make it `INVISIBLE` first in MySQL).
6. **Fix the query before adding an index** when the shape defeats any index: `IgnoreCase` on a case-insensitive collation, `Containing` where a prefix match would do, a `Page` nobody needs the total of, an unvalidated client sort.
7. **Verify** each must-serve path with `EXPLAIN` on production-like data, and name the plan you expect: on MySQL 9.5+, whose plain `EXPLAIN` prints a tree, `Index lookup` / `Index range scan ... using <index>` and no `Sort` node; with `FORMAT=TRADITIONAL`, `type: ref`/`range`, the index in `key`, no `Using filesort` (`mysql.md` maps the two).

## Sources

- Spring Data JPA, query methods (keyword table, `IgnoreCase` → `UPPER`, `LIKE` bindings, derived delete queries): https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
- Spring Data JPA, Query by Example (case-insensitive matching uses `LOWER`): https://docs.spring.io/spring-data/jpa/reference/repositories/query-by-example.html
- Spring Data JPA source, `JpaQueryExecution` (`Page` runs a count query; collections don't): https://github.com/spring-projects/spring-data-jpa/blob/main/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java
- Spring Data JPA source, `QueryUtils.toJpaOrder` (ignore-case sorting uses `lower`): https://github.com/spring-projects/spring-data-jpa/blob/main/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/QueryUtils.java
- Spring Data Commons, Web support (`sort` request parameters are not validated): https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html
- Jakarta Persistence 3.2, `Table.indexes` ("only used if table generation is in effect"): https://jakarta.ee/specifications/persistence/3.2/apidocs/
- Hibernate ORM User Guide, `@SQLRestriction`: https://docs.hibernate.org/orm/7.4/userguide/html_single/
- MySQL 9.7, Case Sensitivity in String Searches (default `utf8mb4_0900_ai_ci` is case-insensitive): https://dev.mysql.com/doc/refman/9.7/en/case-sensitivity.html
- MySQL 9.7, Comparison of B-Tree and Hash Indexes (`LIKE` with a leading wildcard): https://dev.mysql.com/doc/refman/9.7/en/index-btree-hash.html
- MySQL 9.7, Use of Index Extensions: https://dev.mysql.com/doc/refman/9.7/en/index-extensions.html
- PostgreSQL 19, Operator Classes (`text_pattern_ops` for `LIKE` outside the C locale): https://www.postgresql.org/docs/19/indexes-opclass.html
- PostgreSQL 19, Indexes on Expressions: https://www.postgresql.org/docs/19/indexes-expressional.html
