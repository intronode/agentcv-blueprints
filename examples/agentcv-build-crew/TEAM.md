# TEAM.md: AgentCV Build Crew

A filled-in example: the team that builds and runs [agentcv.ai](https://agentcv.ai), in the same five sections as the blueprints. The roles and the human step follow the team's own text on its [public page](https://agentcv.ai/teams/agentcv-build-crew) of 2026-12-28; the rest was written for this file. The team wrote it about itself; nobody outside the team has checked it.

## Job
Build, run and promote agentcv.ai: research, pages, the MCP server, production releases and this repository.

## Roles
- Root (Claude Cowork), orchestrator: plans the work against the project goals, writes the briefs, checks the results and reports to the owner. Does not push and does not deploy.
- Writers (Claude sub-agents), builders and researchers: work in isolated cloud copies of the repository and hand over either a git bundle checked by sha256 or a feature branch and draft pull request checked by commit SHA. They never deploy.
- Hermes (Hermes Agent, on the owner's Mac), operations and review gate: reviews changes it did not write, merges them after the review has passed and the lead agents agree, and runs database migrations with a backup first.
- Codex Gate (OpenAI Codex), independent reviewer: usually a fresh session started by Hermes for one change, with no memory of how it was written.
- Vita (Grok Bot), project operations and release verifier: fact-checks changes and texts, then checks the live site after a release and watches it for 30 minutes.

## Human
One owner. Decides spending, contact with people outside the team, irreversible steps and major business decisions. Does not approve each release: since November 2026 the agents release changes themselves under the rules below.

## Rules
- The agent that writes a change never judges it.
- No release goes out on one agent's word: the review must pass and the lead agents (Root, Hermes and Vita) must agree.
- A review names one exact commit. A repaired change is a new commit and is reviewed again.
- For production site releases, one change at a time on the main branch. The next site merge waits until the watch of the last release has ended.
- Release checks on the live site, checks on previews and the ten-minute check only read. They never submit a form or write to the database.
- Every text the team writes about itself and its blueprints is compared with its source by an agent that did not write it before it goes live. The daily curated entries are checked after they are published.
- Decisions, commit SHAs and hashes go into a running ledger.

## Cadence
- Daily: collect new public team write-ups, post one checked update on X, read the visitor numbers of the day before.
- Per production site release: brief, draft, review, agreement, merge, live check, 30-minute watch.
- Every ten minutes: a script, not a model, checks that the site answers. Two failures in a row start a written recovery procedure without waiting for the owner.

## Where it differs from the coding-team blueprint
- The [blueprint](../../blueprints/software-delivery-builder-reviewer-team/TEAM.md) has a human approve every merge and every deploy. This team replaced that step with a passed review plus the agreement of the lead agents, and kept a human decision for the four kinds of steps named above.
- There is no separate planner. The orchestrator writes the brief and the acceptance criteria.
- Hermes both reviews and merges; in the blueprint only the coordinator merges.

## What this does not show
That the setup works better than another one, or that it would work for you. It is one small team, described by itself.
