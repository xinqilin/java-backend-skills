---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [locking, index, mysql]
---

Since we launched coupon redemption, inserts of new coupons into `coupon` time out with "Lock wait timeout exceeded" while redemptions are running, even though redemptions only touch one coupon each. Why, and what is the fix? Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7 with the default isolation level. `coupon` has about 2M rows and only a primary key on `id`.

```java
public interface CouponRepository extends JpaRepository<Coupon, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<Coupon> findByCode(String code);
}

@Service
public class RedemptionService {
    private final CouponRepository coupons;

    public RedemptionService(CouponRepository coupons) {
        this.coupons = coupons;
    }

    @Transactional
    public void redeem(String code, long customerId) {
        Coupon coupon = coupons.findByCode(code).orElseThrow();
        coupon.redeemBy(customerId);   // sets redeemed_by and redeemed_at
    }
}
```
