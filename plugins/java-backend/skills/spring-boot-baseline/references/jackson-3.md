# Jackson 2 to Jackson 3

What changes for a service that moves from Spring Boot 3 (Jackson 2) to Spring Boot 4 (Jackson 3), and how to keep or adopt each behavior. The outputs below were measured with the auto-configured mapper of Spring Boot 3.5.8 (Jackson 2.19.4) and 4.2.0 (Jackson 3.1.8) on Java 21.

## Which mapper are you looking at?

The defaults depend on who built the mapper, so find that out first:

| Mapper | Behavior |
|--------|----------|
| Spring Boot 4's `JsonMapper` bean (`tools.jackson.databind.json`): MVC, `RestClient`, anything that injects it | Jackson 3 defaults plus `spring.jackson.*` and `JsonMapperBuilderCustomizer` beans |
| `JsonMapper.builder().build()` in your code | Jackson 3 defaults; Spring's configuration doesn't apply |
| `new com.fasterxml.jackson.databind.ObjectMapper()` in a Boot 4 project | Still compiles when a library brings in Jackson 2. Jackson 2 defaults; ignores Spring's configuration |
| Hibernate's JSON columns (`@JdbcTypeCode(SqlTypes.JSON)`) | Its own mapper, see below |
| Redis serializers | Their own mapper, see below |

## Behavior that changes from Boot 3 to Boot 4

| Case | Boot 3 | Boot 4 | Feature |
|------|--------|--------|---------|
| Record or constructor with an `int` / `long` / `boolean` the JSON leaves out | `0` / `false` | `MismatchedInputException`, so HTTP 400 | `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES` |
| `null` or `""` for a primitive | `0` | Same exception | Same |
| Primitive left out, class with setters | Keeps the field's value | Same as Boot 3 | |
| Enum that overrides `toString()` | Written and read as `name()` | Written and read as `toString()`, map keys too; the old value is rejected | `EnumFeature.WRITE_ENUMS_USING_TO_STRING`, `READ_ENUMS_USING_TO_STRING` |
| Property order, class with getters | Declaration order in practice | Alphabetical | `MapperFeature.SORT_PROPERTIES_ALPHABETICALLY` |
| Property order, record | Component order | Component order | |
| Content after the JSON value | Ignored | Exception | `DeserializationFeature.FAIL_ON_TRAILING_TOKENS` |
| `java.util.Date` | `2026-01-02T03:04:05.120+00:00` | `2026-01-02T03:04:05.120Z` | |
| `java.time.Month` | `"JANUARY"`; reads the number `1` as February | `1`; reads `1` as January | `DateTimeFeature.ONE_BASED_MONTHS` |
| Getter `getIPhone()` for field `iPhone` (Lombok) | `iphone` | `iPhone` | `MapperFeature.FIX_FIELD_NAME_UPPER_CASE_PREFIX` |
| Object without properties | Exception | `{}` | `SerializationFeature.FAIL_ON_EMPTY_BEANS` |
| `final` field set from JSON through reflection | Overwritten | Left alone | `MapperFeature.ALLOW_FINAL_FIELDS_AS_MUTATORS` |
| Collection with a getter and no setter | Filled through the getter | Left empty, no error | `MapperFeature.USE_GETTERS_AS_SETTERS` |
| `asText()` (now `asString()`) on a JSON null | `"null"` | `""` | |
| Nesting deeper than 500 | Allowed up to 1000 | Exception | `spring.jackson.factory.constraints.read.max-nesting-depth` |

Spring Boot 3 had already changed three Jackson 2 defaults, so these are the same in Boot 3 and Boot 4, and differ only for a mapper you build yourself: unknown properties are ignored, dates and durations are written as ISO-8601 strings, and properties without `@JsonView` are left out when a view is active.

## API changes

