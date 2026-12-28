# EXAMPLE.md: review gate

This case is invented. It describes no real team, person, customer or result.

It walks one pull request through the `TEAM.md` in this folder. Each step names the line it follows. Anything the file does not say is marked *added for this case*.

## The task as it arrives

A pull request comes in on a small web app: "Add a password-reset link. A user enters their email address, gets a link, and sets a new password." The change was written by a builder agent session. It touches the reset form, a new endpoint and the help page.

## The TEAM.md, filled in for this case

- **Job:** review this pull request before the human merges it.
- **Coordinator:** one agent session. Reads the change, picks the review depth and assigns the specialists.
- **Specialist reviewers:** quality, security and docs, one session each. Read-only. The coordinator leaves out performance for this change.
- **Judge:** one agent session that reads all draft findings.
- **Fixer:** one agent session that applies the findings the judge keeps.
- **Human:** the repository owner. Makes the merge decision and keeps design questions.
- **Rules:** no reviewer is the session or model that wrote the change; reviewers report and do not edit; the judge decides what gets posted. *Added for this case:* the judge and the fixer are not that session either.
- **Cadence:** this pull request, like every other.

## Walk-through

**Step 1. Coordinator reads the change.** *(Roles: coordinator)*
Receives: the pull request. Decides: a deep review, because the change touches sign-in. Assigns three specialists. Hands over this note:

> **Handoff: coordinator to specialist reviewers**
> Change: password-reset link (reset form, new endpoint, help page).
> Depth: deep. One concern each: quality, security, docs.
> Read-only: report findings; do not edit the branch.
> Each finding: file and line, what is wrong, why it matters, suggested fix.
> Return to: the judge, not to the author.
> Stop and say so if the change touches anything outside these three areas.
> *(The format of the note, what a finding must contain, the "return to" line and the last line are added for this case.)*

**Step 2. Specialist reviewers report.** *(Roles: specialist reviewers; Rules: reviewers report, they do not edit; the reviewer is never the writer's session or model)*
Each works in its own session, apart from the builder. The findings are shortened here: file, line and most suggested fixes are left out.

- Security: "The reset link never expires and can be used more than once. Anyone who finds an old email can reset the password." Suggested fix: expire the link after a short time and allow one use.
- Security: "Should we store the reset links themselves, or sign them and record only which ones have been used?"
- Security: "The endpoint returns a different message for unknown email addresses, so it tells a stranger which addresses have accounts."
- Quality: "Rename `tok` to `resetToken`."
- Docs: "The help page says 'reset' in one place and 'recover' in another."

Each hands its findings to the judge.

**Step 3. Judge filters.** *(Roles: judge; Rules: the judge decides which findings get posted)*
Receives: five draft findings. Keeps three: the link expiry, the unknown-address message, the help-page wording. Removes one: the rename, a style preference and not a defect. Takes the storage question out of the list, because design questions stay with the human (Human line). Posts the three findings on the pull request and the question to the human.

**Step 4. Rejection and repair.** *(Roles: fixer applies the surviving findings)*
*Added for this case:* the change is held until the expiry finding is fixed. The fixer receives the three posted findings. It makes the unknown-address message the same as the known one, uses "reset" throughout the help page, and makes the link expire.

**Step 5. The fixer stops for the human's decision.** *(Human: design and architecture questions stay with the human)*
In this design, both options keep a record of which links have been used. The fixer stops before implementing single use and clarifies the question the judge posted:
"Should we store the links in a table so support can cancel them, or sign them and store only a record of used links?"

**Step 6. Human decides.** *(Human)*
"Stored links. They let support cancel a link."

**Step 7. The fixer finishes and the fix is read again.** *(Roles: fixer)*
The fixer adds the table and makes each link work once. *Added for this case:* the security reviewer reads the fix, read-only, and reports "resolved"; the judge posts that result.

**Step 8. Merge decision.** *(Human: makes the merge decision)*
The human reads the posted findings, the fix and the second reading, then merges.

**Step 9. Closing record.** *(Added for this case)*

> **Record: password-reset pull request**
> Depth: deep. Reviewers: quality, security, docs.
> Findings posted: 3 (link expiry, unknown-address message, wording). Removed by the judge: 1 (rename). Passed to the human: 1 (link storage).
> Held because the link never expired. Repaired by the fixer; second reading: resolved.
> Human decision: stored reset links (design question).
> Merged by: the human.

## Questions for the reader

1. Why does the security reviewer not fix the expiry bug itself?
2. Why did the judge drop the rename finding?
3. Why did the fixer stop at step 5 instead of picking a storage method?
4. Could the builder session that wrote the change also act as the judge?
5. Who could have merged the pull request if the human were away?

## What this does not show

- How to set up agent sessions, tools or prompts. The file is about the shape only.
- How the coordinator decides review depth for other kinds of changes.
- What happens when reviewers disagree with each other or with the judge.
- Whether this shape catches more or fewer problems than another one. There is no evidence for that here.

## Answers

1. Reviewers report; they do not edit (Rules). Fixing is the fixer's job.
2. The judge removes anything noisy, wrong or not actionable (Roles). Here it counts a naming preference as noise.
3. Design and architecture questions stay with the human (Human).
4. The `TEAM.md` rules it out for reviewers only. This case rules it out for the judge as well (added for this case).
5. No one. The human makes the merge decision, so the pull request waits.
