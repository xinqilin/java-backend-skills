---
type: llm
---

PASS if every error scenario in the tests is one this endpoint really produces: the 404 for OrderNotFoundException, or the 400 that Spring MVC returns when the id is not a number (`@PathVariable long`). A test for the 400 is optional.
FAIL if it tests exceptions or error statuses the endpoint does not produce, such as Bean Validation errors, 500s, or 401/403.
