# Schema Changes Across Deploys

How to sequence schema changes so that every version of the service that is running at the time keeps working. How a single DDL statement locks a table (`ALGORITHM`/`LOCK`, metadata locks, `CONCURRENTLY`, `lock_timeout`) is in `java-backend:sql-performance` (`references/mysql.md`, `references/postgresql.md`).

## Why the order matters

- During a rolling deploy, the old and the new version run at the same time against one schema, and a rollback brings the old version back. Each migration must work with the code before it and the code after it.
- Spring Boot runs Flyway and Liquibase migrations on startup. The first new instance migrates the schema while old instances are still serving traffic.
- Hibernate reads and writes every column an entity maps. An old version keeps selecting a column that was dropped or renamed, and fails. It leaves out columns it doesn't map on `INSERT`, so a new `NOT NULL` column without a default breaks its inserts: MySQL's default `sql_mode` includes `STRICT_TRANS_TABLES`, which makes a missing value an error, and PostgreSQL rejects the `NULL`.
- `spring.jpa.hibernate.ddl-auto=validate` checks that every mapped table and column exists with a compatible type, and ignores columns the entity doesn't map. An added column passes the old version's validation; a dropped or renamed mapped column fails it at startup. With a non-embedded database and no setting, Boot uses `none`.

## Expand, migrate, contract

Split a breaking change into steps that are each compatible with the version before and after them. Each arrow below is a separate deploy.

| Change | Steps |
|---|---|
| Add a required column | Add it nullable or with a default → deploy code that writes it → backfill → add `NOT NULL` (see "Constraints on large tables") |
| Rename a column | Add the new column → write both, read the old → backfill → read the new → make the old column nullable, then stop writing it → drop the old |
| Change a column's type | Same as a rename, with a new column of the new type |
| Drop a column | If it is `NOT NULL` without a default, make it nullable → remove the mapping and every read and write → drop the column in a later release |
| Add a unique or check constraint | Fix the existing data and make the code guarantee the rule → add the constraint |
| Move data to another table | Write both → backfill → read the new → stop writing the old → drop |

- In MySQL, renaming a column (same type and nullability) is an instant, metadata-only change. That makes it cheap for the database and immediately fatal for every running instance that still maps the old name.
- The release that stops writing a column leaves it out of its `INSERT`s. A `NOT NULL` column without a default then rejects every new row, in that release and until the drop, so relax the constraint first. That also keeps a rollback safe.
- `INSTANT` has been the default algorithm for `ADD COLUMN` since MySQL 8.0.12.
- Flyway validates applied migrations by checksum (`spring.flyway.validate-on-migrate`, default `true`) and refuses out-of-order versions (`spring.flyway.out-of-order`, default `false`). Every step is a new migration; never edit an applied one.

## Constraints on large tables

A plain `ADD CONSTRAINT` or `SET NOT NULL` scans the whole table under a lock that blocks writes.

