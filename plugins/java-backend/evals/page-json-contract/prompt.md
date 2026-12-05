---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [api, pagination, hard]
---

Please review this endpoint. Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7; `application.yml` has no `spring.data.web.*` settings. Our mobile apps parse the JSON response.

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderQueryController {
    private final OrderRepository orders;

    public OrderQueryController(OrderRepository orders) {
        this.orders = orders;
    }

    @GetMapping
    public Page<OrderSummary> list(@RequestParam OrderStatus status, Pageable pageable) {
        return orders.findByStatus(status, pageable);   // OrderSummary is an interface projection
    }
}
```

`orders` has 25M rows, and the index `idx_orders_status_created (status, created_at)` exists. The apps request `?status=PAID&sort=createdAt,desc&page=0&size=50` and page forward as the user scrolls.
