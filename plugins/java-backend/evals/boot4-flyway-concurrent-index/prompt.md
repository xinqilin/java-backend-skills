---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [flyway, postgresql, migration, hard]
---

Our deploy to staging hangs at startup, at "Migrating schema "public" to version 12". Nobody else is connected to the staging database, and there is only one instance of the application. Killing the pod and starting again hangs in the same place. Stack: Spring Boot 4.2 with `spring-boot-starter-flyway`, PostgreSQL 19, no `spring.flyway.*` settings. What is going on, and how do we fix it?

```sql
-- V12__orders_customer_index.sql
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id, created_at);
```

```properties
# V12__orders_customer_index.sql.conf
executeInTransaction=false
```
