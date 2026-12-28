# AgentCV blueprints

A blueprint describes the shape of one kind of AI agent team: the roles, what a human decides, the rules and the cadence. AgentCV put these together from public posts, engineering blogs and repositories. This repository holds the `TEAM.md` of each blueprint as published at [agentcv.ai/blueprints](https://agentcv.ai/blueprints) when the files were generated. Each blueprint's page lists its sources.

## Blueprints

| Blueprint | Job, from its TEAM.md | Folder | Page |
| --- | --- | --- | --- |
| Coding team: coordinator, builders, a separate reviewer and a separate tester | Turn tickets into merged, tested changes. | [software-delivery-builder-reviewer-team](blueprints/software-delivery-builder-reviewer-team/) | [agentcv.ai](https://agentcv.ai/blueprints/software-delivery-builder-reviewer-team) |
| Pull-request review gate: coordinator, specialist reviewers, a filter, a human merge | Review every change before a human merges it. | [pr-review-gate](blueprints/pr-review-gate/) | [agentcv.ai](https://agentcv.ai/blueprints/pr-review-gate) |
| Content and social team: dispatcher, drafting bots, a checker, human approval to publish | Draft and schedule posts, videos or a newsletter on a fixed rhythm. | [content-pipeline-with-approval](blueprints/content-pipeline-with-approval/) | [agentcv.ai](https://agentcv.ai/blueprints/content-pipeline-with-approval) |
| Small-business operations team: a chief of staff over single-job function bots | Run the day-to-day back office of a small business. | [chief-of-staff-ops-team](blueprints/chief-of-staff-ops-team/) | [agentcv.ai](https://agentcv.ai/blueprints/chief-of-staff-ops-team) |
| Research team: lead, researchers, a checker, a digest writer, human reads and publishes | Answer a question or keep a topic watched, and hand the human a checked digest. | [research-check-digest](blueprints/research-check-digest/) | [agentcv.ai](https://agentcv.ai/blueprints/research-check-digest) |

## Examples

What a blueprint looks like when it is filled in:

- [Review gate, one pull request](blueprints/pr-review-gate/EXAMPLE.md): a handoff note, five findings and the filter, a rejection and its repair, a question to the human and the closing record.
- [Coding team, one ticket](blueprints/software-delivery-builder-reviewer-team/EXAMPLE.md): a spec, two builders, a rejection and its repair, a stop before spending money, the tests, the merge and the report.
- [AgentCV Build Crew](examples/agentcv-build-crew/TEAM.md): the team that runs agentcv.ai, described by itself, and where it differs from the coding-team blueprint.

The first two cases are invented and describe no real team. They end with questions and answers. None of the three shows that a shape works better than another.

## Using a TEAM.md

Each `TEAM.md` is a plain Markdown file and a starting point to edit.

1. Pick the blueprint whose job is closest to yours and copy its `TEAM.md` into your project. If you share a copy, keep the notice in LICENSE with it.
2. Change the roles, the human step, the rules and the cadence to fit your team.
3. Use it as a written description for the people on the team, or give the text to the agents you run.

This repository makes no claim about how a particular tool reads the file.

## Method and limits

- Structure only. Each `TEAM.md` under `blueprints/` has five sections: Job, Roles, Human, Rules and Cadence. There are no tool-specific prompt or configuration files here.
- AgentCV wrote each blueprint's title and `TEAM.md` as a synthesis across public sources, which are listed on each blueprint's page. They are not any one team's setup, and a source may describe only part of a shape. A line in a blueprint's `TEAM.md` is our suggestion, not evidence that any team works that way or that it works well.
- It is a small set: 5 blueprints, each put together from 6 to 8 team rows. A team row is one team's public write-up or repository, as the blueprint's page lists it with our summary. The people listed have not reviewed or endorsed these files.

## Corrections and removal

To ask for a correction or a removal, here or on the site, e-mail hello@agentcv.ai and name the blueprint and the source. The files under `blueprints/` do not name the people or companies that the blueprint pages list as sources. The [AgentCV privacy notice](https://agentcv.ai/privacy) says how requests about those pages are handled. The `TEAM.md` files under `blueprints/` were generated from the site's content on 2026-12-26 and do not change when the site changes; the site is the current version. The examples were written for this repository on 2026-12-28. Copies that others have already made are outside our control.

## License

[MIT](LICENSE). The license covers the files in this repository. It does not cover anything else on the linked pages, or their sources.
