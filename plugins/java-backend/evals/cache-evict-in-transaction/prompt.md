---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [caching, transactions]
---

After a price update, some users keep seeing the old price, sometimes for hours, until we flush Redis by hand. It doesn't happen in tests. Stack: Spring Boot 4.2, Spring Data JPA, PostgreSQL 19, Redis cache configured by Spring Boot with only `spring.cache.type=redis` set. Four instances behind a load balancer.

```java
@Service
public class ProductService {
    private final ProductRepository products;
    private final CacheManager cacheManager;
    private final AuditLog auditLog;

    public ProductService(ProductRepository products, CacheManager cacheManager, AuditLog auditLog) {
        this.products = products;
        this.cacheManager = cacheManager;
        this.auditLog = auditLog;
    }

    @Cacheable("products")
    public ProductView find(long id) {
        return ProductView.of(products.findById(id).orElseThrow());
    }

    @Transactional
    public void updatePrice(long id, BigDecimal price) {
        Product product = products.findById(id).orElseThrow();
        product.changePrice(price);
        cacheManager.getCache("products").evict(id);
        auditLog.record(product);   // writes an audit row in the same transaction
    }
}
```
