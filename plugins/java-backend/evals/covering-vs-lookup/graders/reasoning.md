---
type: llm
---

PASS if the answer explains that the index finds the rows but each match still needs a lookup back to the clustered index (the table) because the entity query selects every mapped column, including the large JSON columns, and recommends selecting only the needed columns (an interface or DTO projection) so that (customer_id, status) covers the query, noting that InnoDB secondary indexes already contain the primary key so `id` comes free; mentioning `Using index` (or a `Covering index` line in the tree format) as the expected result, or bounding the result size, is a plus.
FAIL if it claims the index is not used, recommends creating another index on (customer_id, status), or never mentions the row lookups or covering.
