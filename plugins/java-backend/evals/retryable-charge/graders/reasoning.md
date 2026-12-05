---
type: llm
---

PASS if the review does all of the following: (1) explains that the retry advice wraps the transaction, so each attempt runs in a new transaction and sends the charge again, which can charge the card twice when a timeout or 5xx happens after the provider processed it, unless the request carries an idempotency key; (2) notes that the defaults retry on any exception (3 retries, 1 second apart), including 4xx responses such as a declined card, and recommends restricting the retried exceptions and adding backoff; (3) notes that the HTTP call runs inside the database transaction, holding a connection, and that no connect or read timeout is configured (Spring Boot sets none by default).
FAIL if it says the retries run inside the same transaction, recommends going back to Spring Retry (`@EnableRetry`, `@Recover`) as the fix, or misses any of the three points.
