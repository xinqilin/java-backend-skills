---
name: code-review
description: Review Java/Spring Boot code for correctness, JPA and database pitfalls, Clean Code, and over-design. Use when the user asks to review a Java file, class, or directory.
argument-hint: "[file-or-directory]"
allowed-tools: Read, Grep, Glob
context: fork
agent: java-backend:code-reviewer
---

# Code Review

If the `code-reviewer` agent instructions (with "Step 0: Detect the stack") are not already in your context, as in Codex, where plugin agents do not load: read `../../agents/code-reviewer.md` (relative to this SKILL.md, not the working directory) and follow it, then read the SKILL.md of each skill in its `skills:` list (`java-backend:<skill>` is `../<skill>/SKILL.md`).

Review `$ARGUMENTS`. If empty, review the uncommitted changes (`git diff HEAD`, plus untracked files from `git status --short`); if there are none, review the current branch against the default branch. Say in one line which of these you reviewed.

For a file or a diff, also read what decides whether it is correct: the entities, repositories, migrations, configuration, and callers it touches, and the other writers of the same rows. Report problems in the code under review; mention a problem elsewhere only when it breaks the code under review.

## What to cover

Work through every area that applies. The rules behind each line are in the preloaded skills.

**Data access and transactions**
- Every read-modify-write on a shared row has a guard, and no other writer of that row undoes it
- `@Transactional` sits on the use case (service) method, is reached through the proxy, and rolls back on the exceptions the method really throws; a repository method that carries its own is fine
- No remote call, message, or file write inside a transaction
- No N+1. A collection fetch join with paging is a finding only on Hibernate before 7.4 (Boot 4.0 and 3.x)

**Queries and indexes**, for every repository method, `@Query`, Specification, and SQL string in scope, against the migrations
- Every locking query and `@Modifying` update or delete has an index on its predicate that a migration really creates
- No `IgnoreCase`, `Containing`, or `EndingWith` on a path that needs an index; filter plus sort served by one index
- Uniqueness the code assumes (`Optional<T> findByEmail`) is enforced by a constraint; results are bounded; a client `sort` has an allow-list
- For a whole table, recommend `/java-backend:review-indexes`

**Migrations, caching, outbound calls, APIs**
- Each migration works with the version before it and the version after it
- Cache evictions happen after commit, and entries have a TTL
- Outbound clients have connect and read timeouts; retries cover only transient failures of idempotent calls
- Endpoints bound page sizes, don't serialize `Page`, and map expected failures to 4xx
- JSON on Boot 4 follows Jackson 3 (`spring-boot-baseline`): optional primitives in request records, enums that override `toString()`, leftover `com.fasterxml.jackson.databind` imports, and JSON that is stored, cached, hashed, or signed

**Code**
- Exceptions keep their cause and context; nothing is swallowed
- Inputs that can invert a rule are rejected (a negative amount or quantity)
- Constructor injection; no business rules in controllers
- Names say what the code does; a method does one thing

**Over-design**
- Abstractions, options, or fields that no current caller needs
- An interface with one implementation, unless it is a port around a remote system or a persistence boundary the project already uses
- Weigh each suggestion you make by the same standard: propose the smallest change that removes the problem

## Output format

Write the report in the user's language. Keep code and identifiers as-is. Number the findings once, across both sections, so the user can answer "fix 1 and 3". Omit empty sections.

```markdown
**Verdict: Block / Approve with changes / Approve**: one sentence with the main reason.
Stack: Spring Boot <version> · Java <release> · <MySQL|PostgreSQL> <version> · Reviewed: <scope>

## Must fix

### 1. <the failure, in a few words>: `File.java:42`
What happens: the input or interleaving, and its result.
Fix: the smallest change, as code when that is clearer than a sentence.

## Should improve

### 4. <problem>: `File.java:88`
Why it matters, and the fix, in a sentence or two.

## Checked, not a problem
Code that looks like a known pitfall but is correct here, and why.

## Assumptions
What you couldn't confirm from the code, and which finding would change.
```

## When to Apply

- Quality review of Java/Spring Boot code
- Checking JPA, transaction, and database access code for correctness and performance
- Detecting over-design and suggesting simplifications

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Praising a guard without checking the other writers**: an atomic `decrementStock` is undone by any transaction that loads the same entity, changes another field, and lets Hibernate write every column back.
- **Trusting `@Table(indexes = ...)` or `@Column(unique = true)`**: with Flyway or Liquibase, only the migrations count.
- **Recommending that a "redundant" `save()` be removed**: it may be what publishes the aggregate's domain events.
- **Lombok `@Data` on entities is a bug source**: generated `equals`/`hashCode` and `toString` use every field, which breaks with Hibernate proxies and can trigger lazy loading. Use `@Getter`/`@Setter` and write identity-based `equals`/`hashCode` deliberately.
- **A fix that brings its own problem**: a new status value breaks the old version during a rolling deploy, a new index costs every write, and a retry needs an idempotent target. Check your fix against the same list.
- **Beware reviewer bias**: "the way I usually write it" is not "the correct way"; state the concrete reason for every suggestion.
