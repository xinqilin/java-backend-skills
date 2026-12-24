---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [jpa, clean-code]
---

A teammate wants to delete the `orders.save(order)` line in this method because "the entity is managed, dirty checking writes it anyway". Is that safe? Stack: Spring Boot 4.2, Spring Data JPA, PostgreSQL 19.

```java
@Entity
@Table(name = "orders")
public class Order extends AbstractAggregateRoot<Order> {
    // id, status, lines ...

    public void cancel() {
        requireStatus(PENDING);
        status = CANCELLED;
        registerEvent(new OrderCancelled(id));
    }
}

@Service
public class OrderService {
    // constructor injection

    @Transactional
    public void cancel(long orderId) {
        Order order = orders.findById(orderId).orElseThrow();
        order.cancel();
        orders.save(order);
    }
}

@Component
class RestockOnCancel {
    @TransactionalEventListener
    void on(OrderCancelled event) { /* releases the reserved stock */ }
}
```
