---
type: llm
---

PASS if the review identifies that `EventAdminService.rename` can overwrite `seatsLeft` with a stale value: Hibernate's UPDATE writes all columns of the entity by default, not only the changed ones, so a rename that overlaps a committed `takeSeats` puts the old seat count back and the event oversells; and it proposes a fix that works: `@DynamicUpdate`, a `@Modifying` update of only title and venue, a pessimistic lock on the read in `rename`, or `@Version` together with incrementing the version in the bulk update.
FAIL if it calls the seat counter safe because the update is atomic, doesn't mention `rename` overwriting `seatsLeft`, or offers `@Version` alone without noting that the bulk update doesn't increment it.
