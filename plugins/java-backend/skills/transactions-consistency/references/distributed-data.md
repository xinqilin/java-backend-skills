# Consistency Beyond One Transaction (DDIA patterns in Spring)

Ideas from *Designing Data-Intensive Applications* (Kleppmann, 1st ed.), explained in our own words and mapped to Spring Boot with MySQL or PostgreSQL. Chapter pointers are given for further reading.

## Idempotency keys (ch. 11 "Stream Processing", ch. 12 "The Future of Data Systems")

Networks retry, and clients retry on timeouts, so the same request can arrive twice. Make the effect happen at most once by recording the request's key in the **same transaction** as the effect:

```sql
CREATE TABLE idempotency_key (
    caller_id    varchar(64) NOT NULL,   -- user, tenant, or API client: keys are only unique per caller
    operation    varchar(64) NOT NULL,
    idem_key     varchar(64) NOT NULL,
    request_hash varchar(64) NOT NULL,   -- reject the same key reused with a different payload
    response     text,
    created_at   timestamp   NOT NULL,
    PRIMARY KEY (caller_id, operation, idem_key)
);
```

```java
@Transactional
public PaymentResult pay(IdempotencyKeyId key, PaymentCommand cmd) { // caller, operation, client key
    Optional<IdempotencyKey> seen = idempotencyRepository.findById(key);
    if (seen.isPresent()) {
        return seen.get().replay(cmd); // same response; error if the payload hash differs
    }
    PaymentResult result = doPay(cmd);                              // the state change
    idempotencyRepository.save(IdempotencyKey.of(key, cmd, result)); // same transaction
    return result;
}
```

- Two concurrent duplicates both pass the `findById` check. The primary key makes the second insert wait for the first transaction and then fail, instead of applying the effect twice. Catch that failure **outside** this `@Transactional` method and replay the stored response in a new transaction; inside it, the transaction is already rollback-only.
- Because the duplicate waits, this form can't answer "409, still processing": the first request's row is invisible until it commits. Commit an `IN_PROGRESS` row in its own transaction first when you need that answer, or when the effect is a remote call. That row needs an expiry and a recovery path for a process that dies in between.
- `IdempotencyKey` has an application-assigned id, so Spring Data's `save()` treats it as existing and calls `merge`, which issues an extra `SELECT`. Implement `Persistable` so `save()` persists it directly (see `java-backend:jpa-hibernate`).
- Expire old keys with a scheduled delete, outside the hot path.

## Transactional outbox (ch. 11)

Writing to the database and then publishing to a broker is a dual write, and either step can fail on its own:

- Commit succeeds but the publish fails (or the process dies): the event is lost.
- Publish succeeds but the transaction rolls back: consumers act on something that never happened.

Instead, insert the event as a row in the same transaction as the state change, and let a separate relay publish it:

```java
@Transactional
public void placeOrder(PlaceOrder cmd) {
    Order order = orderRepository.save(Order.from(cmd));
    outboxRepository.save(OutboxEvent.of("order", order.getId(), "OrderPlaced", payload(order)));
}
```

- The relay either polls (`select ... where sent_at is null order by id limit 100 for update skip locked`, publish, then mark as sent) or uses change data capture on the outbox table. This poll publishes while it holds the row locks, so keep the batch small and set a send timeout on the broker client.
- Poll by status, never by a watermark (`id > :last`, `updated_at > :last`). Ids and timestamps are assigned before the commit, so a row with a lower value can commit after the poller has moved past it, and is then skipped forever. Sync jobs and exports have the same problem.
- Delivery is at least once: the relay can publish and then crash before marking the row. Consumers must deduplicate by event id.
- `@TransactionalEventListener` runs after commit by default, but in the same process and without persistence. If the process dies between commit and publish, the event is gone. It does not replace an outbox for events other systems depend on.

## Sagas instead of distributed transactions (ch. 9 "Consistency and Consensus")

Two-phase commit across services couples their availability: a coordinator failure leaves participants holding locks. A saga runs a sequence of local transactions, each with a compensating action:

- There is no isolation between steps: other requests can see intermediate states. Model them explicitly (`PENDING`, `RESERVED`) instead of pretending they don't exist.
- Compensations are new business operations (refund, release), not rollbacks, and must themselves be idempotent and retryable.
- Drive the steps from the outbox, so a step is never lost between the database and the broker.

## Replica lag (ch. 5 "Replication")

With asynchronous replicas, a read routed to a replica can return data older than what the same user just wrote.

- **Read-your-writes**: after a user writes, serve that user's reads from the primary for a while, or for everything the user can edit.
- **Monotonic reads**: a user hopping between replicas can see time go backwards; pin a session to one replica.
- **Routing in Spring**: since Spring Framework 6.1.2, `LazyConnectionDataSourceProxy` can use a separate read-only `DataSource` during read-only transactions (`setReadOnlyDataSource`). Because the connection is fetched lazily, the transaction's read-only flag is known when the routing decision is made.
- Never route a read that feeds a write decision (stock check, balance check) to a replica.
- **PostgreSQL 19 `WAIT FOR LSN`** makes read-your-writes possible on a replica: after the write commits, read `pg_current_wal_insert_lsn()` on the primary and carry the value to the next read (session, response header); on the replica, run `WAIT FOR LSN '<lsn>' WITH (TIMEOUT '...', NO_THROW)` before the query. It must be a top-level command, issued outside a transaction block or as its first statement: it is rejected once the transaction holds a snapshot or a lock. With `NO_THROW` it returns `timeout` instead of raising an error, so the caller can fall back to the primary.

## Hot keys and partitioning (ch. 6 "Partitioning")

- A single row updated by every request (a global counter, a campaign's remaining stock) serializes those requests on its row lock. Measure before splitting it.
- Mitigations: keep the transaction that touches the hot row tiny; split the counter into N rows and sum on read; or pre-create claimable rows (coupon codes) and claim them with `FOR UPDATE SKIP LOCKED`.
- Monotonically increasing keys concentrate inserts at one end of a B-tree index or range partition. With InnoDB, the clustered primary key makes this the table's insertion point, which is usually fine on one node but becomes a hot spot under range partitioning.

## Sources

- Kleppmann, *Designing Data-Intensive Applications* (1st ed.): ch. 5 "Replication", ch. 6 "Partitioning", ch. 7 "Transactions", ch. 9 "Consistency and Consensus", ch. 11 "Stream Processing", ch. 12 "The Future of Data Systems"
- IETF draft, The Idempotency-Key HTTP Header Field (-09), Security Considerations (composite key with client-specific attributes): https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header-09#section-5
- PostgreSQL 19, Index Uniqueness Checks (an insert waits for a conflicting uncommitted one): https://www.postgresql.org/docs/19/index-unique-checks.html
- Spring Framework Javadoc, `TransactionalEventListener` (default phase `AFTER_COMMIT`): https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html
- Spring Framework Javadoc, `LazyConnectionDataSourceProxy` (read-only DataSource since 6.1.2): https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/datasource/LazyConnectionDataSourceProxy.html
- PostgreSQL 19, WAIT (`WAIT FOR LSN`, read-your-writes on a standby): https://www.postgresql.org/docs/19/sql-wait.html
- MySQL 9.7, Locking Reads (`SKIP LOCKED`): https://dev.mysql.com/doc/refman/9.7/en/innodb-locking-reads.html
- MySQL 9.7, Clustered and Secondary Indexes: https://dev.mysql.com/doc/refman/9.7/en/innodb-index-types.html
