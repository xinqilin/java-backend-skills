---
type: llm
---

PASS if the review covers all three: (1) returning `Page<T>` directly makes the JSON a serialization of `PageImpl`, which Spring Data does not guarantee as a stable contract, so return `PagedModel` or enable the `VIA_DTO` serialization mode; (2) `Pageable` lets clients sort by any property, but only (status, created_at) is indexed, so the sort properties need an allow-list (and the page size a lower bound than Spring Data's default maximum of 2000); (3) on 25M rows, the count query `Page` runs on every request and deep offsets get slower as users scroll, so use `Slice` or keyset scrolling (`Window` / `ScrollPosition`) for an infinite-scroll client.
FAIL if it misses any of the three points.
