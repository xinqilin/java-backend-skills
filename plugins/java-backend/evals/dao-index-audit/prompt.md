---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [sql, index]
---

Which indexes should the `orders` table have? Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7. The table has about 30M rows; the admin list and the payment callback are called constantly.

```sql
-- V1__create_orders.sql
CREATE TABLE orders (
    id             BIGINT AUTO_INCREMENT PRIMARY KEY,
    customer_email VARCHAR(255) NOT NULL,
    status         VARCHAR(20)  NOT NULL,
    payment_ref    VARCHAR(64),
    total          DECIMAL(12,2) NOT NULL,
    created_at     DATETIME(6)  NOT NULL
) DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;
CREATE INDEX idx_orders_status  ON orders (status);
CREATE INDEX idx_orders_created ON orders (created_at);
```

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByCustomerEmailIgnoreCase(String email);               // "my orders" page

    Page<Order> findByStatusOrderByCreatedAtDesc(OrderStatus status, Pageable pageable); // admin list

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<Order> findByPaymentRef(String paymentRef);                     // payment callback, inside @Transactional

    long countByStatus(OrderStatus status);                                 // dashboard
}
```
