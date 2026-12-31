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

Implement against the tickets or spec until their acceptance criteria are met. When neither is present, implement the user's ask the same way.

Prove each behavior you change as you make it. Exercise it the way its consumers use it, make the change, exercise it again, and compare the results with what the ticket, ask or review finding requires. Prove each refactor by running the checks that cover it after the change; with no such check, prove it as a behavior. Proof is evidence you observed yourself in this session. Keep each proof as a test when the project's test setup can express it. For a change that already exists, get the earlier result from a temporary worktree at the last commit without it. Record what you cannot prove as an open check for the PR's test plan.

Done when: every acceptance criterion, or each part of the stated ask, is satisfied or deferred with the reason it cannot be met, every changed behavior has earlier and later results that match what is required or an open check, and every refactor has its covering checks passing or an open check.

## Verify

Run the project's checks that cover the changed code. A check that fails the same way in a temporary worktree at the last commit gets an open check.

**Trace criteria.** Map each acceptance criterion to the test, file, or behavior that proves it. A fixture or artifact a ticket names must be the real one. Fix each unmapped criterion or defer it as in Build.

Done when: every project check that covers the changed code has run and passes or has an open check, and every criterion is mapped or deferred.

## Commit

Commit the proved changes with the `/commit` skill, and use `/commit` for every commit.

Done when: `git status` shows a clean tree for the intended work.

## Review

Dispatch a subagent to run the `/review` skill on this branch, and tell it that it was dispatched. Give it the base the user named, if any, and every ticket or spec path this run implements, else the user's ask verbatim. When this run has an earlier review, also give it the latest report and every finding declined so far, each with its reason.

Answer every finding in the report. Fix each one you agree with, and build, prove and commit each fix through Build, Verify and Commit. Commit each fix as a new commit on top of the reviewed commit, so a follow-up review can find the commit it reviewed. Decline the rest, each with a one-line reason and its evidence, such as a `path:line`, a test or command output. After a review that led to a fix, dispatch a follow-up review the same way, up to three reviews per run.

Done when: a review has returned its report, every finding is fixed or declined, and the run's last review led to no fix or was its third.

## PR

Open the pull request against the base with the `/to-pr` skill. Give it each open check from Build and Verify and each deferral with its reason for the test plan, and the last review's findings table, or its "No findings", for a `## Review` heading in the body.

Before you give the table, mark each finding from the last review that you declined as Declined, with its reason in the Reason column. Leave every other row as the review gave it.

Done when: `/to-pr` has returned the PR URL, and the PR body has every open check and deferral in its test plan, and the findings table or "No findings" under `## Review`.
