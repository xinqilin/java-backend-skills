# java-backend for Claude Code and Codex

[![Validate](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

[繁體中文](./README.zh-TW.md) | English

**A Claude Code and Codex plugin that reviews, tests, and designs Spring Boot services the way a senior backend engineer does: by knowing exactly how Spring Data JPA, Hibernate, MySQL, and PostgreSQL behave under concurrency and load.**

## Deep, not broad

The plugin covers one stack and goes deep on it: Spring Boot 4 on Java 21+ (4.2, with 3.x differences noted), Spring Data JPA / Hibernate 7, MySQL 9.7 LTS (with 8.4 differences noted), and PostgreSQL 19. Around that stack it covers the architecture decisions that meet the database: schema changes during rolling deploys, caches, calls to other services, and API contracts. Every behavioral claim in it was checked against vendor documentation or source code, and each reference file lists its sources.

What it checks for:

- **Lost updates in "correct-looking" code**: a `@Transactional` read-modify-write still loses money under MySQL's REPEATABLE READ. PostgreSQL's REPEATABLE READ raises 40001 instead. The plugin knows which database you run.
- **Write skew**: two requests each pass a check and break an invariant together. It names the guard that fixes it: SERIALIZABLE with retry, a lock, or a constraint.
- **Version-dependent JPA behavior**: a collection fetch join with `Pageable` pages in memory before Hibernate 7.4 and in the database from 7.4 on (MySQL, PostgreSQL). `IDENTITY` ids silently disable batch inserts.
- **Index design**: equality columns first and the range or sort column last, not "most selective first". It also knows the MySQL type-conversion trap and online DDL metadata locks.
- **Indexes judged against the code that queries them**: `/java-backend:review-indexes` lists every statement a table receives (derived methods, `@Query`, Specifications, SQL strings, and the SQL Hibernate issues on its own), shows which index serves each, and proposes the smallest set that covers them. It knows that `findByEmailIgnoreCase` generates `UPPER(email)`, and that a `FOR UPDATE` without a usable index makes InnoDB lock every row it scans.
- **Changes that break production, not tests**: renaming a column in one migration while the old version still runs, `@CacheEvict` inside a transaction that lets the old value back into the cache (and Spring Boot's Redis cache never expires it by default), HTTP clients with no timeout, and `@Retryable` left retrying every exception.
- **An entity change that undoes an atomic update**: `decrementStock` is safe on its own, until another transaction loads the same row, changes the price, and Hibernate writes every column back, including the old stock.
- **What the Boot 4 upgrade does to your JSON**: Jackson 3 rejects a missing `int` that Boot 3 read as `0`, writes enums with `toString()`, and ignores a `@JsonSerialize` with the old import. The plugin has the full before-and-after table, measured on Boot 3.5 and 4.2, including JSON columns and Redis.
- **Spring Boot 4 tests**: `@MockitoBean` instead of the removed `@MockBean`, moved test-slice packages, Testcontainers 2, and concurrency tests that actually prove something.

## Install

In Claude Code:

```text
/plugin marketplace add xinqilin/java-backend-skills
/plugin install java-backend@xinqilin
```

Updates arrive when the plugin's `version` changes. Run `claude plugin update java-backend@xinqilin`, or turn on auto-update under `/plugin` → **Marketplaces** → `xinqilin`.

Recommended companion: the official Java language server plugin, so Claude sees compile errors right after editing:

```text
/plugin install jdtls-lsp@claude-plugins-official
```

It needs `jdtls` on your `PATH`.

### Codex

Codex reads the same marketplace (tested with codex-cli 0.160.1):

```bash
codex plugin marketplace add xinqilin/java-backend-skills
codex plugin add java-backend@xinqilin
```

Call a skill by name, for example `$java-backend:code-review src/main/java/com/example/OrderService.java`. Differences from Claude Code:

- Codex does not load plugin agents, so the review commands run in your conversation instead of a read-only helper. Each one reads its agent's instructions and knowledge files itself; your Codex sandbox setting decides whether it may edit files.
- Knowledge may not load on its own when you just ask a question; name the skill to be sure.
- The evals below run on Claude Code only.

## Commands

| Command | What it does | Runs in |
|---------|--------------|---------|
| `/java-backend:code-review [path]` | Reviews Java code: data access and transactions first, then Clean Code and over-design | `code-reviewer` (read-only) |
| `/java-backend:review-pr [pr \| branch] [base]` | Reviews a GitHub PR (via `gh`) or a branch diff | `code-reviewer` (read-only) |
| `/java-backend:review-test [path]` | Reviews tests for real-behavior coverage and Spring test pitfalls | `test-reviewer` (read-only) |
| `/java-backend:write-test [class]` | Writes tests following your project's conventions, then runs them until green | your conversation |
| `/java-backend:review-indexes [entity \| repository \| table]` | Lists every query the code sends to a table, checks each against the existing indexes, and proposes the minimal index set with a safe rollout | `data-architect` (read-only) |
| `/java-backend:optimize-query [query \| file]` | Finds the real bottleneck from the execution plan and proposes a measured fix | `data-architect` (read-only) |
| `/java-backend:design-solution [requirement]` | Designs a feature with explicit consistency guards and a buildable plan | your conversation |

You can also just ask ("review this service", "why is this query slow?"); the knowledge loads when it's relevant.

## How it works

Each review command runs in a read-only helper agent that starts with the relevant knowledge already loaded: transactions and isolation, JPA/Hibernate, SQL performance, schema changes, caching, outbound calls and API design, testing, and Spring Boot version differences. Before giving advice, it reads your `pom.xml` or `build.gradle` and `application.yml`, so the advice matches your Spring Boot, Hibernate, and database versions.

Picture explainers of the core ideas, in English and Traditional Chinese: **https://xinqilin.github.io/java-backend-skills/**

## Evals

`plugins/java-backend/evals/` contains twenty-three cases. Eleven cover the core pitfalls: lost update on MySQL, write skew on PostgreSQL, fetch join pagination, IDENTITY batching, composite index order, Spring Boot 4 tests, an index audit of a repository, a locking read without an index, covering versus lookups back to the table, a cache eviction inside a transaction, and a column rename during a rolling deploy. Four depend on version-specific facts: `sync = true` on Spring Boot's Redis cache, Spring Framework 7 `@Retryable` around a payment, read-your-writes on a PostgreSQL 19 replica, and `Page` as a JSON contract. Four were added in 2.4.0: an entity update that overwrites a counter, a lock taken after the entity was loaded, a `save()` that publishes domain events, and the Jackson 3 defaults after an upgrade to Boot 4. Four more were written after the runs below and have no results yet: a field removed from a JSON column, a Redis serializer that stores no type, old `spring.jackson.*` keys, and Flyway's lock with `CREATE INDEX CONCURRENTLY`. Each case runs three times with the plugin and three times without it:

```bash
claude plugin eval plugins/java-backend --runs 3 --model sonnet --judge-model haiku --max-cost-usd 10 --no-publish
```

Pass the model you work with (for example `--model opus`): results differ between models, as the two sets below show. Run it from a regular terminal. Inside Claude Code's sandbox every run fails at setup with `EPERM`, because the harness creates its temporary directories under `/tmp`.

### Opus 5.6

2026-12-24, plugin 2.4.0, Claude Code 2.1.358, `--model claude-opus-5-6`, judge `haiku`, 114 runs, $16.33. The sixteen cases not listed scored 1.00 with and without the plugin:

| Case | With plugin | Without | Δ |
|------|-------------|---------|---|
| `retryable-charge` | 1.00 | 0.89 | +0.11 |
| `write-test-boot4` | 1.00 | 0.92 | +0.08 |
| `boot4-jackson-defaults` | 0.50 | 1.00 | -0.50 |

Mean Δ across the nineteen cases: -0.02. What that does and doesn't show:

- On a plain question about pasted code, Opus 5.6 knows what these cases test, including the recent facts that Sonnet needed the plugin for. The two positive differences are one run in three each, within the noise.
- The -0.50 is one regex that required the name `FAIL_ON_NULL_FOR_PRIMITIVES`. The judge accepted the explanation in all six runs, but the answers with the plugin explained the 400 without naming the setting. The skill now names it, and the regex is gone because the judge already grades the content. The table keeps the scores as measured.
- A run with the plugin cost about twice as much ($0.19 against $0.10) and took 28 seconds instead of 25.
- A knowledge skill loaded in 37 of the 42 runs that check for it. In `save-publishes-event` it never did.
- The suite doesn't measure the review commands on a whole project.

### Sonnet

2026-12-05, the fifteen cases of that version (plugin 2.3.0, Claude Code 2.1.337, `--model sonnet`, judge `haiku`, 90 runs, $4.60). The eleven cases not listed scored 1.00 with and without the plugin:

| Case | With plugin | Without | Δ |
|------|-------------|---------|---|
| `redis-sync-stampede` | 1.00 | 0.50 | +0.50 |
| `page-json-contract` | 1.00 | 0.67 | +0.33 |
| `retryable-charge` | 0.89 | 0.56 | +0.33 |
| `write-test-boot4` | 0.75 | 0.75 | 0.00 |

Mean Δ across the fifteen cases: +0.08. What that does and doesn't show:

- The core pitfalls are no longer a test: Sonnet answers them without the plugin. They stay as regression checks.
- The plugin leads where the answer depends on a recent, version-specific fact and its knowledge loads. In `redis-sync-stampede`, every run with the plugin said that Spring Boot's Redis cache takes no lock for `sync = true`, not even within one instance; no run without it did, and two of them said `sync = true` protects a single JVM or instance. In `retryable-charge`, every run with the plugin stated that Spring Framework 7 applies `@Retryable` outside `@Transactional`, so each attempt is a new transaction that sends the charge again; its one miss is the timeout regex, which that run's wording ("connect or read timeout") didn't match. In `page-json-contract`, every run with the plugin recommended `PagedModel` or `VIA_DTO`; two of three without it didn't.
- An earlier run the same day scored a mean Δ of 0.00. Knowledge skills often didn't load on a plain question, and when the cache rule did load, its wording about `sync = true` was misread. The skill descriptions now lead with the annotations and APIs found in code, the PostgreSQL 19 `WAIT FOR LSN` rule moved from a reference file into the skill, and the `sync = true` rule was rewritten.
- Knowledge still doesn't always load on its own: no run of `lost-update-mysql`, `locking-read-no-index`, or `rename-column-rolling-deploy` loaded a skill (they pass anyway). The review commands don't depend on this: their agents start with the knowledge preloaded.
- A difference of ±0.17 is one run in three, within the noise of three runs. `replica-read-your-writes-pg19` shows it: the baseline named `WAIT FOR LSN` in three of three runs here and in one of three in the earlier run.
- `write-test-boot4` scores 0.75 in both arms: every run added a test for a non-numeric id (400 from Spring MVC), which the judge counted as a scenario the controller doesn't produce. 2.4.0 fixes that grader and the timeout regex above.

## FAQ

**How is this different from Claude Code's built-in `/code-review`?**
The built-in review looks for correctness bugs in a diff, in any language. `java-backend` adds stack knowledge it doesn't have: per-database isolation semantics, Hibernate version behaviors, and Spring Boot 3 vs 4 APIs. Use both.

**Which language does it answer in?**
Yours. The plugin's files are in English, and every command answers in the language you write in.

**Does it change my code?**
The review and analysis commands are read-only. `/java-backend:write-test` and `/java-backend:design-solution` run in your conversation, so you see and approve each edit.

**Upgrading from 1.x (`bill-*` plugins)?**
See [CHANGELOG.md](CHANGELOG.md#upgrading-from-1x).

## Contributing

Corrections with an official source are the most valuable contribution. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Copyright 2025-2026 Bill Lin. Licensed under the [Apache License 2.0](LICENSE).
