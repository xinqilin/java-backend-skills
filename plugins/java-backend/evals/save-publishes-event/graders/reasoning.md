---
type: llm
---

PASS if the answer says the line must stay (or be replaced by explicit event publishing), because Spring Data publishes the events registered on the aggregate only when a repository save or delete method is called, so without it the status still changes but `OrderCancelled` is never published and the stock is never released.
FAIL if it says removing the line is safe.
