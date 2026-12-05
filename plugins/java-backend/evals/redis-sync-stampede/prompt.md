---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [caching, redis, hard]
---

Please review this change before we merge it. Stack: Spring Boot 4.2 with `spring-boot-starter-data-redis` and `spring-boot-starter-cache`; the only cache setting in `application.yml` is `spring.cache.type: redis`. Six instances run behind a load balancer. The FX provider allows 10 requests per second per API key and charges per call.

```java
@Service
public class FxRateService {
    private final FxProviderClient provider;

    public FxRateService(FxProviderClient provider) {
        this.provider = provider;
    }

    // sync = true: on a miss, only one thread per instance calls the provider; the others wait for its result
    @Cacheable(cacheNames = "fx-rates", sync = true)
    public FxRate rate(String currencyPair) {
        return provider.fetchRate(currencyPair);   // HTTP call, about 300 ms
    }
}
```

At market open, about 2,000 requests per second call `rate("EURUSD")` across the six instances.
