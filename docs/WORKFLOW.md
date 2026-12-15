# Team Communication & Workflow

This document records how the Hiya-ISP team communicates and works together.
It resolves issue #5 ("Agree on communication and workflow").

## Communication

| What | Where | Expectation |
|------|-------|-------------|
| Day-to-day questions and quick updates | Team chat group | Reply within 24 hours on weekdays |
| Task discussion and decisions | GitHub issue comments | Every decision about a task is written on its issue |
| Code and document review | GitHub pull requests | Review within 48 hours |
| Planning and progress | Weekly team meeting | See below |

### Meetings

- **Weekly sync** (30 minutes): each member shares what they finished, what's next, and anything blocking them.
- **Milestone review**: at the end of each milestone, review what was delivered and adjust the plan for the next one.
- Someone takes short notes at each meeting and posts them in the team chat. Action items become GitHub issues.

## Task tracking

- All work is tracked as **GitHub issues**, grouped into **milestones** (one per project phase).
- Assign yourself to an issue before starting it, so two people don't do the same work.
- If a task turns out to be larger than expected, split it into smaller issues.
- Close an issue only when its work is merged or delivered.

## Branches

- `main` holds the reviewed, working version of the project. Nobody commits to it directly.
- Create one branch per issue, named `<issue-number>-<short-description>`, e.g. `5-team-workflow`.
- Keep branches short-lived: merge them within a few days where possible.

## Commits

- Write commit messages in the imperative mood and keep the first line short, e.g. `Add team workflow document`.
- Mention the issue number in the message body, e.g. `Refs #5`.

## Pull requests

1. Push your branch and open a pull request into `main`.
2. Describe what changed, and link the issue with `Closes #<number>` so it closes on merge.
3. At least **one other team member** reviews and approves before merging.
4. The author merges once approved, then deletes the branch.

## Definition of done

A task is done when:

- the work matches what the issue describes,
- it has been reviewed and merged into `main`,
- any related documentation is updated, and
- the issue is closed.
