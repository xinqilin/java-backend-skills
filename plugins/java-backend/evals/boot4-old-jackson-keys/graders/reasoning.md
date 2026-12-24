---
type: llm
---

PASS if the answer says both: (1) `spring.jackson.serialization.write-dates-as-timestamps` stops the application from starting on Boot 4, because the feature is no longer a `SerializationFeature` in Jackson 3 and the property can't be bound, so the line must be removed (ISO-8601 is already the default) or moved to `spring.jackson.datatype.datetime.write-dates-as-timestamps`; and (2) `spring.jackson.parser.*` no longer exists and has to become `spring.jackson.json.read.*` (`allow-java-comments`), otherwise comments are no longer accepted.
FAIL if it says the application starts with the `write-dates-as-timestamps` line in place (for example, that the line is ignored or merely redundant), if it misses the `parser` line, or if it claims that `default-property-inclusion`, `indent-output`, `fail-on-unknown-properties`, or `open-in-view` must be changed.
