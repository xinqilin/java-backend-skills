---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [resilience, transactions, hard]
---

We moved to Spring Boot 4.2 and replaced Spring Retry with Spring Framework 7's built-in retry. Please review the payment path before the release.

```java
@Configuration
@EnableResilientMethods
class ResilienceConfig {
}

@Service
public class CheckoutService {
    private final OrderRepository orders;
    private final RestClient paymentClient;   // built from Spring Boot's RestClient.Builder with baseUrl("https://psp.example.com")

    public CheckoutService(OrderRepository orders, RestClient paymentClient) {
        this.orders = orders;
        this.paymentClient = paymentClient;
    }

    @Retryable      // org.springframework.resilience.annotation.Retryable
    @Transactional
    public Receipt pay(long orderId, String cardToken) {
        Order order = orders.findById(orderId).orElseThrow();
        ChargeResponse charge = paymentClient.post()
            .uri("/charges")
            .body(new ChargeRequest(cardToken, order.total()))
            .retrieve()
            .body(ChargeResponse.class);
        order.markPaid(charge.id());
        return new Receipt(order.getId(), charge.id());
    }
}
```

`application.yml` contains only the datasource settings. Under load, the payment provider sometimes takes more than 20 seconds to answer.
