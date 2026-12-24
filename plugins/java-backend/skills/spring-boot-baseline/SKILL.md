---
name: spring-boot-baseline
description: "Spring Boot 4 on Java 21+ in pom.xml, build.gradle, application.yml, imports, and tests: ObjectMapper / JsonMapper and the Jackson 2 vs 3 default changes, removed @MockBean, modular starters (Flyway, cache), RestTestClient, and managed library versions. Use when writing or upgrading Spring Boot code, tests, JSON handling, or dependencies, or checking whether code matches its Boot version."
user-invocable: false
allowed-tools: Read, Grep, Glob
---

# Spring Boot Baseline

The plugin's baseline is Spring Boot 4 (4.2) on Java 21 or later. Always detect the project's actual versions first (`pom.xml` parent or BOM import, `build.gradle(.kts)` plugin version, Java release) and give advice that compiles on them. When there is nothing to detect, as with a new project or a snippet, write for Boot 4 and Java 21, and say so.

## Versions managed by Spring Boot 4.2.0

| Library | 4.2.0 | 4.1.1 |
|---------|-------|-------|
| Spring Framework | 7.1.0 | 7.0.9 |
| Spring Data (release train) | 2026.1.0 (Spring Data JPA 4.2.0) | 2026.0.1 |
| Jakarta Persistence | 3.2.0 | 3.2.0 |
| Hibernate ORM | 7.4.15.Final | 7.4.5.Final |
| HikariCP | 7.1.0 | 7.0.2 |
| Jackson | 3.1.8 (Jackson 2 support: 2.21.8, deprecated) | 3.1.5 (2.21.5) |
| JUnit Jupiter | 6.1.3 | 6.0.3 |
| Mockito | 5.24.0 | 5.23.0 |
| AssertJ | 3.27.7 | 3.27.7 |
| Testcontainers | 2.0.5 | 2.0.5 |
| MySQL Connector/J | 26.10.0 | 9.7.0 |
| PostgreSQL JDBC | 42.7.14 | 42.7.13 |
| Flyway / Liquibase | 12.11.0 / 5.0.4 | 12.4.0 / 5.0.3 |

Spring Boot 4.x requires Java 17 or later; 4.2 supports up to Java 27. A project can override any of these versions, so read its build file before quoting one.

## Java 21 as the floor

- `spring-boot-starter-parent` compiles for Java **17** unless the project sets `<java.version>21</java.version>` (or a Gradle toolchain). Check it before using a newer feature.
- Final in 21, so use them where they fit: records for DTOs and projections, sealed types, record patterns and pattern matching in `switch`, sequenced collections (`getFirst()`, `reversed()`), virtual threads.
- Not in 21: unnamed variables `_` (22), scoped values (25). Structured concurrency is still a preview in 26, and string templates were withdrawn.
- Virtual threads: `spring.threads.virtual.enabled=true` (needs Java 21). The Spring Boot docs strongly recommend Java 24 or later, where `synchronized` no longer pins them (JEP 491). The connection pool becomes the limit: `java-backend:sql-performance`, `references/connection-pool.md`.

## What changed in Spring Boot 4.0

