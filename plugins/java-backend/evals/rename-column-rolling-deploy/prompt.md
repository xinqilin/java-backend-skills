---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [migrations, deployment]
---

Please review this change before we merge it. We deploy with rolling updates: old and new pods serve traffic together for about 10 minutes, and we roll back by redeploying the previous image. Flyway runs on application startup. Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7.

```sql
-- V7__rename_customer_name.sql
ALTER TABLE customer RENAME COLUMN name TO full_name;
```

```java
// Customer.java
-    @Column(name = "name", nullable = false)
+    @Column(name = "full_name", nullable = false)
     private String fullName;
```
