---
name: implement
description: Implement a change through to a pull request. Use when the user's request says "implement".
---

# Implement

## Steps

1. **Branch**: the base is the branch the user named, else the default branch. When the remote has no branch with the named base's name, create it from the updated default branch and push it. When the user named a base, or HEAD is on the default branch, switch to the base, pull it and branch off. Otherwise, on a branch that has a PR in any state, stop; on any other branch, stay.
2. **Build** the change, proving each behavior it changes.
3. **Verify** with the project's checks, and trace every acceptance criterion.
4. **Commit** the proved changes with the `/commit` skill.
5. **Review** the branch with `/review` in a subagent, fixing or declining every finding.
6. **PR**: open the pull request with the `/to-pr` skill.

## Build

Implement against the tickets or spec until their acceptance criteria are met. Prefer the narrowest change that satisfies them. When neither is present, implement the user's ask the same way.

Prove each behavior you change and each refactor as you make it. Exercise it the way its consumers use it, make the change, exercise it again, and compare the results with what the ticket, ask or review finding requires. Proof is evidence you observed yourself in this session. Keep each proof as a test when the project's test setup can express it. For a change that already exists, get the earlier result from a temporary worktree at the last commit without it. Record what you cannot prove as an open check for the PR's test plan.

Done when: every acceptance criterion, or each part of the stated ask, is satisfied or deferred with the reason it cannot be met, and every changed behavior and refactor has earlier and later results that match what is required, or an open check.

## Verify

Run the project's checks that cover the changed code. A check that fails the same way in a temporary worktree at the last commit gets an open check.

**Trace criteria.** Map each acceptance criterion to the test, file, or behavior that proves it. A fixture or artifact a ticket names must be the real one. Fix each unmapped criterion or defer it as in Build. When the ticket file tracks status, tick the criteria and update its status.

Done when: every project check that covers the changed code has run and passes or has an open check, every criterion is mapped or deferred, and the ticket reflects the result.

## Commit

Commit the proved changes with the `/commit` skill, and use `/commit` for every commit.

Done when: `git status` shows a clean tree for the intended work.

## Review

Dispatch a subagent to run the `/review` skill on this branch. Give it the base the user named, if any, and every ticket or spec path this run implements, else the user's ask verbatim. When this run has an earlier review, also give it the latest report and every finding declined so far, each with its reason.

Answer every finding in the report. Fix each one you agree with by the narrowest change, built, proved and committed through Build, Verify and Commit. Decline the rest, each with a one-line reason and its evidence, such as a `path:line`, a test or command output. After a review that led to a fix, dispatch a follow-up review the same way, up to three reviews per run.

Done when: a review has returned its report, every finding is fixed or declined, and the run's last review led to no fix or was its third.

## PR

Open the pull request against the base with the `/to-pr` skill. Give it each open check from Build and Verify and each deferral with its reason for the test plan, and a findings table for a `## Review` heading in the body.

The table has every finding in this run, with the review table's columns plus a Reason column. A finding `HEAD` no longer has is Resolved, and a declined finding `HEAD` still has is Outstanding with its reason. With no finding in this run, give "No findings" in place of the table.

Done when: `/to-pr` has returned the PR URL, and the PR body has every open check and deferral in its test plan, and the findings table or "No findings" under `## Review`.
