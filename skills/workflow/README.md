# Workflow

Skills for delivering a change as a draft PR.

## Delivery

Use [implement](implement/SKILL.md) for the full delivery workflow. It runs when a request says "implement", so a request without the word gets a direct edit instead:

```text
implement → commit → review → to-pr
```

It implements and proves the change, then uses [commit](commit/SKILL.md) to create commits and [review](review/SKILL.md) to review the branch. It fixes the findings it agrees with and reviews again, then uses [to-pr](to-pr/SKILL.md) to open the PR with this run's findings and their status. It branches off the default branch, or a base you name, which it creates when the remote does not have it. Without a named base, it stops on a branch that has a PR.

You can also use the skills independently:

- **commit** — Commit working-tree changes.
- **review** — Review a branch or pull request against the project rules and its ticket or spec. It reviews the whole branch; given an earlier report, it checks only the commits made since that review.
- **to-pr** — Open a PR from committed changes or refresh an existing PR description.

All three delivery skills support explicit invocation and automatic selection when relevant.

### Tickets on a feature branch

To deliver tickets that block each other as one feature, with a PR for each ticket, name the feature branch as the base on every run:

```text
implement .scratch/login/issues/01-add-form.md against feature/login
```

The first run creates and pushes `feature/login` from the default branch. Each run branches off the updated feature branch and opens its PR into it. Merge each ticket's PR before you run the tickets it blocks, so the next run pulls its code. Without a named base, a run on a ticket branch that has a PR stops. After the last ticket merges, run `to-pr` on the feature branch to open its PR to the default branch.

## Optional planning

Explicitly invoke [bootstrap-planning-skills](bootstrap-planning-skills/SKILL.md) in the target repository to install Matt Pocock's planning skills, run `/setup-matt-pocock-skills`, and document the pipeline in `AGENTS.md`:

```text
grill → spec → tickets → implement
```

Bootstrap is explicit-only. Planning is optional: you can start with `implement` when the requested change is already clear.
