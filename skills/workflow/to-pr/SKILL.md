---
name: to-pr
description: Pull requests. Open one or refresh an existing PR description.
---

# Create or update a pull request

1. **Resolve scope.** Find the current branch, its PR if any, and the base: the PR's base, else the branch the user named, else the remote default branch. On the base branch, stop. Done when the range from the base to `HEAD` has at least one commit.
2. **Read the whole change.** Read every commit and the whole three-dot diff against the base. Done when every commit and every changed path is read.
3. **Draft** the title and body per *Title and body*. Done when every changed area is in the body or left out as implementation detail.
4. **Publish.** Push the branch, then create a draft PR with `gh pr create --draft` or update with `gh pr edit`. The author marks the PR ready for review, which starts CI that skips drafts. Leave an existing PR's draft state as it is. Done when GitHub returns the PR and its body matches the text from step 3.
5. **Report** the PR URL, whether it is a draft, which checks passed and which are outstanding, and every uncommitted path, which stays out of the PR.

## Title and body

Write every line about the diff: what it changes, and how a reader can check it. Give a new PR the repository's conventional-commit title, and keep the title on a description-only update. Drop "What changed" when it repeats the Summary. Tick a test-plan box only when you have its passing result. Under `## Review`, copy the findings table you were given, without the report's intro line, and write each Evidence cell as a `path:line`, test or command output. With no table given, keep an existing `## Review` section as it is.

```markdown
## Summary
- <1-3 bullets: the result of the change>

## What changed
### <behavior group>
- <behavior change>

## Test plan
- [x] <check whose passing result you have>
- [ ] <check still outstanding>
```
