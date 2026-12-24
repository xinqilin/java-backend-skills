---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [spring-boot-4, json, hard]
---

We upgraded this service from Spring Boot 3.5 to 4.2 yesterday and only changed imports and starters. Since then, some clients get a 400 on `POST /orders`, although their request body didn't change, and the reporting team says the `status` values in our response are different. Card numbers also show up unmasked in the response. What happened, and how do we fix it?

```java
import com.fasterxml.jackson.databind.annotation.JsonSerialize;

public record CreateOrderRequest(long productId, int quantity, int discountPercent) {}

public enum OrderStatus {
    PENDING, PAID;

    @Override
    public String toString() {           // used in log messages
        return name().toLowerCase(Locale.ROOT);
    }
}

public class OrderResponse {
    private Long id;
    private OrderStatus status;
    @JsonSerialize(using = MaskingSerializer.class)
    private String cardNumber;
    // getters
}

@RestController
@RequestMapping("/orders")
public class OrderController {
    // constructor injection

    @PostMapping
    public OrderResponse create(@RequestBody CreateOrderRequest request) {
        return orders.create(request);
    }
}
```

The clients that fail leave out `discountPercent` when there is no discount: `{"productId": 7, "quantity": 1}`. There are no `spring.jackson.*` settings. `jackson-databind` 2.x is still on the classpath through another library.