| Area | Spring Boot 3.x | Spring Boot 4.x |
|------|-----------------|-----------------|
| Mocking beans in tests | `@MockBean` / `@SpyBean` | Removed. Use Spring Framework's `@MockitoBean` / `@MockitoSpyBean` (available since Framework 6.2, i.e. Boot 3.4). They work on test-class fields, not in `@Configuration` classes |
| JSON | Jackson 2 (`com.fasterxml.jackson`), `ObjectMapper` bean | Jackson 3 (`tools.jackson`), immutable `JsonMapper` bean, different defaults: see the next section |
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc`; every starter has a test-starter companion. `spring-boot-starter-classic` / `spring-boot-starter-test-classic` restore the old broad classpath during migration |
| Auto-configuration | One large module; a library on the classpath was enough (`flyway-core`, or Redis plus `@EnableCaching`) | One module per technology. Without its starter, the library is on the classpath but nothing configures it: `spring-boot-starter-flyway`, `spring-boot-starter-liquibase`, `spring-boot-starter-cache` (`spring-boot-starter-data-redis` doesn't bring it, and `@EnableCaching` then fails at startup for lack of a `CacheManager`) |
| HTTP tests against a running server | `TestRestTemplate`, provided by `@SpringBootTest` | `RestTestClient` with `@AutoConfigureRestTestClient` (`org.springframework.boot.resttestclient.autoconfigure`). `TestRestTemplate` is no longer injected automatically (add `@AutoConfigureTestRestTemplate`; the class moved to `org.springframework.boot.resttestclient`), and Boot 4.2 deprecates it |
| Retry | Spring Retry managed by Boot | Dependency management for Spring Retry removed (declare a version if you still use it); Spring Framework 7 ships core retry support in `org.springframework.core.retry` (`RetryTemplate`, `RetryPolicy`) |
| Embedded server | Tomcat, Jetty, Undertow | Undertow dropped (Servlet 6.1 baseline) |
| Persistence | Hibernate 6.x | Hibernate 7.x (see the managed version above) |

## Jackson 3 changes behavior, not only imports

Measured with the auto-configured mappers of Boot 3.5 and 4.2. The full table, configuration, and the API renames are in `references/jackson-3.md`; read it for any upgrade or JSON question beyond this list.

- **A missing or `null` primitive is an error** (`FAIL_ON_NULL_FOR_PRIMITIVES`, on by default). `record OrderRequest(long productId, int discount)` accepted `{"productId":1}` on Boot 3 with `discount = 0`; Boot 4 answers 400. For an optional number, use `Integer` and set the default in the compact constructor; to restore the old behavior everywhere, set `spring.jackson.deserialization.fail-on-null-for-primitives=false`.
- **Enums are written and read with `toString()`**, not `name()`. Only enums that override `toString()` change, and then the old value is rejected. Pin the wire value with `@JsonProperty` on the constants or `@JsonValue`, or set both `spring.jackson.datatype.enum.write-enums-using-to-string` and `read-enums-using-to-string` to `false`.
- **Properties of classes are sorted alphabetically** (`spring.jackson.mapper.sort-properties-alphabetically`); records keep their component order. This breaks whatever hashes, signs, or compares JSON text.
- **Exceptions are unchecked**: `JacksonException` replaces `JsonProcessingException` and isn't an `IOException`. An old `catch (IOException e)` misses it, and a `@Transactional` method now rolls back where the checked exception used to commit.
- **`com.fasterxml.jackson.databind.annotation` annotations are silently ignored** when Jackson 2 is still on the classpath, so a masking `@JsonSerialize` stops masking. Only `com.fasterxml.jackson.annotation` kept its package.
- **Content after the JSON value fails** (`FAIL_ON_TRAILING_TOKENS`), `final` fields are no longer overwritten, and a collection with only a getter stays empty.
- **`spring.jackson.serialization.write-dates-as-timestamps` stops the application from starting.** Date and enum features moved to `spring.jackson.datatype.datetime.*` and `.enum.*`.
- Unchanged from Boot 3: unknown properties are ignored and dates are ISO-8601 strings, because Boot 3 already configured that. A Jackson 2 mapper built with `new ObjectMapper()` did neither.
- **JSON columns use Hibernate's own mapper**, not Spring's: Jackson 2 when it is on the classpath, otherwise Jackson 3 with Jackson 2 defaults. Unknown properties throw there, so removing a field from the mapped class breaks old rows.
- **Redis**: `GenericJacksonJsonRedisSerializer.builder().build()` stores no type, so cached objects come back as `LinkedHashMap`. Use `JacksonJsonRedisSerializer<>(Type.class)`, and change the key prefix when a Boot 3 and a Boot 4 version share the cache.

`spring.jackson.use-jackson2-defaults=true` brings back most of the old behavior in one line, as a step in the upgrade. `spring-boot-jackson2` is deprecated and marked for removal in 4.3.

## What changed in Spring Boot 4.2

- `RestTemplate` support (`RestTemplateBuilder`, `RestTemplateCustomizer`, the auto-configuration) is deprecated, because Spring Framework 7.1 deprecates `RestTemplate` for removal. Use `RestClient.Builder` and `RestClientCustomizer`.
- `TestRestTemplate` is deprecated in favor of `RestTestClient`.
- Classes, methods, and properties deprecated in 4.0 were removed.

## Still true across 3.x and 4.x

- `MockMvcTester` (AssertJ-style MockMvc) exists since Spring Framework 6.2 (Boot 3.4); plain `MockMvc` still works.

## When to Apply

- Step 0 found a Spring Boot version and advice depends on it
- Writing or reviewing JSON handling: DTOs, enums, custom serializers, JSON columns, cached JSON
- Reviewing tests, starters, or retry code that may be written for the wrong Boot version
- Planning or reviewing a 3.x to 4.x upgrade

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Suggesting `@MockBean` on Boot 4**: it no longer exists; use `@MockitoBean`. On Boot 3.0-3.3, `@MockitoBean` does not exist yet; use `@MockBean`.
- **Importing `com.fasterxml.jackson.databind` on Boot 4, or calling `new ObjectMapper()`**: it may even compile, through a transitive Jackson 2, and then behaves differently from the application's JSON. Inject `tools.jackson.databind.json.JsonMapper`, or build one with `JsonMapper.builder()`.
- **Describing the Jackson upgrade as an import change**, or listing "unknown properties are now ignored" as a Boot 4 change: check the list above against the project's DTOs and enums instead.
- **Adding `jackson-datatype-jsr310` or registering `JavaTimeModule` on Boot 4**: `java.time` support is built into Jackson 3.
- **Writing new `TestRestTemplate` or `RestTemplate` code on Boot 4.2**: both are deprecated. Use `RestTestClient` (`@AutoConfigureRestTestClient`, available since 4.0) and `RestClient`. On Boot 4.0/4.1, `TestRestTemplate` also needs `@AutoConfigureTestRestTemplate`.
- **Upgrading to Boot 4 with only `flyway-core` or `liquibase-core`**: the auto-configuration is gone, so migrations don't run at startup. Replace the dependency with `spring-boot-starter-flyway` / `-liquibase`.
- **Quoting versions from memory**: read the project's build file; the table above only lists Boot's defaults.

## Sources

- Spring Boot 4.0 Migration Guide: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
- Spring Boot 4.2.0 and 4.1.1 managed versions (`spring-boot-dependencies` BOM): https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom and https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.1.1/spring-boot-dependencies-4.1.1.pom
- Spring Data 2026.1.0 BOM (Spring Data JPA 4.2.0): https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-bom/2026.1.0/spring-data-bom-2026.1.0.pom
- Spring Boot 4.2 Release Notes (`RestTemplate` and `TestRestTemplate` deprecation, 4.0 deprecations removed): https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes
- Spring Boot 4.2 System Requirements (Java 17 to 27): https://docs.spring.io/spring-boot/4.2/system-requirements.html
- Jackson 3 Migration Guide: https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md (all Jackson sources: `references/jackson-3.md`)
- Spring Boot reference, virtual threads: https://docs.spring.io/spring-boot/reference/features/spring-application.html
- `@MockitoBean` and `MockMvcTester` Javadoc (`@since 6.2`): https://docs.spring.io/spring-framework/docs/current/javadoc-api/
- `spring-boot-starter-parent` 4.2.0 (`java.version` is 17): https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-parent/4.2.0/spring-boot-starter-parent-4.2.0.pom
- JEP 491 (pinning), 440 and 441 (patterns), 431 (sequenced collections), 456 (unnamed variables), 506 (scoped values), 525 (structured concurrency), 465 (string templates): https://openjdk.org/jeps/491
