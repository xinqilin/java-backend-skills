---
name: transactions-consistency
description: "@Transactional read-modify-write, @Version, @Lock, and isolation anomalies (lost update, write skew, phantoms) as MySQL InnoDB and PostgreSQL actually behave; idempotency keys, outbox, read replicas and read-your-writes. Use when code writes shared rows, reads from a replica, or a design must stay consistent under concurrency."
user-invocable: false
allowed-tools: Read, Grep, Glob
---

# Transactions and Consistency

A transaction is not a concurrency guard by itself. Correctness depends on the isolation level actually in effect and on how the specific database implements it. MySQL InnoDB and PostgreSQL differ in ways that change which code is safe.

## Step 1: Establish the isolation level in effect

- Database default: **MySQL InnoDB = REPEATABLE READ**, **PostgreSQL = READ COMMITTED**
- Overrides: `@Transactional(isolation = ...)`, `spring.datasource.hikari.transaction-isolation`, server settings (`transaction_isolation` in MySQL, `default_transaction_isolation` in PostgreSQL)
- Without an explicit transaction, each statement commits on its own (autocommit), so a read and a later write are not even in the same transaction.

## Step 2: Find the anomaly each write path is exposed to

| Anomaly | Shape in application code | MySQL InnoDB, REPEATABLE READ (default) | PostgreSQL, READ COMMITTED (default) |
|---------|---------------------------|------------------------------------------|---------------------------------------|
| Lost update | Read a row, compute in Java, write the result back | **Possible.** `UPDATE` acts on the latest committed row version, not the snapshot the `SELECT` saw, and no error is raised | **Possible.** Same read-modify-write pattern; RC never aborts the second writer |
| Write skew | Check a condition over several rows, then write a different row | **Possible** with plain `SELECT` (snapshot reads take no locks) | **Possible** at RC and at REPEATABLE READ (snapshot isolation) |
| Phantom | A range check followed by an insert that would have matched it | Plain `SELECT` reads a snapshot; locking reads and DML lock the range (next-key locks) | Possible at RC; PostgreSQL's REPEATABLE READ prevents phantom reads |

PostgreSQL REPEATABLE READ *detects* the lost-update case: the second writer fails with `could not serialize access due to concurrent update` (SQLSTATE 40001), so the transaction must be retried. MySQL REPEATABLE READ has no such check. Details and timelines: `references/isolation-by-database.md`.

## Step 3: Pick the guard

Prefer the first one that fits:

1. **Atomic conditional update**: let the database do the read-modify-write in one statement and check the affected-row count.
   ```java
   @Modifying
   @Query("update Product p set p.stock = p.stock - :qty where p.id = :id and p.stock >= :qty")
   int decrementStock(@Param("id") long id, @Param("qty") int qty); // 0 rows = rejected
   ```
   Correct under both databases' defaults: InnoDB evaluates the `WHERE` against the latest committed row, and PostgreSQL READ COMMITTED re-evaluates it after a concurrent update commits. Run it inside a transaction: declared query methods get no transaction by default.
