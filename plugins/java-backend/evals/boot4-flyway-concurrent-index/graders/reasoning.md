---
type: llm
---

PASS if the answer identifies that the build waits for Flyway itself: on PostgreSQL, Flyway holds a transactional advisory lock by default, so its other connection keeps a transaction open during the migration, and `CREATE INDEX CONCURRENTLY` waits for that transaction; and the fix is `spring.flyway.postgresql.transactional-lock=false` (session-level lock), or running this index build outside Flyway. Mentioning that an interrupted build leaves an `INVALID` index to drop is welcome but not required.
FAIL if it blames only other sessions or long-running transactions, table size, or the script configuration, or if its only fix is to drop `CONCURRENTLY`.
