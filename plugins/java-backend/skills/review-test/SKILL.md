---
name: review-test
description: Review JUnit test code in a Spring Boot project for real-behavior coverage, over-design, and Spring test pitfalls. Use when the user asks to review tests, test design, or coverage.
argument-hint: "[test-file-or-directory]"
allowed-tools: Read, Grep, Glob
context: fork
agent: java-backend:test-reviewer
---

# Review Unit Tests

If the `test-reviewer` agent instructions (with "Step 0: Detect the test stack") are not already in your context, as in Codex, where plugin agents do not load: read `../../agents/test-reviewer.md` (relative to this SKILL.md, not the working directory) and follow it, then read the SKILL.md of each skill in its `skills:` list (`java-backend:<skill>` is `../<skill>/SKILL.md`).

Review `$ARGUMENTS`. If empty, review the test files among the uncommitted changes (`git status --short`), or, if there are none, those changed on the current branch. For a production class, review the tests that cover it.

**Most important**: every test scenario must come from real system behavior. Open the code under test before judging its tests.

## What to cover

**Real behavior**
- Every tested exception has a `throw` in the code under test, or comes from the framework for that exact input (Spring MVC answers 400 for a non-numeric `@PathVariable long`)
- Every scenario is one the system can reach, and no "what-if" tests
- The test would fail if the behavior broke: it doesn't only assert on its own stubs, and database-level checks flush first

**The right kind of test** (`java-testing`, "Choose the smallest test that proves the behavior")
- Custom queries, constraints, and locking run against the production database engine, not H2 or mocks
- Concurrency guards are raced by real threads outside a test-managed transaction
- No `@SpringBootTest` where a plain unit test or a slice proves the same thing

**Separate responsibilities**

| Layer | Should test | Should NOT test |
|-------|-------------|-----------------|
| Model | Bean Validation (`@NotBlank`, `@Size`, ...) | |
| Controller | HTTP behavior, status codes, JSON serialization | Validation rules the model tests already cover |
| Service | Business logic, state changes, what rolls back | HTTP concerns |

**Simplicity**
- No base-class hierarchies or helper factories where `new Order(userId, items, amount)` inline is clearer. A builder the project already uses is fine
- Stubs only what the test needs; equivalence classes in one `@ParameterizedTest`
- Asserts state; `verify()` only when the interaction is the behavior (an email sent, a message published)

**Readability**
- Arrange-Act-Assert, one behavior per test, `@Nested` for grouping
- Names and `@DisplayName` follow the project's convention, including its language

## Output format

Write the report in the user's language. Keep code and identifiers as-is. Number the items once, across all sections, so the user can answer "do 1 and 3". Omit empty sections.

```markdown
**Verdict**: one sentence on whether these tests would catch a real regression.
Stack: Spring Boot <version> · JUnit <version> · Mockito/AssertJ/Testcontainers as detected · Reviewed: <scope>

## Fix or delete
### 1. <problem>: `OrderServiceTest.java:42`
Evidence in the code under test (`file:line`), and the change.

## Missing tests
### 3. <behavior>: `OrderService.java:57`
The bug it would catch, and the test type. Most costly bug first.

## Should improve
### 5. <problem>: `OrderServiceTest.java:88`
```

## When to Apply

- Reviewing unit or integration test quality
- Discussing test design or coverage
- Checking tests for over-design

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Counting covered lines instead of behaviors**: name the untested behavior and the bug it hides, not a percentage.
- **Stubbing void methods**: `when(service.voidMethod())` does not compile. Void methods already do nothing by default; use `doThrow(...).when(service).voidMethod()` or `doAnswer(...)` when the test needs behavior.
- **`verify(mock).method()` already means `times(1)`**: it fails when the method was never called, so `times(1)` is redundant. Use `never()`, `times(n)`, or `atLeastOnce()` when you mean something else.
- **Bean overrides fragment the context cache**: `@MockitoBean` / `@MockitoSpyBean` (and `@MockBean` / `@SpyBean` before Spring Boot 3.4) are part of the test context cache key, so every distinct combination starts a new `ApplicationContext` and slows the suite.
- **Prefer AssertJ's collection assertions**: `assertThat(list).containsExactly(...)` reports which element differs, unlike `assertEquals` on whole lists.
