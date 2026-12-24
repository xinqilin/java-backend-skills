---
name: review-indexes
description: Index audit for a table, entity, or repository - lists every query the code sends to the table (Spring Data methods, @Query, Specifications, SQL strings), checks them against the existing indexes, and proposes the minimal index set. Use when the user asks whether a table or repository has the right indexes.
argument-hint: "[entity | repository | table | directory]"
allowed-tools: Read, Grep, Glob
context: fork
agent: java-backend:data-architect
---

# Review Indexes

If the `data-architect` agent instructions (with "Step 0: Detect the stack") are not already in your context, as in Codex, where plugin agents do not load: read `../../agents/data-architect.md` (relative to this SKILL.md, not the working directory) and follow it, then read the SKILL.md of each skill in its `skills:` list (`java-backend:<skill>` is `../<skill>/SKILL.md`).

Target: `$ARGUMENTS` (an entity, a repository, a table name, or a directory). If empty, don't audit the whole codebase: list the entities with the most query methods and any `@Lock` or `@Modifying` queries, recommend which to audit first, give the command (`/java-backend:review-indexes <entity>`), and stop. This runs in the background and can't ask the user anything.

Judge the table's indexes against **every** statement the code sends to it, using the preloaded `java-backend:sql-performance` knowledge. The keyword-to-SQL table and the merging method are in that skill's `references/access-patterns.md`; lookups and locking are in `references/index-lookups.md`.

## Workflow

### Step 1: Resolve the table and its current indexes

- Map the target to its table(s): `@Entity` / `@Table(name = ...)`. Without an explicit name, Spring Boot's default naming turns `createdAt` into `created_at`.
- Existing indexes come from the **migrations**: Flyway (`db/migration/V*.sql`, plus Java migrations) or Liquibase changelogs, read in order, with later `DROP INDEX` / `ALTER TABLE` applied. `@Table(indexes = ...)`, `@Index`, and `@Column(unique = true)` matter only when the schema is generated.
- No migrations in the repository: do the audit from the mapping, state at the top that the existing indexes are unknown, and give the command that would complete it: `SHOW CREATE TABLE t` (MySQL) or `\d t` (PostgreSQL).
- Note the primary key, unique constraints, foreign keys, the collation of string columns (MySQL), and the table's rough size if anyone knows it.

### Step 2: List every access path

Search, then read each hit:

```bash
grep -rn "interface .*Repository.*<EntityName," --include=*.java --include=*.kt .
grep -rn -i "from <table>\|join <table>\|update <table>\|into <table>" --include=*.java --include=*.kt --include=*.xml --include=*.sql .
grep -rn "Specification<EntityName>\|Example.of\|createQuery\|createNativeQuery\|JdbcTemplate\|JdbcClient" --include=*.java --include=*.kt .
grep -rn "mappedBy = \"<field>\"\|@SQLRestriction\|@Lock(\|@Modifying" --include=*.java --include=*.kt .
```

For each path, write down the SQL it produces, marked **derived** (from the method name or mapping) or **observed** (from `org.hibernate.SQL` output the user provided). Include the SQL Hibernate issues on its own: lazy collection loads by foreign key, inherited `findById` / `findAllById`, derived `deleteBy`, cascades, and `@SQLRestriction` predicates.

### Step 3: Add the caller's context

For each path, find its callers (`grep -rn "methodName("`) and record:

- **Where it runs**: endpoint, batch job, consumer, admin screen. Frequency only if visible or stated; otherwise mark it unknown.
- **Locking**: `@Lock`, `FOR UPDATE`, `@Modifying` update or delete, or derived `deleteBy` inside a transaction.
- **Shape of the result**: one row, a page (`Page` adds a count query), or unbounded; entity or projection.
- **Client-controlled input**: a web `Pageable` whose `sort` reaches `ORDER BY`, or a Specification built from optional filters (list the combinations callers actually build).

### Step 4: Build the matrix and derive the index set

Fill the matrix, then apply the method in `access-patterns.md`: ideal index per path, merge by leftmost prefix, rank (locking and hot paths first), price the writes, diff against what exists.

Flag query shapes to fix **before** adding indexes: `IgnoreCase` on a case-insensitive collation, `Containing` / `EndingWith`, a `Page` whose total nobody uses, an unvalidated client sort, a `null` argument silently turning `=` into `IS NULL`, type or collation mismatches between joined columns.

### Step 5: Plan the rollout and the proof

- DDL as a **new** migration. Editing an applied migration fails Flyway's checksum validation.
- MySQL: `ALGORITHM=INPLACE, LOCK=NONE` for adding secondary indexes, and check for long transactions first (metadata lock). PostgreSQL: `CREATE INDEX CONCURRENTLY` in a non-transactional migration, after the same check and without a short `lock_timeout`, which would fail the build and leave an `INVALID` index.
- Drops: in MySQL, make the index `INVISIBLE` first and watch for regressions; in PostgreSQL, check `pg_stat_user_indexes.idx_scan` first.
- For each must-serve path: the `EXPLAIN` to run and the plan you expect. MySQL 9.5+ prints a tree by default: `Index lookup` or `Index range scan` `on t using <index>`, no `Sort` node (with `FORMAT=TRADITIONAL`: the index in `key`, `type` `ref` or `range`, no `Using filesort`). PostgreSQL: `Index Scan` / `Index Only Scan`, no `Sort` before the `Limit`.

## Output format

Write the report in the user's language. Keep code, SQL, and identifiers as-is.

```markdown
## Stack
<MySQL|PostgreSQL> <version> · Spring Boot <version> · Hibernate <version>

## Table
`<table>`: primary key, unique constraints, foreign keys, collation; size if known

## Existing indexes
| Index | Columns | Source (migration file:line) |

## Access paths
| # | Code (file:line) | SQL (derived/observed) | Predicates | Order / limit | Caller, frequency | Locking | Served by |

## Findings
### Priority 1 - Must fix
Locking paths without a usable index, hot paths that scan, duplicate-allowing gaps the code assumes are unique.
### Priority 2 - Should improve
Sorts not served by an index, redundant or unused indexes, query shapes that defeat indexes.

## Proposed changes
1. Query fixes (before/after code)
2. Index DDL as a new migration, with the paths each index serves
3. Indexes to drop, and how to drop them safely

## Verification
EXPLAIN per must-serve path, with the expected plan; what to measure before and after.

## Assumptions and open questions
Frequencies, data volume, distribution, and anything else you could not see.
```

## When to Apply

- "Does this table/repository have the right indexes?", "which indexes do we need for this entity?"
- Before adding an index for one slow query, to check the table's other access paths
- After adding several repository methods or a new access pattern to an existing table
- Suspected redundant or unused indexes

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **One index per query**: merge by leftmost prefix. Ten single-purpose indexes slow every write.
- **Presenting derived SQL as fact**: mark it derived; Hibernate's actual SQL (joins from fetch plans, `@SQLRestriction`, batch loads) can differ.
- **Ignoring the SQL nobody wrote**: lazy collection loads by foreign key, `findAllById`, derived `deleteBy`, and cascades hit the table too.
- **Treating `@Table(indexes = ...)` as the schema**: read the migrations.
- **Missing the locking paths**: a rarely called `@Lock` query without an index still locks every row it scans in InnoDB.
- **Counting the primary key as a gap, or adding `id` to a secondary index for sorting**: InnoDB already appends the primary key to every secondary index.
- **Inventing frequencies or row counts**: mark them unknown and say how the recommendation changes if they differ.