| Jackson 2 | Jackson 3 |
|-----------|-----------|
| `com.fasterxml.jackson.core` / `.databind` | `tools.jackson.core` / `.databind` |
| `com.fasterxml.jackson.annotation` (`@JsonProperty`, `@JsonFormat`, `@JsonView`) | Unchanged |
| `com.fasterxml.jackson.databind.annotation` (`@JsonSerialize`, `@JsonDeserialize`, `@JsonNaming`) | `tools.jackson.databind.annotation` |
| `new ObjectMapper()` plus setters | `JsonMapper.builder()...build()`; immutable. Derive one with `mapper.rebuild()` |
| `JsonSerializer`, `JsonDeserializer`, `SerializerProvider` | `ValueSerializer`, `ValueDeserializer`, `SerializationContext` |
| `JsonProcessingException`, `JsonMappingException` (checked, extend `IOException`) | `JacksonException`, `DatabindException` (unchecked) |
| `jsr310`, `jdk8`, `parameter-names` modules | Built in; delete the dependencies and registrations |
| `Jackson2ObjectMapperBuilderCustomizer`, `@JsonComponent`, `@JsonMixin` (Boot) | `JsonMapperBuilderCustomizer`, `@JacksonComponent`, `@JacksonMixin` |
| `MappingJackson2HttpMessageConverter` | `JacksonJsonHttpMessageConverter` |
| `GenericJackson2JsonRedisSerializer` | `GenericJacksonJsonRedisSerializer` |

- **Old databind annotations fail silently.** With Jackson 2 still on the classpath, `@com.fasterxml.jackson.databind.annotation.JsonSerialize(using = MaskingSerializer.class)` compiles and Jackson 3 ignores it: in our test, a masked card number came out in clear text. Search the source for `com.fasterxml.jackson.databind`, and find out who brings Jackson 2 with `mvn dependency:tree -Dincludes=com.fasterxml.jackson.core`.
- **Exceptions and rollback.** A `catch (IOException e)` around a Jackson call no longer catches it. When nothing else in the `try` throws `IOException`, that is a compile error; when something does, the code compiles and the exception escapes. In a `@Transactional` method, a failure in Jackson 2 that escaped as a checked exception committed the work done so far; as an unchecked one it rolls back.

## Configuration

```yaml
spring:
  jackson:
    deserialization:
      fail-on-null-for-primitives: false    # missing or null primitives become 0 again
    mapper:
      sort-properties-alphabetically: false
    datatype:
      enum:
        write-enums-using-to-string: false  # set both, or a value won't read back
        read-enums-using-to-string: false
      datetime:
        write-dates-as-timestamps: false    # already the default
```

- The date and enum features moved out of `spring.jackson.serialization` and `.deserialization`. Leaving `spring.jackson.serialization.write-dates-as-timestamps` in `application.yml`, a very common line, **stops a Boot 4 application from starting** (`No enum constant tools.jackson.databind.SerializationFeature...`). `spring.jackson.parser.*` was replaced by `spring.jackson.json.read.*`; the old key is ignored without an error.
- `spring.jackson.use-jackson2-defaults=true` restores most of the first table at once. Not restored: `Month` is written as a number (`0` for January), `iPhone` comes out as `IPhone`, exceptions stay unchecked, and old databind annotations stay ignored. Use it to separate the upgrade from the behavior change, then remove it.
- `spring-boot-jackson2` brings back the Jackson 2 auto-configuration (`spring.jackson2.*`), with `spring.http.converters.preferred-json-mapper=jackson2` for MVC. It is deprecated and marked for removal in Boot 4.3.

Prefer fixing the type over switching the feature off:

```java
// An optional number: make it nullable and choose the default in one place.
public record OrderRequest(long productId, Integer discount) {
    public OrderRequest {
        discount = discount == null ? 0 : discount;
    }
}

// An enum's wire value: pin it, so neither Jackson nor a new toString() can change it.
public enum PaymentStatus {
    @JsonProperty("PAID") PAID,
    @JsonProperty("REFUNDED") REFUNDED;

    @Override public String toString() { return name().toLowerCase(Locale.ROOT); }
}
```