| | PostgreSQL | MySQL |
|---|---|---|
| Check or foreign key | `ADD CONSTRAINT ... NOT VALID` (brief lock, enforced for new rows), then `VALIDATE CONSTRAINT`, which allows writes | Adding a foreign key is in place only with `foreign_key_checks=OFF`, which skips checking existing rows; otherwise it copies the table |
| Unique | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT ... UNIQUE USING INDEX` | `ADD UNIQUE KEY` is in place and allows concurrent DML |
| `NOT NULL` | Validate a `CHECK (col IS NOT NULL)` as above first; `SET NOT NULL` then skips the scan | In place, but rebuilds the table |

## Backfills

- Never backfill with one `UPDATE` over the whole table. It holds a lock on every changed row until it commits, and in InnoDB a statement without a usable index locks every row it scans (`sql-performance` → `index-lookups.md`). In PostgreSQL, one long transaction also holds back `VACUUM` for its whole duration.
- Work in batches by primary key range (`WHERE id > :last AND id <= :last + 1000`), each batch its own short transaction, and record the last key so the job can resume. Throttle between batches.
- MySQL supports `DELETE ... ORDER BY ... LIMIT n`. PostgreSQL has no `LIMIT` on `DELETE`; use key ranges, or the `ctid` batch pattern its manual shows.
- Run large backfills as a job, not inside a Flyway migration: migrations run during startup, so the instance doesn't start until the backfill finishes.

## Retention and partitioning

- Deleting old rows in batches works like a backfill. Partitioning by time turns retention into a metadata operation: MySQL `ALTER TABLE ... DROP PARTITION`; PostgreSQL `DROP TABLE` on the partition or `ALTER TABLE ... DETACH PARTITION`. The PostgreSQL manual calls this far faster than a bulk `DELETE`, and it leaves no `VACUUM` work behind.
- Partitioning constrains the keys:
  - MySQL: every unique key, including the primary key, must use every column in the partitioning expression. Partitioned InnoDB tables can't have foreign keys, and can't be referenced by them.
  - PostgreSQL: a unique or primary key on a partitioned table must include all partition key columns, and the partition key can't contain expressions.
  - So a table partitioned by `created_at` can't have `id` alone as its primary key. With `(id, created_at)`, the database no longer guarantees that `id` alone is unique; the id generator must.
- Decide on partitioning before the table is large. In MySQL, `ALTER TABLE ... PARTITION BY` copies the table and blocks writes while it does. In PostgreSQL, a regular table can't be turned into a partitioned one; you create a partitioned table and attach the old table as a partition, or copy the data.

## Soft delete

- `@SQLRestriction("deleted = false")` adds the predicate to every entity and collection load (`sql-performance` → `access-patterns.md`), so it belongs in the indexes that serve those queries.
- A unique constraint still counts deleted rows: a deleted user blocks the email address forever. In PostgreSQL, use a partial unique index (`WHERE NOT deleted`); in MySQL, a unique index on a generated column that is `NULL` for deleted rows (`sql-performance` → `mysql.md`).
- Soft-deleted rows still take space in the table and every index. Archive them out once they outnumber the live ones.

## Sources

- Martin Fowler's bliki, Parallel Change (expand, migrate, contract): https://martinfowler.com/bliki/ParallelChange.html
- Spring Boot 4.2 how-to, Database Initialization (Flyway and Liquibase run on startup, `ddl-auto` defaults): https://docs.spring.io/spring-boot/4.2/how-to/data-initialization.html
- Spring Boot 4.2 application properties (`spring.flyway.validate-on-migrate`, `spring.flyway.out-of-order`, `spring.jpa.hibernate.ddl-auto`): https://docs.spring.io/spring-boot/4.2/appendix/application-properties/index.html
- Hibernate ORM 7.4.15 source, `AbstractSchemaValidator` (validates mapped tables and columns only): https://github.com/hibernate/hibernate-orm/blob/7.4.15/hibernate-core/src/main/java/org/hibernate/tool/schema/internal/AbstractSchemaValidator.java
- MySQL 9.7, Online DDL Operations (instant column rename, `INSTANT` default for `ADD COLUMN`, `PARTITION BY` only with `ALGORITHM=COPY`): https://dev.mysql.com/doc/refman/9.7/en/innodb-online-ddl-operations.html
- MySQL 9.7, Server System Variables (`sql_mode` default): https://dev.mysql.com/doc/refman/9.7/en/server-system-variables.html
- MySQL 9.7, DELETE Statement (`LIMIT`): https://dev.mysql.com/doc/refman/9.7/en/delete.html
- MySQL 9.7, Partitioning Keys, Primary Keys, and Unique Keys: https://dev.mysql.com/doc/refman/9.7/en/partitioning-limitations-partitioning-keys-unique-keys.html
- MySQL 9.7, Partitioning Limitations Relating to Storage Engines (no foreign keys with InnoDB): https://dev.mysql.com/doc/refman/9.7/en/partitioning-limitations-storage-engines.html
- MySQL 9.7, ALTER TABLE Partition Operations (`DROP PARTITION`): https://dev.mysql.com/doc/refman/9.7/en/alter-table-partition-operations.html
- PostgreSQL 19, Table Partitioning (unique constraints, dropping and detaching partitions, no conversion of a regular table): https://www.postgresql.org/docs/19/ddl-partitioning.html
- PostgreSQL 19, ALTER TABLE (`NOT VALID`, `VALIDATE CONSTRAINT`, `USING INDEX`, `SET NOT NULL` with a valid check): https://www.postgresql.org/docs/19/sql-altertable.html
- PostgreSQL 19, DELETE (no `LIMIT`, batch pattern): https://www.postgresql.org/docs/19/sql-delete.html
