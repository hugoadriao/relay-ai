# Workflow Integration: atomic-commits in the Matt Pocock Flow

## The complete workflow

```
1. Developer has a task/ticket
   ↓
2. /@to-tickets
   → Marks which specialist should handle it (langgraph-expert, fastapi-expert, etc.)
   ↓
3. /@implement (or /@implement-spec)
   → Specialist implements the changes
   ↓
4. /@atomic-commits  ← NEW STEP
   → Dev reviews staged changes for atomicity
   → Skill suggests how to break them if needed
   ↓
5. Dev stages and commits
   → Each commit follows: type: Verb description (max 73 chars)
   → Passes local commit hooks
   ↓
6. Dev pushes to PR
   → Can use /@pr to review the full PR before push
```

## Why this order?

- **After `/@implement`**: Changes are staged; perfect time to validate atomicity
- **Before `git commit`**: Can still refactor with `git add -p` if needed
- **Before `git push`**: Last chance to ensure commits are clean and reviewable

## Specialist agents guide

Both **`langgraph-expert`** and **`fastapi-expert`** include this guidance:

> After you finish implementing, suggest the developer use `/@atomic-commits` to
> ensure staged changes are truly atomic (one concern per commit) before committing.

This means:
- Specialists implement and stage the changes
- Specialist reminds dev: "Now use `/@atomic-commits` to validate your commits"
- Dev invokes the skill → reviews → potentially refactors commits
- Dev commits with clean, atomic changes

## Example: LangGraph feature

```
Dev: "Implement conversation history storage in the graph"

1. langgraph-expert implements:
   - Adds ConversationHistory node
   - Adds state field for messages
   - Adds checkpointer setup
   - Writes tests
   → Changes staged

2. langgraph-expert suggests:
   "Use /@atomic-commits to review your changes before committing"

3. Dev runs: /@atomic-commits
   → Skill detects 4 concerns:
      a) Add ConversationHistory node
      b) Add state field + checkpointer
      c) Update tests
   
   Suggestion: Break into 2 commits:
   - feat: Add conversation history state and checkpointer
   - test: Add conversation history tests

4. Dev uses: git add -p
   → Stages in two parts, matches the breakdown

5. Dev commits:
   - feat: Add conversation history state and checkpointer
   - test: Add conversation history tests

6. Dev: /@pr
   → Reviews PR, then git push
```

## Model-invoked enhancement (future)

Skills can also be **model-invoked**: when a specialist is about to finish,
it could automatically offer `/@atomic-commits` without waiting for the developer.

This would look like:

```
Specialist implementation finishes...

Agent: "Your implementation is complete and staged. Would you like me to
        validate atomicity with /@atomic-commits before you commit?"

Dev: "Yes"

Agent: Runs atomic-commits skill, suggests breakdown, reports to dev.
```

This is optional but could streamline the workflow even more.

## Validation workflow

Each commit is validated against:

1. **Atomicity checklist**:
   - Single concern per commit?
   - Passes the smell test?
   - Can be reverted independently?

2. **Format standard**:
   - `type: Verb description` (63-73 chars)?
   - Infinitive verb (capitalized)?
   - Footer with issue/task?

3. **Local commit hooks** (if project has them):
   - Passes validation?
   - Follows project-specific rules?

## Tips for developers

- Run `/@atomic-commits` **before** you commit, not after
- Use `git add -p` to selectively stage hunks when breaking apart commits
- Each commit should tell one story: implement, test, or document—not all three
- When in doubt about atomicity, run the skill again on the breakdown
