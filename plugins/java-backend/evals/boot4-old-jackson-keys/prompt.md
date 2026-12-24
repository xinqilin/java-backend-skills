---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [spring-boot-4, json, migration, hard]
---

We are upgrading this service from Spring Boot 3.5 to 4.2. The code compiles, and `jackson-databind` 2.x is gone from the classpath. Before we deploy, please check this `application.yml`: which lines have to change, and what happens if we leave each of them as it is?

```yaml
spring:
  jackson:
    default-property-inclusion: non_null
    serialization:
      write-dates-as-timestamps: false
      indent-output: false
    deserialization:
      fail-on-unknown-properties: false
    parser:
      allow-comments: true
  jpa:
    open-in-view: false
```
