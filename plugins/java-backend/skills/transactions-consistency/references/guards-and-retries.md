# Concurrency Guards and Retries in Spring Data JPA

Each guard below is shown the way it appears in a Spring Boot service. Choose the weakest one that removes the anomaly; stronger guards cost throughput.

## 1. Atomic conditional update

```java
public interface ProductRepository extends JpaRepository<Product, Long> {

    @Modifying
    @Query("update Product p set p.stock = p.stock - :qty where p.id = :id and p.stock >= :qty")
    int decrementStock(@Param("id") long id, @Param("qty") int qty);
}

@Service
class OrderService {
    @Transactional
    public void reserve(long productId, int qty) {
        if (productRepository.decrementStock(productId, qty) == 0) {
            throw new OutOfStockException(productId);
        }
        // ... insert the order line in the same transaction
    }
}
```

- The database re-checks `stock >= :qty` against the latest committed row: InnoDB because `UPDATE` reads the current version, PostgreSQL READ COMMITTED because it re-evaluates the `WHERE` clause after a concurrent writer commits.
- Under PostgreSQL REPEATABLE READ or SERIALIZABLE, the same statement can fail with 40001 and must be retried.
- Declared query methods get no transaction by default: call them inside a `@Transactional` method, or annotate the repository method.
- A bulk JPQL update bypasses the persistence context. A `Product` already loaded in this transaction keeps its old `stock`: don't load it first, or use `@Modifying(flushAutomatically = true, clearAutomatically = true)`. Clearing without flushing silently drops pending changes to other entities.
- The guard covers this statement only. Any other transaction that loads the same `Product` and changes another field writes back every column, including the old `stock`, because Hibernate's default `UPDATE` isn't limited to dirty columns:

```java
@Transactional
public void changePrice(long id, BigDecimal price) {
    productRepository.findById(id).orElseThrow().setPrice(price);
    // update products set price=?, stock=?, title=? where id=?   <- stale stock overwrites a committed decrement
}
```

  Put `@DynamicUpdate` (`org.hibernate.annotations`) on the entity, or update the price with its own `@Modifying` query. `@Version` alone doesn't detect it, because the bulk decrement doesn't increment the version; add `p.version = p.version + 1` to the query (or HQL `update versioned`) if the entity has one.

## 2. Optimistic locking

```java
@Entity
class Account {
    @Id Long id;
    @Version Long version; // a non-primitive version also tells Spring Data whether the entity is new
    BigDecimal balance;
}
```

- Hibernate adds `where id = ? and version = ?` to the `UPDATE`; when another transaction got there first, the losing writer fails and Spring throws `ObjectOptimisticLockingFailureException`, a subclass of `OptimisticLockingFailureException`.
- The failure happens at flush or commit, which is usually after the last line of the service method. Catch it at the caller, or retry there.
- The version covers the entity's own row. Adding or removing rows in a `mappedBy` collection doesn't change the root's version, so an invariant across children needs `@Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)` on the query that loads the root, or a change to one of its columns.
- Good when conflicts are rare. Under heavy contention on one row, most attempts fail and retry; prefer an atomic update or a lock.

## 3. Pessimistic locking

```java
public interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)            // FOR UPDATE; FOR NO KEY UPDATE on PostgreSQL
    @Query("select a from Account a where a.id = :id")
    Optional<Account> findForUpdate(@Param("id") long id);
}
```

- The lock is held until the transaction ends, so keep that transaction short and free of remote calls.
- Make the locking query the first read of that entity in the persistence context. If it is already managed, Hibernate runs the locking `SELECT` but returns the managed instance with its old field values, and the update is lost despite the lock. Use `entityManager.refresh(account, LockModeType.PESSIMISTIC_WRITE)` when it may be loaded already. Open Session in View widens this window to the whole request.
- PostgreSQL's `FOR NO KEY UPDATE` doesn't conflict with the `FOR KEY SHARE` lock of a child insert's foreign-key check. Locking a parent row to serialize work on its children therefore works only if every writer takes that lock explicitly.
- When a transaction locks several rows, always lock them in the same order (for example by ascending id). Inconsistent order is the classic deadlock.
- Waiting differs by database. MySQL waits up to `innodb_lock_wait_timeout` (default 50 s) and then fails with error 1205. PostgreSQL waits indefinitely by default (`lock_timeout = 0`) unless a lock timeout is set. Decide on a timeout explicitly.
- In PostgreSQL, `FOR UPDATE` locks only rows that exist. In MySQL REPEATABLE READ, a locking read with a range condition, or one that finds nothing, also locks the gaps in the scanned index range, which blocks inserts there. Gap locks don't conflict with each other: two transactions can both "lock" the missing row, and then each blocks the other's insert until InnoDB rolls one back as a deadlock.
- On InnoDB, take the parent's lock before inserting a child when the transaction also updates the parent. The insert's foreign-key check takes a shared lock on the parent row, and two transactions that both hold it deadlock when they upgrade.

## 4. Queue processing with SKIP LOCKED

```java
@Query(value = """
        select * from job
        where status = 'PENDING'
        order by id
        limit :batch
        for update skip locked
        """, nativeQuery = true)
List<Job> claimBatch(@Param("batch") int batch);
```

- Claim the rows and change their status in **one** `@Transactional` method. A declared query method gets no transaction by default, so without one the locks are released as soon as the `SELECT` returns, and two workers take the same jobs.
- Supported by MySQL 8 and PostgreSQL. Concurrent workers each claim different rows instead of blocking on each other.
- The MySQL manual warns that skipping locked rows returns an inconsistent view of the data and is meant for queue-like tables, not general transactional reads.
- `NOWAIT` instead fails immediately when a row is locked.

## 5. Constraints

