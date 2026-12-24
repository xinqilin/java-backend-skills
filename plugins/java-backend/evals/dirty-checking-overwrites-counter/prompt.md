---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [transactions, jpa, hard]
---

Please review these two services before we ship them. Stack: Spring Boot 4.2, Spring Data JPA, PostgreSQL 19 with the default isolation level. Ticket sales run at a high rate all day, and organizers edit their events at any time.

```java
@Entity
public class Event {
    @Id
    private Long id;
    private String title;
    private String venue;
    private int seatsLeft;
    // getters, and rename(String title, String venue) which sets the two fields
}

public interface EventRepository extends JpaRepository<Event, Long> {
    @Modifying
    @Query("update Event e set e.seatsLeft = e.seatsLeft - :n where e.id = :id and e.seatsLeft >= :n")
    int takeSeats(@Param("id") long id, @Param("n") int n);
}

@Service
public class TicketService {
    private final EventRepository events;
    private final TicketRepository tickets;

    public TicketService(EventRepository events, TicketRepository tickets) {
        this.events = events;
        this.tickets = tickets;
    }

    @Transactional
    public void buy(long eventId, long customerId, int n) {
        if (events.takeSeats(eventId, n) == 0) {
            throw new SoldOutException(eventId);
        }
        tickets.save(new Ticket(eventId, customerId, n));
    }
}

@Service
public class EventAdminService {
    private final EventRepository events;

    public EventAdminService(EventRepository events) {
        this.events = events;
    }

    @Transactional
    public void rename(long eventId, String title, String venue) {
        events.findById(eventId).orElseThrow().rename(title, venue);
    }
}
```
