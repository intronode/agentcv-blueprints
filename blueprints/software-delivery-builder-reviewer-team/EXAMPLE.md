# EXAMPLE.md: coding team

This case is invented. It describes no real team, person, customer or result.

It walks one ticket through the `TEAM.md` in this folder. Each step names the line it follows. Anything the file does not say is marked *added for this case*.

## The task as it arrives

Ticket: "Shop staff want to download the orders list as a CSV file, using the same filters as the screen."

## The TEAM.md, filled in for this case

- **Job:** turn this ticket into a merged, tested change.
- **Coordinator:** splits the spec into tasks, assigns them, runs all the tests before the approved merge. The only role that merges. Writes no feature code.
- **Planner:** writes the spec and the acceptance criteria first.
- **Builders:** two. Builder A owns the server export code; Builder B owns the orders screen. One small unit of work per run, each on its own branch.
- **Reviewer:** read-only, a different session and a different model from both builders.
- **Tester:** separate from the builders. Work is finished only when the tester passes it.
- **Human:** the developer who runs the shop's software. Approves the spec, the merge, and anything that deploys, spends or deletes.
- **Rules:** one owner per file area; no agent marks its own work done. Limit concurrent agents to what the plan allows. *Added for this case:* the plan allows two agents at a time, including the builders.
- **Cadence:** per ticket, with a report at the end. Not overnight here, because the human has to answer on the way.

## Walk-through

**Step 1. Planner writes the spec.** *(Roles: planner)*
Acceptance criteria: (a) an "Export CSV" button on the orders screen; (b) the file contains every order that matches the current filters, not only the visible page; (c) columns: order number, date, customer name, total, status; (d) no payment card data in the file.

**Step 2. Human approves the spec.** *(Human: approves the spec)* Approved as written.

**Step 3. Coordinator splits and assigns.** *(Roles: coordinator; Rules: one owner per file area; cap)*
Two tasks, two folders, two builders. The note to Builder B:

> **Handoff: coordinator to Builder B**
> Task: "Export CSV" button on the orders screen. Criteria (a) and (b).
> Your area: the orders screen folder only. Builder A owns the server export folder; do not edit it.
> Call the export with the current filters. The server returns the file.
> Branch: your own. One unit of work this run.
> Done means: the tester passes it, not you.
> Stop and report if the task needs a change outside your folder.
> *(The format of the note and the last line are added for this case.)*

**Step 4. Builders build.** *(Roles: builder)*
Builder A starts the export on the server. Builder B adds the button and hands its branch to the reviewer. Neither marks its work done (Rules).

**Step 5. Reviewer rejects Builder B's branch.** *(Roles: reviewer, read-only)*
"The button sends the current page number with the filters, so the file holds only the visible page. That fails criterion (b)." The reviewer does not edit; it sends the finding back through the coordinator. *(The way back through the coordinator is added for this case.)*

**Step 6. Repair.** *(Roles: builder, one unit per run)*
In a new run, Builder B sends the filters without the page number. The reviewer reads the branch again and passes it.

**Step 7. Builder A stops and asks.** *(Human: approves anything that spends)*
Builder A finds that very large exports would time out. One way around that is a paid background-job service. Builder A does not add it. The coordinator asks the human:
"Large exports time out. Option 1: add a paid background-job service. Option 2: cap the export at a fixed number of rows and tell the user. Which?"
*(Asking through the coordinator is added for this case.)*

**Step 8. Human decides.** *(Human: approves spending and the spec)*
"No spending. Cap the rows and show a message when the cap is reached." The planner limits criterion (b) to the cap and adds criterion (e) for the message. The human approves the changed spec. In its next run Builder A adds the cap. In another run Builder B adds the message to the orders screen. The reviewer reads both branches and passes them.

**Step 9. Tester checks.** *(Roles: tester)*
Runs criteria (a) to (e) on both branches together *(added for this case)*, with a filter that spans many pages and with a list over the cap. Passes. Only now is the work finished.

**Step 10. Merge.** *(Human: approves the merge; Roles: the coordinator runs all the tests and merges)*
The human approves the merge. The coordinator runs all the tests, then merges both branches. Deploying needs its own approval, so nothing is deployed yet.

**Step 11. Closing record.** *(Cadence: report at the end)*

> **Report: CSV export ticket**
> Spec approved. Changed once after the human's no-spending decision: (b) limited to the cap, (e) added.
> Builder A: server export with a row cap. Builder B: export button and cap message.
> Rejected once: the button exported one page only (criterion b). Repaired and passed.
> Tester: passed (a) to (e). Merged by the coordinator after the human's approval.
> Not done: deploy. Waiting for the human.

## Questions for the reader

1. If Builder B noticed a problem in the server code, why would it not fix it?
2. Who decides that the work is finished?
3. Why did Builder A stop at step 7?
4. Why did the spec go back to the human at step 8?
5. The tests pass. Can the coordinator deploy after merging?

## What this does not show

- How to start or configure the agents, or any prompts.
- What happens when the tester fails the work, or when tests fail before the merge.
- Tickets that need two owners in one folder.
- Whether this shape is faster or safer than another. There is no evidence for that here.

## Answers

1. One owner per file area (Rules). That folder belongs to Builder A.
2. The tester (Roles). An agent never marks its own work done (Rules).
3. The service costs money, and the human approves anything that spends (Human).
4. The human approves the spec (Human), and the planner changed it.
5. No. The human approves anything that deploys (Human).
