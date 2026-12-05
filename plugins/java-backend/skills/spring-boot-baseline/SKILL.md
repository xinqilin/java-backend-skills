---
name: spring-boot-baseline
description: Spring Boot 4.x vs 3.x differences (removed @MockBean, Jackson 3, modular starters, RestTestClient, retry, Undertow) and the library versions Boot 4.2 manages. Use when checking whether code or advice matches the project's Spring Boot version.
user-invocable: false
allowed-tools: Read, Grep, Glob
---

# Spring Boot Baseline

The plugin's baseline is Spring Boot 4.2. Always detect the project's actual version first (`pom.xml` parent or BOM import, `build.gradle(.kts)` plugin version) and give advice that compiles on that version.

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

## What changed in Spring Boot 4.0

| Area | Spring Boot 3.x | Spring Boot 4.x |
|------|-----------------|-----------------|
| Mocking beans in tests | `@MockBean` / `@SpyBean` | Removed. Use Spring Framework's `@MockitoBean` / `@MockitoSpyBean` (available since Framework 6.2, i.e. Boot 3.4). They work on test-class fields, not in `@Configuration` classes |
| JSON | Jackson 2 (`com.fasterxml.jackson`) | Jackson 3 (`tools.jackson`); `jackson-annotations` keeps the `com.fasterxml.jackson.core` group ID. `@JsonComponent` became `@JacksonComponent`. `spring-boot-jackson2` (deprecated) and `spring.jackson.use-jackson2-defaults` ease migration |
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc`; every starter has a test-starter companion. `spring-boot-starter-classic` / `spring-boot-starter-test-classic` restore the old broad classpath during migration |
| HTTP tests against a running server | `TestRestTemplate`, provided by `@SpringBootTest` | `RestTestClient` with `@AutoConfigureRestTestClient` (`org.springframework.boot.resttestclient.autoconfigure`). `TestRestTemplate` is no longer injected automatically (add `@AutoConfigureTestRestTemplate`; the class moved to `org.springframework.boot.resttestclient`), and Boot 4.2 deprecates it |
| Retry | Spring Retry managed by Boot | Dependency management for Spring Retry removed (declare a version if you still use it); Spring Framework 7 ships core retry support in `org.springframework.core.retry` (`RetryTemplate`, `RetryPolicy`) |
| Embedded server | Tomcat, Jetty, Undertow | Undertow dropped (Servlet 6.1 baseline) |
| Persistence | Hibernate 6.x | Hibernate 7.x (see the managed version above) |

## What changed in Spring Boot 4.2

- `RestTemplate` support (`RestTemplateBuilder`, `RestTemplateCustomizer`, the auto-configuration) is deprecated, because Spring Framework 7.1 deprecates `RestTemplate` for removal. Use `RestClient.Builder` and `RestClientCustomizer`.
- `TestRestTemplate` is deprecated in favor of `RestTestClient`.
- Classes, methods, and properties deprecated in 4.0 were removed.

## Still true across 3.x and 4.x

- Virtual threads: `spring.threads.virtual.enabled=true` (since Spring Boot 3.2, needs Java 21+). The Spring Boot docs strongly recommend Java 24 or later, where `synchronized` no longer pins virtual threads (JEP 491).
- `MockMvcTester` (AssertJ-style MockMvc) exists since Spring Framework 6.2 (Boot 3.4); plain `MockMvc` still works.

## When to Apply

- Step 0 found a Spring Boot version and advice depends on it
- Reviewing tests, JSON handling, starters, or retry code that may be written for the wrong Boot version
- Planning or reviewing a 3.x to 4.x upgrade

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Suggesting `@MockBean` on Boot 4**: it no longer exists; use `@MockitoBean`. On Boot 3.0-3.3, `@MockitoBean` does not exist yet; use `@MockBean`.
- **Importing `com.fasterxml.jackson.databind` on Boot 4 by default**: Jackson 3 lives in `tools.jackson.*`; only the annotations keep their old package.
- **Writing new `TestRestTemplate` or `RestTemplate` code on Boot 4.2**: both are deprecated. Use `RestTestClient` (`@AutoConfigureRestTestClient`, available since 4.0) and `RestClient`. On Boot 4.0/4.1, `TestRestTemplate` also needs `@AutoConfigureTestRestTemplate`.
- **Quoting versions from memory**: read the project's build file; the table above only lists Boot's defaults.

## Sources

- Spring Boot 4.0 Migration Guide: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
- Spring Boot 4.2.0 and 4.1.1 managed versions (`spring-boot-dependencies` BOM): https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom and https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.1.1/spring-boot-dependencies-4.1.1.pom
- Spring Data 2026.1.0 BOM (Spring Data JPA 4.2.0): https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-bom/2026.1.0/spring-data-bom-2026.1.0.pom
- Spring Boot 4.2 Release Notes (`RestTemplate` and `TestRestTemplate` deprecation, 4.0 deprecations removed): https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes
- Spring Boot 4.2 System Requirements (Java 17 to 27): https://docs.spring.io/spring-boot/4.2/system-requirements.html
- Spring Boot 3.2 Release Notes (virtual threads): https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes
- Spring Boot reference, virtual threads: https://docs.spring.io/spring-boot/reference/features/spring-application.html
- `@MockitoBean` and `MockMvcTester` Javadoc (`@since 6.2`): https://docs.spring.io/spring-framework/docs/current/javadoc-api/
- JEP 491: https://openjdk.org/jeps/491
