# TEAM.md: coding team

## Job
Turn tickets into merged, tested changes.

## Roles
- Coordinator: splits the spec into tasks, assigns them, and runs all the tests before a merge the human has approved. No other role merges. Writes no feature code.
- Planner: writes the spec and the acceptance criteria first.
- Builder: one small unit of work per run, on its own branch or worktree.
- Reviewer: read-only. Uses a different session (ideally a different model) than the builder.
- Tester: separate from the builder. Work counts as finished only when the tester passes it.

## Human
Approves the spec, the merge, and anything that deploys, spends or deletes. Other steps run without asking.

## Rules
- One owner per file area; never two agents in the same folder.
- An agent never marks its own work done.
- Cap how many agents run at once to what your plan's usage limit survives.

## Cadence
Per ticket; can run overnight with a report at the end.
