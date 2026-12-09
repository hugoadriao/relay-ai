---
name: atomic-commits
description: Toolkit for validating, decomposing and writing truly atomic commits following a convention: type, infinitive verb capitalized, description (max 73 chars), optional detailed body, and footer with issue/task. Use whenever you stage changes, review commits, or write messages — both to prevent monolithic commits and to follow the project's commit standards exactly.
---

# Atomic Commits

A commit is **atomic** when it contains a single, cohesive unit of work: one feature, one bug fix, one refactor, or one documentation update. Atomic commits are easier to review, to revert selectively, and to understand later.

This skill teaches how to:
1. Detect when staged changes are not atomic (commit smells).
2. Break them into smaller, focused commits.
3. Write messages that follow the project's standard.
4. Validate against the project's commit hooks, if any.

## The commit format

Every commit follows this structure:

```
type: Verb capitalized description (max 73 chars total)

Detailed explanation of *why* and *how*, not *what*.
Only if the title leaves gaps. Keep it concise.

Issue: ISSUE-123
```

### Line 1: `type: description`

- **type**: one of `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `style`
  (`feat` = new feature; `fix` = bug fix; `refactor` = code improvement without changing
  behavior; `docs` = documentation only; `test` = test code only; `chore` = tooling,
  config, or dependencies; `perf` = performance improvement; `style` = formatting)
- **Verb**: starts with an infinitive verb, capitalized (`Add`, `Remove`, `Convert`, `Split`)
- **Description**: short summary, no period at the end
- **Length**: entire line, **max 73 characters** (title + type + ": ")

**Examples:**
- `feat: Add authentication middleware to API routes`
- `fix: Handle null pointer in user profile validator`
- `refactor: Extract logging logic into separate utility`
- `docs: Update README with new API endpoints`

### Lines 3+: Detailed body (optional)

Write this only if the title doesn't make it clear *why* the change is needed or *how* it
was done. Focus on the reasoning and the approach, never on listing what files changed
(that is what `git show` is for).

**When to write it:**
- The change affects multiple systems or layers.
- There is a non-obvious trade-off in the solution.
- The fix works around a subtle bug or constraint.
- The refactor follows a specific pattern worth noting.

**When to skip it:**
- The title is self-explanatory (`Add new utility function`).
- The change touches only one file or a tightly coupled group.

### Footer: `Issue: ISSUE-123`

Always include the issue, task, or branch identifier that prompted the commit.
Replace `ISSUE-123` with the actual identifier from your project's tracking system.

## Detecting non-atomic commits (commit smells)

A staged change shows one or more of these signs it is not atomic:

1. **Multiple file types changed simultaneously** (e.g., Python code + SQL migration + YAML config).
2. **Unrelated concerns mixed** (e.g., fixing a bug in module A and adding a feature in module B).
3. **Files across different layers** (e.g., model, controller, template, all in one commit).
4. **Removal, addition, and modification together** (e.g., deleting old code, adding new code, updating tests in the same commit without clear dependency).
5. **Title would need "and" or "plus"** to be accurate (e.g., "Add validation and refactor response handler").
6. **More than 3–5 files** changed, unless they are tightly coupled by a single responsibility.
7. **git diff is very long** (heuristic: if you need to scroll a lot to see the full diff, it probably covers too much).

## Breaking down non-atomic changes

When you detect a non-atomic change:

1. **Identify the concerns:** Read the diff and list the separate pieces of work:
   - Removing old code (1 commit)
   - Adding new feature (1 commit)
   - Fixing a bug in unrelated code (1 commit)
   - Updating tests (1 or more commits, one per feature/fix)
   - Updating documentation (1 commit)

2. **Reorder with git:** Use `git add -p` (patch mode) to stage hunks selectively, or
   `git reset --soft HEAD~1` to unstage and rewrite history (only do this for unpushed commits).

3. **Commit in dependency order:**
   - Foundational changes first (e.g., new utility, new model field).
   - Features/fixes that depend on them second.
   - Tests and documentation last.

4. **Verify each commit stands alone:** Try `git log -p` to review each commit in isolation.
   Each one should make sense without reading the next one.

## Validating against project hooks

If the project has a commit message hook (e.g., `.husky/prepare-commit-msg`, `.git/hooks/commit-msg`,
or a custom CI check), that hook's rules take precedence over this skill. Before suggesting a
message:

1. **Look for the hook** in `.husky/`, `.git/hooks/`, or the CI configuration (GitHub Actions,
   etc.).
2. **Run it locally** (if the project has Node and husky: `npx husky run prepare-commit-msg .husky/commit-message.txt`).
3. **Follow its rules exactly.** If the hook rejects a message this skill would accept, the hook
   wins.
4. **Point out conflicts** to the developer if the hook's rules seem to contradict this skill.

## Writing messages: step by step

1. **Pick the type** based on what changed: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`.
2. **Choose an infinitive verb** that describes the action: `Add`, `Remove`, `Convert`, `Merge`,
   `Split`, `Extract`, `Inline`, `Rename`, `Handle`, `Fix`, `Improve`, `Deprecate`.
3. **Write a one-line summary** (max 73 chars with type, verb, and description).
4. **Count the characters** to stay under 73.
5. **If the title is unclear**, add a detailed body explaining *why* and *how* (not *what*).
6. **Add the footer** with the issue/task identifier.
7. **Validate** against the project's commit hook, if one exists.

## Example: breaking down a monolithic commit

**Before:** One commit with 8 files, mixing concerns:
```
refactor: Extract logging logic and add auth middleware

- Remove old logging from app.py
- Create new logging utility in utils/logger.py
- Add AuthMiddleware to routes
- Update tests
```

**After:** Four atomic commits:
```
chore: Create logging utility module

docs: Update README with logging configuration

feat: Add authentication middleware to API routes

test: Add tests for middleware authentication flow
```

Each commit is now focused, reviewable, and independently valuable.

## Verify

When reviewing staged changes or commits already written:

1. **Read the title first**: Does it tell you what changed without reading the description?
2. **Count concerns**: How many separate pieces of work are in this commit? If more than one,
   it is not atomic.
3. **Check the format**: Does it match the standard (type, infinitive verb, 73 chars, footer)?
4. **Look for smells**: Does the diff show any of the signs listed above?
5. **Test the hook** (if one exists): Does `git commit -m "..."` pass validation?
6. **Imagine reverting it**: Would reverting this commit alone break something? If yes, it
   probably covers too much.

## Integration with the Matt Pocock workflow

This skill fits naturally into the development flow:

1. **After `/@implement` (or `/@implement-spec`)**: The specialist agent (e.g., `langgraph-expert`,
   `fastapi-expert`) completes the implementation.
2. **Dev invokes `/@atomic-commits`** to review staged changes before committing.
3. **If changes are not atomic**, the skill suggests how to break them into separate commits.
4. **Dev commits and pushes** with clean, reviewable commits.

The specialist agents can also **offer** `atomic-commits` as a next step after implementation,
to prevent monolithic commits from reaching the repository.

**Handoff pattern**: Specialists → `atomic-commits` → developer stages and commits.

## Report

When done, in a few lines:

- whether the staged changes or commits are atomic;
- the concerns mixed in, if any;
- whether they follow the format standard (type, verb, length, footer);
- whether they pass the project's commit hook;
- the suggested breakdown, if changes should be split.
