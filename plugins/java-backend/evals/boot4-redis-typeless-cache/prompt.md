---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [spring-boot-4, redis, caching, hard]
---

Since we moved from Spring Boot 3.5 to 4.2, `GET /products/{id}` works the first time for a product and returns a 500 on every later request, until the cache entry expires. On 3.5 the same configuration used `new GenericJackson2JsonRedisSerializer()`, which is deprecated now, so we replaced it. What is wrong, and what should we use?

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    RedisCacheConfiguration cacheConfiguration() {
        var json = GenericJacksonJsonRedisSerializer.builder().build();
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .serializeValuesWith(SerializationPair.fromSerializer(json));
    }
}

@Service
public class ProductService {
    private final ProductRepository products;

    public ProductService(ProductRepository products) {
        this.products = products;
    }

    @Cacheable("products")
    public ProductView get(long id) {
        return products.findById(id).map(ProductView::of).orElseThrow();
    }
}

public record ProductView(long id, String title, BigDecimal price) { /* of(...) */ }
```
