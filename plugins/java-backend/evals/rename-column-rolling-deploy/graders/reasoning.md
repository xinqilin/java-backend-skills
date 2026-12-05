---
type: llm
---

PASS if the review identifies that the first new pod runs the migration while old pods still map and query `name`, so their reads and writes fail until the rollout finishes, and that a rollback to the previous image fails the same way; and recommends splitting the change across releases: add `full_name`, write both columns, backfill, switch reads, stop writing `name`, and drop `name` in a later release.
FAIL if it approves the change because MySQL renames the column instantly or online, or only suggests running the migration at a quiet time.
