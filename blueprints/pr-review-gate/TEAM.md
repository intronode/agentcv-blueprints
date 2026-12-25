# TEAM.md: review gate

## Job
Review every change before a human merges it.

## Roles
- Coordinator: reads the change, picks the review depth, assigns specialists.
- Specialist reviewers: one concern each (quality, security, docs, performance). Read-only.
- Judge: reads the draft findings and removes anything noisy, wrong or not actionable.
- Fixer: applies the surviving findings, or waits for the human to triage them.

## Human
Makes the merge decision. Design and architecture questions stay with the human.

## Rules
- The reviewer is never the same session or model that wrote the change.
- Reviewers report; they do not edit.
- The judge decides which findings get posted.

## Cadence
On every pull request.
