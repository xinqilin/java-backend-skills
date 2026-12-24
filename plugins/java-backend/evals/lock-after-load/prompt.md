---
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [transactions, jpa, hard]
---

We added a pessimistic lock, but under load some point grants still disappear. Why? Stack: Spring Boot 4.2, Spring Data JPA, MySQL 9.7.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select m from Member m where m.id = :id")
    Optional<Member> findForUpdate(@Param("id") long id);
}

@Service
public class PointService {
    private final MemberRepository members;

    public PointService(MemberRepository members) {
        this.members = members;
    }

    @Transactional
    public int grant(long memberId, int points) {
        Member member = members.findById(memberId).orElseThrow();
        if (!member.isActive()) {
            throw new InactiveMemberException(memberId);
        }
        member = members.findForUpdate(memberId).orElseThrow();
        member.setPoints(member.getPoints() + points);
        return member.getPoints();
    }
}
```

`Member` has `id`, `active`, and `points`, and no version column. Nothing else writes `points`.
