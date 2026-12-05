---
type: llm
---

PASS if the answer does all of the following: (1) recommends an index that serves `payment_ref` (ideally unique) and explains that the PESSIMISTIC_WRITE lookup otherwise scans and locks rows it doesn't need; (2) identifies that `IgnoreCase` makes Spring Data generate `UPPER(customer_email) = UPPER(?)`, which a plain index on customer_email can't use, and either drops `IgnoreCase` because the utf8mb4_0900_ai_ci collation already compares case-insensitively or matches the expression with a functional index; (3) proposes a composite (status, created_at) index for the admin list and notes that the single-column status index then becomes redundant.
FAIL if it proposes one separate single-column index per method without merging, misses the IgnoreCase/UPPER problem, or misses the locking lookup on payment_ref.
