---
type: llm
---

PASS if the answer proposes read-your-writes based on the write's WAL position: after the user's write commits, capture the LSN on the primary (for example `pg_current_wal_insert_lsn()` or `pg_current_wal_lsn()`), carry it with that user's session or a token, and make the replica read wait until the replica has replayed that LSN (PostgreSQL 19 `WAIT FOR LSN` with a timeout, or checking `pg_last_wal_replay_lsn()`), falling back to the primary when the wait times out, and applies this only to the reads of the user who wrote.
FAIL if it offers no LSN-based approach and only proposes routing profile reads to the primary, synchronous replication, a fixed delay, or a cache.