`@JsonProperty` on the constants, or `@JsonValue` on a method, gives the same JSON in both versions.

## JSON that outlives the deploy

During a rolling deploy, and for as long as stored JSON lives, both versions read each other's output. Check every place that keeps or compares JSON:

**JSON columns.** Hibernate doesn't use Spring's mapper. Hibernate 7.4 takes Jackson 2 when it is on the classpath, and otherwise Jackson 3 built with `builderWithJackson2Defaults()`. Consequences:

- The stored format stays the same across the upgrade: enums as `name()`, `LocalDate` as `[2026,1,2]`, `Instant` as a decimal number. `spring.jackson.*` doesn't change it.
- An unknown property in the stored JSON **throws**. Removing a field from the mapped class makes old rows unreadable, unless the class has `@JsonIgnoreProperties(ignoreUnknown = true)`.
- `tools.jackson.databind.annotation` annotations are ignored when some library brings in Jackson 2. Choose the mapper explicitly: `spring.jpa.properties.hibernate.type.json_format_mapper=jackson3`.

**Redis.** `GenericJackson2JsonRedisSerializer` is deprecated for removal.

- `GenericJacksonJsonRedisSerializer.builder().build()` writes no type information, unlike the no-argument constructor of the old class. A cached object comes back as a `LinkedHashMap`, and the caller fails with `ClassCastException`. For one type per cache, use `JacksonJsonRedisSerializer<>(Order.class)`; otherwise call `enableDefaultTyping(validator)` with a validator limited to your own packages.
- With type information, entries of plain values read in both directions, but an entry containing an enum with its own `toString()` fails to deserialize in the other version. Change the key prefix with the deploy (`prefixCacheNameWith("v2:")`), so the versions don't share entries.

**Outbox rows, messages, and webhooks.** Consumers see the new enum values, `Date` format, and property names. Pin them with annotations before upgrading.

**Anything computed from the JSON text.** Alphabetical order changes the bytes: request fingerprints stored with an idempotency key, HMAC signatures, ETags, and tests that compare JSON as strings. Hash a canonical form or chosen fields, and compare JSON in tests with `JSONAssert` or `bodyJson()`.

## Sources

- Jackson 3 Migration Guide: https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md
- JSTEP-2, Jackson 3 default settings and behavior changes: https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-2
- Spring Boot 4.0 Migration Guide, Upgrading Jackson: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
- Spring Boot 4.2 reference, JSON (Jackson 2 support, `preferred-json-mapper`): https://docs.spring.io/spring-boot/4.2/reference/features/json.html
- Spring Boot 4.2.0 source, `JacksonProperties` and `JacksonAutoConfiguration`: https://github.com/spring-projects/spring-boot/tree/v4.2.0/module/spring-boot-jackson/src/main/java/org/springframework/boot/jackson/autoconfigure
- Spring Boot source, `Jackson2AutoConfiguration` (removal planned for 4.3): https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-jackson2/src/main/java/org/springframework/boot/jackson2/autoconfigure/Jackson2AutoConfiguration.java
- Hibernate ORM 7.4.15 source, `SessionFactoryOptionsBuilder` (Jackson 2 first), `Jackson3JsonFormatMapper` (`builderWithJackson2Defaults`), `StrategySelectorBuilder` (short names): https://github.com/hibernate/hibernate-orm/tree/7.4.15/hibernate-core/src/main/java/org/hibernate
- Spring Data Redis 4.2.0 source, `GenericJacksonJsonRedisSerializer`: https://github.com/spring-projects/spring-data-redis/blob/4.2.0/src/main/java/org/springframework/data/redis/serializer/GenericJacksonJsonRedisSerializer.java
- Spring Framework reference, rolling back a declarative transaction (checked versus unchecked): https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html