```sql
-- At most one active subscription per user (PostgreSQL partial unique index)
CREATE UNIQUE INDEX uq_active_subscription ON subscription (user_id) WHERE status = 'ACTIVE';

-- No overlapping reservations for the same room (PostgreSQL)
CREATE EXTENSION btree_gist;
CREATE TABLE room_reservation (
    room   text,
    during tsrange,
    EXCLUDE USING GIST (room WITH =, during WITH &&)
);
```

- A constraint protects against rows that don't exist yet, which row locks cannot.
- To insert only if absent, let the constraint decide in one statement; "select, then insert" races, with or without `FOR UPDATE`.
  - PostgreSQL: `INSERT ... ON CONFLICT DO NOTHING`. 0 affected rows means the row already existed.
  - MySQL: `INSERT ... ON DUPLICATE KEY UPDATE id = id`. Don't read the affected-row count: with Connector/J's default `useAffectedRows=false`, it is 1 for a new row and for an unchanged one. When you need to know which it was, use a plain `INSERT` and catch the duplicate-key failure outside the transaction.
- Violations surface as `DataIntegrityViolationException` in Spring. PostgreSQL reports them as 23505 (`unique_violation`) or 23P01 (`exclusion_violation`).
- MySQL has no partial or exclusion constraints. Common substitutes are a generated column that is `NULL` for inactive rows plus a unique index on it, or a locking read on a parent row that represents the resource, taken by every writer.

## 6. SERIALIZABLE with retry (PostgreSQL)

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void goOffCall(long doctorId, long shiftId) { ... }
```

- PostgreSQL's serializable snapshot isolation aborts one of two conflicting transactions with 40001; nothing else in the code has to change.
- Every caller must be ready to retry. Keep these transactions short, since longer ones conflict more.

## Retry wiring

Retry the whole transaction: the retry must wrap the transactional advice, so each attempt opens a new transaction. On Spring Framework 7, `@Retryable` already does, even when both annotations sit on the same method. A separate facade, as below, makes the boundary visible and also works with Spring Retry.

```java
@Configuration
@EnableResilientMethods // Spring Framework 7: enables @Retryable and @ConcurrencyLimit
class ResilienceConfig { }

@Service
class TransferFacade {
    private final TransferService transferService; // the @Transactional bean

    @Retryable(includes = ConcurrencyFailureException.class, maxRetries = 3)
    public void transfer(TransferCommand cmd) {
        transferService.transfer(cmd); // new transaction per attempt
    }
}
```

- `ConcurrencyFailureException` is the common parent of `OptimisticLockingFailureException` and `PessimisticLockingFailureException` in Spring's data access hierarchy. Confirm with an integration test which subclass your driver and dialect raise for 40001, 40P01, and 1213.
- Call the retried method without an active transaction. Inside an outer `@Transactional`, every attempt joins the outer transaction, the first failure marks it rollback-only, and its commit fails with `UnexpectedRollbackException` even if a later attempt succeeds.
- By default, `@Retryable` retries any exception up to 3 times with a 1-second delay; narrow it with `includes`.
- On Spring Boot 3.x (Framework 6) there is no core `@Retryable`; use Spring Retry (Boot 4 no longer manages its version) or a hand-written loop.
- Never retry a transaction that already triggered non-idempotent side effects outside the database.

## Sources

- Spring Data JPA, Transactionality: https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html
- Spring Data JPA, Modifying queries (`clearAutomatically`): https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
- Spring Data JPA, Locking: https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html
- Spring Framework 7, Resilience features (`@Retryable`, `@EnableResilientMethods`): https://docs.spring.io/spring-framework/reference/core/resilience.html
- Spring Framework Javadoc, `org.springframework.dao` exception hierarchy: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/dao/package-summary.html
- MySQL 9.7, Locking Reads (`NOWAIT`, `SKIP LOCKED`): https://dev.mysql.com/doc/refman/9.7/en/innodb-locking-reads.html
- MySQL 9.7, Transaction Isolation Levels (gap and next-key locks): https://dev.mysql.com/doc/refman/9.7/en/innodb-transaction-isolation-levels.html
- MySQL 9.7, InnoDB Locking (gap locks don't conflict with each other): https://dev.mysql.com/doc/refman/9.7/en/innodb-locking.html
- MySQL 9.7, Locks Set by Different SQL Statements (shared lock from a foreign-key check): https://dev.mysql.com/doc/refman/9.7/en/innodb-locks-set.html
- MySQL 9.7, INSERT ... ON DUPLICATE KEY UPDATE (affected rows with `CLIENT_FOUND_ROWS`): https://dev.mysql.com/doc/refman/9.7/en/insert-on-duplicate.html
- MySQL Connector/J, Connection properties (`useAffectedRows`): https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-connection.html
- PostgreSQL 19, Explicit Locking (row-level lock conflicts): https://www.postgresql.org/docs/19/explicit-locking.html
- Hibernate ORM User Guide, Persistence Context (default update statements, `@DynamicUpdate`) and HQL (`update versioned`): https://github.com/hibernate/hibernate-orm/tree/7.4/documentation/src/main/asciidoc/userguide/chapters
- Hibernate ORM 7.4.15 source, `PostgreSQLDialect` (`for no key update`) and `ActionQueue` (inserts before updates): https://github.com/hibernate/hibernate-orm/tree/7.4.15/hibernate-core/src/main/java/org/hibernate
- PostgreSQL 19, Client Connection Defaults (`lock_timeout`): https://www.postgresql.org/docs/19/runtime-config-client.html
- PostgreSQL 19, Range Types, constraints on ranges (`btree_gist` example): https://www.postgresql.org/docs/19/rangetypes.html
- PostgreSQL 19, Serialization Failure Handling: https://www.postgresql.org/docs/19/mvcc-serialization-failure-handling.html
