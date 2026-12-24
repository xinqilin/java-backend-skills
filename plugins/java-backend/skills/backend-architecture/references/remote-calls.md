# Calling Other Services

An outbound call can be slow, fail, or succeed without the caller finding out. The rules below keep a bad dependency from taking the caller down with it, and keep retries from doing the work twice.

## Keep it outside the database transaction

- A remote call inside a transaction holds a pooled connection, and any row locks, for the whole remote latency. A slow dependency then drains the connection pool and stalls requests that never call it.
- A rollback can't undo the remote effect. When the call must happen if and only if the transaction commits, use a transactional outbox (`java-backend:transactions-consistency`).

## Timeouts

- Every outbound call needs a connect timeout and a read timeout. Spring Boot 4.2 sets none by default (`spring.http.clients.connect-timeout`, `spring.http.clients.read-timeout`), so the HTTP library's own defaults apply. The JDK `HttpClient`, for example, waits forever for a response when no request timeout is set.
- Boot picks the library from the classpath, in order: Apache HttpClient, Jetty, Reactor Netty, the JDK `HttpClient`, then `HttpURLConnection`. Set the timeouts in configuration rather than relying on whichever is present.
- HTTP service client groups take their own values: `spring.http.serviceclient.<group>.connect-timeout` and `.read-timeout`.
- **Budget the timeouts**: all attempts, with their timeouts and backoff, must finish before the caller's own deadline. Otherwise the caller gives up while the retries keep running and loading the dependency.
- **A timeout is not a failure**: the other side may have done the work. Retry only operations that are idempotent or carry an idempotency key (`api-design.md`).

## Retries

- Spring Framework 7 ships `@Retryable` (`org.springframework.resilience.annotation`), enabled with `@EnableResilientMethods`, and `RetryTemplate` for programmatic use. Spring Retry, the separate project, is no longer managed by Spring Boot 4 (`java-backend:spring-boot-baseline`).
- Defaults: retry on **any** exception, up to 3 retries (4 attempts), 1 second apart. Narrow it with `includes` to failures that can succeed next time (connection errors, 503, 429), and add `multiplier`, `jitter`, and `maxDelay` for exponential backoff. Never retry validation errors or other 4xx responses that will fail the same way.
- `@Retryable` always wraps `@Transactional` from the outside, so each attempt runs in a new transaction, also when both annotations are on one method. If the caller already has a transaction, every attempt joins it instead, and its commit fails with `UnexpectedRollbackException` after the first failure. A new transaction per attempt suits deadlocks; but a remote call made inside the method runs again on every attempt.
- Retry at one layer. When three layers each retry 3 times, one failing leaf receives up to 4 × 4 × 4 = 64 calls per request.
- Honor `Retry-After` on 429 and 503 responses instead of the fixed backoff.

## Limit concurrency per dependency

- `@ConcurrencyLimit(n)` caps concurrent invocations of a method, and callers beyond the limit block, like a pool. It keeps one slow dependency from occupying every request thread. Spring's documentation points out that this matters most with virtual threads, where no thread pool limits concurrency.
- Blocked callers still wait, so pair the limit with timeouts.

## Fail fast when a dependency is down

- Spring Framework 7's resilience features are retries and concurrency limits. A circuit breaker needs a library such as Resilience4j.
- After a failure threshold, a circuit breaker fails calls immediately for a cool-down period instead of letting each one wait for its timeout. That protects the caller's threads and gives the dependency room to recover.
- Decide the fallback explicitly: a cached value, a degraded response, or an error. Never return empty data that the caller will take as the truth ("no orders", "balance 0").

## Sources

- Spring Framework 7.1 reference, Resilience Features (`@Retryable` defaults and attributes, ordering with `@Transactional` and `@Cacheable`, `@ConcurrencyLimit`, `@EnableResilientMethods`): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/core/resilience.adoc
- Spring Boot 4.2 reference, Calling REST Services (client detection order, `spring.http.clients` and `spring.http.serviceclient` timeouts): https://docs.spring.io/spring-boot/4.2/reference/io/rest-client.html
- Spring Boot 4.2 application properties (`spring.http.clients.connect-timeout` and `read-timeout` have no default): https://docs.spring.io/spring-boot/4.2/appendix/application-properties/index.html
- Java SE 25 API, `HttpRequest.Builder.timeout` (no timeout blocks forever): https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html
- RFC 9110, HTTP Semantics, `Retry-After`: https://www.rfc-editor.org/rfc/rfc9110#field.retry-after