2. **Optimistic locking**: a `@Version` column; the losing writer gets `ObjectOptimisticLockingFailureException`. Best when conflicts are rare.
3. **Pessimistic locking**: `@Lock(LockModeType.PESSIMISTIC_WRITE)` issues `SELECT ... FOR UPDATE` (on PostgreSQL, Hibernate emits `FOR NO KEY UPDATE`, which doesn't block inserts of child rows). **Lock on the first read**: a lock query for an entity this persistence context already loaded returns the managed instance with its old values, so the update is still lost; use `entityManager.refresh(e, LockModeType.PESSIMISTIC_WRITE)` there. Keep the transaction short and lock rows in a consistent order.
4. **Constraints**: a `UNIQUE` constraint for "at most one", a PostgreSQL `EXCLUDE USING gist` constraint for "no overlap". They also cover rows that don't exist yet, which row locks cannot.
5. **SERIALIZABLE + retry**: PostgreSQL's serializable isolation (SSI) prevents write skew in general, at the cost of retrying failed transactions. MySQL's SERIALIZABLE turns plain `SELECT`s into `SELECT ... FOR SHARE` inside transactions, which blocks and deadlocks instead.

Code for each guard, queue processing with `SKIP LOCKED`, and retry wiring: `references/guards-and-retries.md`.

### Then check every other writer of the row

A guard holds only if every write path to that row respects it. List the writers of each guarded column (setters flushed by dirty checking, `@Modifying` queries, native SQL, batch jobs) and check them in pairs:

- **Dirty checking undoes an atomic update.** Hibernate's `UPDATE` sets every updatable column by default, not only the changed ones. A transaction that loads a `Product` and changes only `price` also writes back the `stock` it read, erasing a `decrementStock` that committed in between. Fix it with `@DynamicUpdate` on the entity, an `@Modifying` update of that one column, or a lock on the first read.
- **Bulk updates don't increment `@Version`**, so adding `@Version` alone doesn't catch that case. Increment it in the query too (`p.version = p.version + 1`, or HQL `update versioned`).
- **The root's `@Version` doesn't cover its children.** Adding to a `mappedBy` collection leaves the root's version unchanged. For a rule across children ("at most 10 lines"), load the root with `LockModeType.OPTIMISTIC_FORCE_INCREMENT` or change a column on it.

## Step 4: Retry correctly

- Retry the **whole transaction**, never a statement inside it: each attempt must start a new transaction.
- Retryable failures: PostgreSQL 40001 (`serialization_failure`) and 40P01 (`deadlock_detected`); MySQL error 1213 `ER_LOCK_DEADLOCK` (SQLSTATE 40001). In Spring they surface as subclasses of `ConcurrencyFailureException`, the common parent of the optimistic and pessimistic locking failures.
- Spring Framework 7: `@Retryable(includes = ConcurrencyFailureException.class)` with `@EnableResilientMethods`. It wraps `@Transactional` even on the same method, so every attempt opens a new transaction. The exception is a caller that already has one: the attempts then join it, and its commit fails with `UnexpectedRollbackException`. With Spring Retry (Boot 3.x), put the retry on a caller bean instead of relying on advice order.
- MySQL error 1205 (lock wait timeout) rolls back only the statement by default. Let it propagate so the whole transaction rolls back; catching it and continuing commits half the work.
- Make side effects idempotent: a retried transaction must not send a second email or publish a second event.

## Step 5: Keep transactions short

- No HTTP calls, message publishing, or file I/O inside a database transaction. (An outbox relay that publishes a small batch while holding its row locks is the usual exception.)
- Every open transaction holds a pooled connection, and row locks are held until commit.
- `REQUIRES_NEW` holds the outer connection while taking a second one; Spring's own docs warn that this can exhaust the pool and deadlock unless the pool exceeds the number of concurrent threads by at least one.

## Patterns for data across systems (DDIA)

Ideas from *Designing Data-Intensive Applications* (Kleppmann), applied to Spring:

- **Idempotency key**: store the client's key in the same transaction as the effect, unique per caller and operation, not on the key alone: two clients can send the same key.
- **Transactional outbox**: write the event row in the same transaction as the state change and relay it afterwards; never write to the database and a broker as two separate steps. A relay, sync, or export that polls `id > :last` or `updated_at > :last` skips rows that commit late; poll by status instead.
- **Replica lag**: reads routed to a replica can miss the user's own write. For read-your-writes without moving the reads to the primary, carry the write's LSN (`pg_current_wal_insert_lsn()` after the commit) with the user; on a PostgreSQL 19 replica, run `WAIT FOR LSN '<lsn>' WITH (TIMEOUT '...', NO_THROW)` before the read, outside a transaction or as its first statement, and fall back to the primary on `timeout`.
- **Hot keys**: a single counter row that every request updates serializes all of them.

Details: `references/distributed-data.md`.

## When to Apply

- Code that reads and then writes shared rows: balances, stock, quotas, counters, bookings, status transitions
- Choosing an isolation level, a lock, or a constraint
- Reviewing `@Transactional` boundaries, retries, or `REQUIRES_NEW`
- Designing idempotent APIs, event publishing, or read-replica routing

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **"REPEATABLE READ prevents lost updates" is false for MySQL**: InnoDB applies the `UPDATE` to the latest committed version and raises no error. Only PostgreSQL's REPEATABLE READ aborts the second writer.
- **`@Transactional` is not a lock**: two concurrent transactions running read-modify-write still lose an update under both databases' default isolation levels.
- **`synchronized` on a `@Transactional` method doesn't protect the data**: the proxy commits after the method returns and the monitor is released, so another thread can read the pre-commit state. It also does nothing across instances.
- **`@Version` conflicts surface at flush or commit**: often after the service method's last line. Handle `ObjectOptimisticLockingFailureException` where the transaction ends, not inside the method.
- **A row lock cannot protect a row that doesn't exist yet**: `FOR UPDATE` on an empty result locks nothing in PostgreSQL. InnoDB takes only a gap lock at REPEATABLE READ, which two transactions can hold together, so each then blocks the other's insert until one is rolled back as a deadlock. Use a unique constraint with an insert-if-absent statement (`ON CONFLICT DO NOTHING`, `ON DUPLICATE KEY UPDATE`), a parent-row lock that every writer takes explicitly, or SERIALIZABLE.
- **Inserting a child, then updating its parent, can deadlock on InnoDB**: the insert's foreign-key check takes a shared lock on the parent, two transactions hold it together, and each then needs the exclusive one. Hibernate flushes inserts before updates, so "add a line, bump the order's total or version" has this shape by default. Lock or update the parent first.
- **`SKIP LOCKED` gives an inconsistent view by design**: use it for queue-like tables only, never for general reads.
- **`readOnly = true` is not a write firewall**: with JPA it sets flush mode `MANUAL`, marks the session read-only, and flags the JDBC connection read-only. Whether the database itself rejects writes depends on the driver and database.
- **PostgreSQL sequences are not transactional**: values consumed by rolled-back transactions are gone, so gaps in IDs are normal.

## Sources

See the Sources section at the end of each reference file.
