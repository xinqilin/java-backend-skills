---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [sql, index, mysql]
---

This endpoint lists the ids and statuses of a customer's open orders. It is called on every page load and takes 300-800 ms. The index matches the WHERE clause, so why is it slow, and what should we change? Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7. `orders` has 30M rows with 40 columns, including two large JSON columns; some business customers have tens of thousands of orders.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByCustomerIdAndStatus(long customerId, OrderStatus status);
}

// controller maps each Order to new OrderSummary(order.getId(), order.getStatus())
```

Existing index: `idx_orders_customer_status (customer_id, status)`. `EXPLAIN FORMAT=TRADITIONAL` shows `type: ref`, `key: idx_orders_customer_status`, `rows: 5200`, and an empty `Extra`.
