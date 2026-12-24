---
name: review-pr
description: Review a GitHub pull request (by number, via gh) or a branch diff in a Java/Spring Boot repository. Use when the user asks to review a PR or compare branches before merging.
argument-hint: "[pr-number | compare-branch] [base-branch]"
allowed-tools: Read, Grep, Glob, Bash(gh pr view *), Bash(gh pr diff *), Bash(gh repo view *)
context: fork
agent: java-backend:code-reviewer
---

# PR Review

If the `code-reviewer` agent instructions (with "Step 0: Detect the stack") are not already in your context, as in Codex, where plugin agents do not load: read `../../agents/code-reviewer.md` (relative to this SKILL.md, not the working directory) and follow it, then read the SKILL.md of each skill in its `skills:` list (`java-backend:<skill>` is `../<skill>/SKILL.md`).

Arguments: `$ARGUMENTS`

```text
/java-backend:review-pr 123                    # GitHub PR #123
/java-backend:review-pr                        # current branch vs the default branch
/java-backend:review-pr feature-auth           # feature-auth vs the default branch
/java-backend:review-pr feature-auth develop   # feature-auth vs develop
```

A number (`123` or `#123`) means a GitHub PR; anything else means a branch comparison. Without a base branch, use the repository's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, or `gh repo view --json defaultBranchRef`); never assume `master` or `main`.

## Workflow

### Step 1: Gather the change

- **GitHub PR**: `gh pr view <n> --json number,title,body,state,author,baseRefName,headRefName,headRefOid,additions,deletions,changedFiles,commits,reviews,comments`, then `gh pr diff <n>`.
- **Branch comparison**: `git diff <base>...<compare> --stat`, `git log --oneline --no-merges <base>..<compare>`, then `git diff <base>...<compare>`.

The working tree may be on another branch. To read a changed file in full, take it from the PR's side: `git show <headRefOid>:<path>`. If that commit isn't local, run `git fetch origin pull/<n>/head` first. Never switch the user's branch.

Start from what the PR claims to do. Skip points that earlier reviews in the PR already settled.

### Step 2: Review the code

Cover the same areas as `/java-backend:code-review`: read `../code-review/SKILL.md` (relative to this SKILL.md, whose directory is `${CLAUDE_SKILL_DIR}`) for "What to cover" and its Gotchas.

Judge the changed lines, and read enough around them to do it: the whole method, the entity, the migrations, and the other writers of the same rows. A problem that was there before the PR is worth one line under "Outside this PR", unless the PR makes it worse.

### Step 3: PR-specific checks

- **Does it do what it claims?** Missing cases, or behavior the description doesn't mention.
- **Tests**: new behavior has a test that would fail without the change, and a bug fix has a regression test. Check that the tests assert something real, not only that they exist.
- **Queries and indexes**: for each new or changed query, name the index that serves it, in this PR's migrations or earlier ones. For a dropped or replaced index, check that no remaining query needs it.
- **Migrations**: never an edit to an applied one. Safe on a large live table: MySQL `ALGORITHM`/`LOCK` and metadata locks; PostgreSQL a short `lock_timeout` for plain DDL, and `CONCURRENTLY` in a non-transactional script without a short timeout, and not under Flyway's transactional lock (`spring.flyway.postgresql.transactional-lock=false`). Works with the version that is still running during the deploy.
- **Compatibility**: removed or renamed public methods, endpoints, JSON fields, enum values, or message formats that a client or the previous version still uses. A Boot 3 to 4 upgrade changes the JSON itself: go through `spring-boot-baseline`, "Jackson 3 changes behavior".
- **Leftovers**: `System.out.println`, `printStackTrace`, new `TODO`/`FIXME`, and files that don't belong. Look only at added lines: `git diff <base>...<compare> | grep -nE '^\+.*(System\.out\.println|printStackTrace|TODO|FIXME)'`.

## Output format

Write the report in the user's language. Keep code and identifiers as-is. Number the findings once, across both sections, so the user can answer "fix 1 and 3" or paste one into the PR. Omit empty sections.

```markdown
**Verdict: Block / Approve with changes / Approve**: one sentence with the main reason.
PR #<n> <title> · <head> → <base> · <files> files, +<additions> -<deletions>
Stack: Spring Boot <version> · Java <release> · <MySQL|PostgreSQL> <version>

What it does: one or two sentences, and whether that matches the description.

## Must fix

### 1. <the failure, in a few words>: `File.java:42`
What happens: the input or interleaving, and its result.
Fix: the smallest change, as code when that is clearer than a sentence.

## Should improve

### 4. <problem>: `File.java:88`
Why it matters, and the fix, in a sentence or two.

## Tests
What the tests prove, and the missing test that matters most.

## Outside this PR
Problems that were there before.

## Checked, not a problem
Code that looks like a known pitfall but is correct here, and why.

## Assumptions
What you couldn't confirm from the code, and which finding would change.
```

## When to Apply

- Reviewing a GitHub PR or a branch comparison
- Quality gate before merging
- Assessing the impact of cross-file changes

## Gotchas

<!-- Keep adding mistakes Claude repeatedly makes. -->

- **Reading a changed file from the working tree**: it shows the user's current branch, not the PR. Use `git show <headRefOid>:<path>`.
- **Very large PRs**: `gh pr diff` can fail or be too large to read in one pass. Fetch the head as above and review per file with `git diff <base>...<head> -- <path>`, persistence and transaction code first. Say which files you didn't read.
- **`gh` fails with `x509: OSStatus -26276`**: that is Claude Code's macOS sandbox, not the PR or the login. Fall back to `git fetch` and a branch comparison, and tell the user what you couldn't read (description, comments).
- **Rename detection has a similarity threshold**: git pairs a rename only when the files are at least 50% similar by default, so a moved-and-rewritten file shows up as delete + add. Lower the threshold (`git diff -M30%`) when a PR moves and edits files.
- **Green CI is not a quality verdict**: CI checks compilation and tests, not design, concurrency, or query behavior.
