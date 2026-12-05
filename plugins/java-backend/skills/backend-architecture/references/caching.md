# Caching in Front of the Database

A cache is a second copy of data whose source of truth is the database. Every rule below is about keeping that copy from lying for longer than the business can accept.

## Cache-aside and its races

- **Read**: look up the cache; on a miss, load from the database and put the value.
- **Write**: update the database, then **evict** the entry. Don't put the new value: two concurrent writers can put in the opposite order of their commits and leave the older value cached.
- **Evict after the commit, not inside the transaction.** An eviction before the commit lets a concurrent reader load the still-committed old row and put it back; the entry stays stale until it expires.
- Even an eviction after the commit leaves a window: a reader that loaded the old row just before the commit can put it just after the eviction. **Give every entry a TTL**; it bounds that staleness.

### In Spring

- `@CacheEvict` evicts after the method returns (the default). When the method runs inside a transaction that commits later, that is still before the commit. When the method is itself `@Transactional`, whether the eviction comes before or after the commit depends on the order of the cache and transaction advice: both default to `Ordered.LOWEST_PRECEDENCE`, which leaves the order to the AOP subsystem unless `@EnableCaching(order = ...)` and `@EnableTransactionManagement(order = ...)` set it. `beforeInvocation = true` evicts before the method runs, which widens the window.
- `TransactionAwareCacheDecorator` defers `put`, `evict`, and `clear` to after a successful commit (and runs them immediately when no transaction is active). `putIfAbsent` and `evictIfPresent` stay immediate even then.
- Turning it on:
  - Redis: `RedisCacheManager.builder(...).transactionAware()`, from a `RedisCacheManagerBuilderCustomizer` bean in Spring Boot. Boot's auto-configured Redis cache manager doesn't enable it.
  - Cache managers that extend `AbstractTransactionSupportingCacheManager` (Redis, JCache): `setTransactionAware(true)`. It is off by default.
  - `CaffeineCacheManager` doesn't extend it; wrap the manager in `TransactionAwareCacheManagerProxy`.
- Cache annotations work through the proxy: a call from another method of the same class skips the cache, like `@Transactional`.
- Spring Framework 7.1 always applies `@Retryable` outside the cache advice, so `@Cacheable` and `@CacheEvict` run again on every retry attempt.

## Many misses at once (stampede)

- By default nothing locks: many concurrent misses for one key all load from the database.
- `@Cacheable(sync = true)` asks the provider to let one caller compute the entry while the others wait. The cache managers that ship with Spring Framework (Caffeine, `ConcurrentMapCacheManager`) support it, inside one JVM: N instances still load up to N times.
- **Spring Data Redis's default cache writer doesn't lock**, and the cache aspect adds no lock of its own: it hands the loader to the cache. So with Boot's auto-configured Redis cache, `sync = true` doesn't stop concurrent loads, not even between threads of one instance. `RedisCacheWriter.lockingRedisCacheWriter(...)` does lock, but per cache, not per entry: every miss in that cache waits for the others, across all instances.
- Entries written at the same time with the same TTL expire at the same time. Spring Data Redis computes a TTL per entry through `RedisCacheWriter.TtlFunction` (`getTimeToLive(key, value)`, since 3.2), which can add jitter.
- In Boot, `spring.cache.redis.time-to-live` unset means **entries never expire**.

## Lookups of keys that don't exist

- Caching "not found" stops repeated lookups of missing ids from reaching the database every time. Spring Data Redis caches `null` by default (`spring.cache.redis.cache-null-values=true`), and so does `CaffeineCacheManager` (`allowNullValues` defaults to `true`).
- A cached `null` hides a row inserted later until it expires. Give negative entries a shorter TTL (a `TtlFunction` sees the value).

## What not to cache

- **Data that feeds a write decision** (stock, balance, quota): read it from the database inside the transaction that writes, like the rule for replicas (`java-backend:transactions-consistency`).
- **JPA entities**: a cached entity is detached, so touching an uninitialized lazy association throws `LazyInitializationException`. Cache DTOs or projections.
- **Per-user or per-tenant data under a key that doesn't include the user or tenant**: the default key is built from the method arguments only.

## Sources

- Spring Framework 7.1 reference, Declarative Annotation-based Caching (`sync`, `@CacheEvict` timing and `beforeInvocation`, default key generation, proxy mode, `order` of the cache advice): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/integration/cache/annotations.adoc
- Spring Framework 7.1 reference, Using `@Transactional` (`order` of the transaction advice): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/data-access/transaction/declarative/annotations.adoc
- Spring Framework 7.1 reference, Resilience Features (retry advice outside cache advice): https://github.com/spring-projects/spring-framework/blob/v7.1.0/framework-docs/modules/ROOT/pages/core/resilience.adoc
- Spring Framework 7.1.0 source, `TransactionAwareCacheDecorator`, `AbstractTransactionSupportingCacheManager` (extended by `JCacheCacheManager`): https://github.com/spring-projects/spring-framework/tree/v7.1.0/spring-context-support/src/main/java/org/springframework/cache/transaction
- Spring Framework 7.1.0 source, `CaffeineCacheManager` (`allowNullValues`): https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context-support/src/main/java/org/springframework/cache/caffeine/CaffeineCacheManager.java
- Spring Framework 7.1.0 source, `CacheAspectSupport` (`sync` delegates to `Cache.get(key, valueLoader)` without a lock of its own): https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/cache/interceptor/CacheAspectSupport.java
- Spring Data Redis 4.2.0 source, `RedisCacheManager` (non-locking writer by default, `transactionAware()`) and `DefaultRedisCacheWriter` (locks only in the locking writer): https://github.com/spring-projects/spring-data-redis/tree/4.2.0/src/main/java/org/springframework/data/redis/cache
- Spring Data Redis reference, Redis Cache (locking per cache, `TtlFunction`): https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html
- Spring Boot 4.2 reference, Caching (`RedisCacheManagerBuilderCustomizer`): https://docs.spring.io/spring-boot/4.2/reference/io/caching.html
- Spring Boot 4.2.0 source, Redis cache auto-configuration: https://github.com/spring-projects/spring-boot/blob/v4.2.0/module/spring-boot-cache/src/main/java/org/springframework/boot/cache/autoconfigure/RedisCacheConfiguration.java
- Spring Boot 4.2 application properties (`spring.cache.redis.time-to-live`, `spring.cache.redis.cache-null-values`): https://docs.spring.io/spring-boot/4.2/appendix/application-properties/index.html
