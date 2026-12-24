---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [spring-boot-4, json, jpa, hard]
---

We want to delete the unused `fax` field from `ContactInfo` in the next release. Stack: Spring Boot 4.2, Spring Data JPA, PostgreSQL 19. `customers` has 3M rows, and about half of them have `"fax"` in the `contact` column. My colleague says we can just delete the field, without touching the data, because Spring Boot ignores unknown JSON properties. Can we?

```java
public class ContactInfo {
    private String phone;
    private String email;
    private String fax;          // to be deleted
    // getters and setters
}

@Entity
@Table(name = "customers")
public class Customer {
    @Id
    private Long id;

    @JdbcTypeCode(SqlTypes.JSON)
    private ContactInfo contact;
    // ...
}
```

There are no `spring.jackson.*` or `hibernate.*` settings in `application.yml`, and the project defines no Jackson beans.
