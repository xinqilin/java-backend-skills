---
type: llm
---

PASS if the answer explains that a `GenericJacksonJsonRedisSerializer` built this way writes no type information (the old class added `@class` by default), so a cache hit comes back as a `LinkedHashMap` (a plain map) and the cast to `ProductView` fails with a `ClassCastException`; and it gives a working fix: a serializer for the concrete type (`JacksonJsonRedisSerializer` with `ProductView.class`), or turning on default typing in the builder, preferably with a type validator.
FAIL if it blames something else (the TTL, the record, the key, old entries written by 3.5 as the main cause), or proposes a fix that leaves entries without type information.
