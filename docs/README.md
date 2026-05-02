# OctoAcme — Project Management Overview

This document gives a concise overview of the project management practices used by OctoAcme. It is intended to provide contributors and stakeholders with a quick reference for how work is planned, tracked, reviewed, and released.

## How we plan and track work
- Issues are the single source of truth for work. Each issue should describe the problem, acceptance criteria, and any relevant context.
- Work is organized into milestoned delivery goals (releases) and prioritized in the backlog.
- We use issue labels to indicate type and priority: `bug`, `enhancement`, `documentation`, `priority/high`, etc.
- Issues that represent work to be done are linked to a milestone and assigned to the appropriate contributor.

## Branching and development workflow
- Use short-lived feature branches named with the pattern: `feat/<short-description>` or `fix/<short-description>`.
- Branches are created from the default branch (e.g., `main`) and PRs target that default branch.
- Commits follow a conventional style (e.g., `feat:`, `fix:`, `docs:`) to make changelogs and releases easier.

## Pull requests and code review
- Every change must be submitted via a Pull Request (PR) and reference the related issue (e.g., `Fixes #123`).
- PRs should contain a clear description of the change, motivation, and any migration or testing notes.
- At least one reviewer is required for non-trivial changes; reviewers focus on correctness, maintainability, and tests.
- Use draft PRs when work is in progress and convert to ready-for-review when it's ready.

## CI and testing
- Pull requests must pass automated CI checks (unit tests, linters, security scans) before merging.
- Maintain a fast, reliable test suite so feedback is immediate for contributors.

## Merging and releases
- Rebase or squash as appropriate to keep the history clear; follow the repository's merge policy.
- Use semantic versioning for releases and generate changelogs from commit messages and PR titles.
- For changes that affect users, document migration steps and update the docs site where applicable.

## Communication and meetings
- Regular backlog grooming and planning sessions are scheduled to align on priorities.
- Use issue comments and PR reviews for asynchronous discussion; escalate to short calls for complex design decisions.

## Documentation
- User-facing documentation lives in the `docs/` folder and should be updated as part of the same PR that changes behavior.
- Keep docs concise and link to design decisions or RFCs when applicable.

This overview is meant to be short — link to the project's handbook or contributing guide for full, detailed policies.
