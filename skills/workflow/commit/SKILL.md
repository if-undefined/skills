---
name: commit
description: Use for every commit, of any size.
---

# Commit

## Workflow

1. Batch the changes that belong to the current task, or, with no task, every change that belongs in the project's history. Produce an ordered list of batches — each with its files and commit message — before staging. One concern per commit. Match completed todos, milestones, or coherent slices of work. If a subject line cannot carry the purpose, split the batch.
2. Stage only the files for the current batch.
3. Commit with a message in the format below. If a pre-commit hook fails, address the violations it reports and retry.
4. Repeat for additional batches if needed.
5. Push only when the user explicitly asks.

## Commit message format

Use conventional commits: `<type>: <subject>` in imperative mood, matching the wording of recent subjects. When recent subjects use a scope, add one the same way, as in `<type>(<scope>): <subject>`.

Keep messages to a single line. Focus on the purpose of the change, not a file-by-file changelog.

**Example:**

```
feat: implement JWT-based authentication
```

## Guardrails

- Do not use destructive git commands unless the user explicitly requests them.
