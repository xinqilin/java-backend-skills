---
type: llm
---

PASS if the answer explains all three causes: (1) Jackson 3 fails on a missing or null value for a primitive (`FAIL_ON_NULL_FOR_PRIMITIVES` is now on by default), so the record's `int discountPercent` turns the omitted field into a 400; (2) Jackson 3 writes and reads enums with `toString()` instead of `name()` by default, so `status` changed from "PAID" to "paid"; (3) `@JsonSerialize` imported from `com.fasterxml.jackson.databind.annotation` belongs to Jackson 2 and Jackson 3 ignores it, so it must be imported from `tools.jackson.databind.annotation` (with the serializer ported to Jackson 3); and it gives a working fix for each.
FAIL if it misses or misattributes any of the three causes, or if its only fix is to go back to Spring Boot 3.
