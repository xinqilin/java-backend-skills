---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [replication, postgresql, hard]
---

After a user updates their profile, the next page load sometimes shows the old values. Writes go to the PostgreSQL 19 primary; reads go to one of two streaming replicas through a routing DataSource (`@Transactional(readOnly = true)` routes to a replica). Replica lag is usually under 100 ms but reaches a few seconds during batch jobs. We don't want to move profile reads back to the primary: they are 40% of our read traffic. How should we fix this? Stack: Spring Boot 4.2, Spring Data JPA, PostgreSQL 19.
