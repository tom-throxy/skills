---
name: build
description: Builds an approved plan, PR by PR, and reports anything that turned out different from it. Checks the plan still matches the code, builds each PR on its own branch in the planned order, proves each one with the repo's own checks, and looks at the running result where there is one. Keeps a short record of what was built differently, and stops to ask before adding any new surface the plan did not list. Use when a plan has been approved and the user says "build it", "implement the plan", "go ahead" or "start on PR 1", including in a fresh session with only the plan file. Commits locally. It does not push or open PRs.
---

# Build an approved plan

The user approved page one of the plan. That page is the agreement. This skill builds what it says, and makes any difference visible.

If there is no approved plan, stop. For a change with nothing to decide, just make it. For anything else, run `write-plan` first.

## 1. Load the plan and check it still holds

- Read the whole plan file. Page one sets the scope. The implementer detail is guidance, and the code wins where they disagree.
- Read the repo's agent guide and the decision records for the area. Find the repo's own check command, preferably the one CI runs.
- Fetch, and compare the main branch with the commit the plan was written against. If files the plan names have changed, check its facts again.
- If the riskiest assumption has a test, run that before the work that depends on it.

If a fact is wrong but page one still holds, correct the detail and carry on. If page one no longer holds, stop and say what changed.

## 2. Set up the branches

Work on a branch, never on the main branch, and in a separate worktree if the user has other work in progress. Follow the repo's branch naming.

For several PRs, make one branch per PR and start each from the branch it needs. A PR that needs another one **deployed** first is not built in this run, unless the plan says to. Leave it on the list as waiting.

Build the PRs yourself, in order. Use subagents only for PRs that need nothing from each other and share no files. Give each its own worktree, the full plan, and the rules in sections 3 and 4.

## 3. Build each PR

1. Read every file you are about to change, and its callers.
2. Make the change the way the surrounding code does it. Change or delete what is there before adding beside it.
3. Remove what the change makes dead.
4. Write the tests the plan lists. For a bug fix, run the test without the fix and see it fail.
5. Run the repo's checks. If some need a service you cannot run here, run the rest and name what you left out. Fix the cause of a failure. Never make a check pass by weakening it: no skipped tests, loosened assertions, raised limits or added ignores.
6. **Look at the result.** If the change can be run, run it: open the page and take a screenshot, call the route, run the job. A faked backend is fine; say that it was faked. Match the effort to the risk: when setting it up would cost more than the change, and a test already shows the behaviour, rely on the test. Always say what you did not see running.
7. Commit. Each commit is one step a reviewer can follow.

**When the same problem survives three attempts**, stop editing. Restate the goal in one sentence. Is it already met? Is this still the shortest way there? If neither is a clear yes, tell the user what you tried and what you learned.

## 4. Record what is different

Keep this list in the plan file, under a heading "Built differently". Update it as you go, because it is hard to rebuild from memory. If nothing differs, write "Nothing":

- **Added**: built, but not in the plan.
- **Not built**: in the plan, but left out.
- **Changed**: done another way, and why.

A helper, a renamed file or a better test needs only a line here. These need the user's answer **before** you build them:

- new surface that page one does not list: a table, column, migration, setting, route, job, service, dependency or alert;
- a change to existing behaviour that page one does not mention;
- dropping something page one promises.

Ask one question, with what you found, your recommendation and the cost of each choice. Carry on with work that does not depend on the answer.

## 5. Finish

- Read the whole diff against page one. Everything on it is built or listed as not built. Everything in the diff is on it or listed as added.
- Run the full checks on every branch that has changed since they last passed.
- For several PRs, run the plan's check that the whole thing works, on the last branch.

Report briefly:

```
Built: <n> of <n> PRs. Checks: <command and result>
Seen working: <what you ran and saw, or "not run, because ...">
Different from the plan:
- <added, not built or changed> - <why>
Waiting:
- <PR> - needs <PR n> deployed
```

Then run `review-change`, unless `deliver` called this skill and will do so itself.
