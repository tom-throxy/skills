---
name: write-plan
description: Turns a spec into a plan the user can approve in two minutes, for a change of any size. Reads the code, asks only about gaps in the spec, then writes a one-page plan with implementer detail below it. The page covers what changes, new surface, the PRs, decisions made without the user, success metrics, how to debug it and how to undo it. Adds shadow modes, flags and backfills only when they protect against a named failure. Two reviewers check it before the user sees it: one blind to the intent, for technical faults, and one that knows it, for fit and scope. Use whenever the user asks to plan a change, hands over a spec, or says "write a plan for", "how should we build this" or "plan this". Stops for approval and writes no code.
---

# Write a plan

A plan has two readers. The user needs one page they will really read, so nothing surprises them at the PR. The implementer needs enough detail to build it in a fresh session. Write for both, separately.

The size of the plan follows the change. A one-file change gets about ten lines on page one and five below it: the goal, what changes, new surface, any decision the user might dispute, how you will know, and how to undo it. Fold the rest into those lines or leave it out. Never pad a section to fill the template.

## 1. Start from the spec

The spec is whatever the user wrote or said: a document, a ticket or a long message. Restate the goal in one sentence. List the limits it sets, such as a deadline, what must not change, and how much new surface is acceptable. Keep the user's own words where you can, and never present a limit you inferred as theirs. If the code shows the spec is wrong about how things work today, say so on page one.

If the `ship-metrics` skill is on for this repo, check its open metrics for overlap (its step 1).

## 2. Find the gaps

Run the `design-grill` skill. It reads the code, asks about what the spec missed, and returns the decisions, defaults and facts this plan is built on. It may ask nothing.

## 3. Design the smallest change that meets the spec

- **Trace the path as it is today**, from entry point to result. Then write the path after the change. If the new path has more steps, layers or special cases, say why each one is needed. Prefer changing or deleting what is there over wrapping it.
- **List what the change makes dead** and remove it in the plan.
- **Leave out what the spec did not ask for.** A good idea goes under "Left out", not into the work.

- **Argue against your own design.** Take the strongest different approach and make its best case. If it wins, switch. If it loses, record it as the rejected alternative on page one.
- **Find the assumption most likely to sink the plan.** If reading the code cannot settle it, put the cheapest test of it first, before the work that depends on it.

### Safety, only where it pays

Start from "revert the PR". Add more only when a revert would not be enough, and name the failure the mechanism protects against.

| Mechanism | Add it when |
|---|---|
| Off-switch or flag | The change can hurt users faster than a revert can deploy, or must be turned on separately from the deploy to be measured |
| Shadow run | A wrong result would be costly, and tests cannot show the new path agrees with the old one on real input |
| Expand, then contract | Old and new versions run at the same time, or a stored shape or shared contract changes |
| Backfill | Existing data must be right in the new shape for the feature to work |
| Staged rollout | The risk grows with traffic, and a small share would reveal it |

Each one is code to build, watch and later remove, so the plan says when it is removed. If the limits do not leave time for one that is needed, raise that with the user. Do not drop it quietly.

For anything a revert does not undo (data already written, messages sent, a dropped column), write the actual recovery steps.

### Knowing whether it worked

Decide this before any code is written, and ship what it needs in the first PR that changes behaviour.

- **Success and failure**: one to three metrics, each with a baseline, an expected size, and when to read it. Use `ship-metrics` step 2 if it is available. If there is no runtime effect, or none worth measuring, say so in one line.
- **Debugging**: take the most likely complaint ("this order was charged twice at 14:05"). Could someone who has only an id and a time find out what the system decided, from which inputs, and why? List the log fields or columns that are missing, and add them to the plan. Anything known only at the moment of the decision is lost unless it is recorded then. Never log secrets, or personal data the repo's rules exclude.

### What tests will not prove

Name any claim the tests cannot settle, such as behaviour under real load, real user input or real timing. Say what would settle it (a simulation, a replay of recorded traffic, a load test) and whether that exists here. If it does not, say what the plan relies on instead.

## 4. Split into PRs

One PR is the default. Split only when a piece can be reviewed and merged alone and makes the rest easier to review: a schema change, a refactor the feature needs, a separate service. Each PR must leave the main branch working. Most changes need one to three. A rule the repo or the user has about PR size or scope wins over this.

With more than one PR, work out the order before writing the detail:

- **What each PR needs first**, and why: code it calls, a schema it reads, a deploy that must have finished. "Merged" and "deployed" are different conditions, so say which. PRs that need nothing from each other can be built side by side.
- **The state after each merge.** The system must work if the work stops there, with old and new versions running together during the deploy.
- **Earliest proof first.** Put the PR that tests the riskiest assumption, or gives the user something to see, as early as its needs allow.
- **No cycles and no hidden needs.** If two PRs need each other, they are one PR, or the split is in the wrong place.

## 5. Write the file

Use the repo's place for plans, and the one for working drafts if it has several. If it has none, use `.plans/<short-slug>/plan.md`. Do not commit it unless the repo tracks its plans.

Page one fits on one screen: about 10 lines for a one-file change, and 60 at most. Leave out any line or heading with nothing to say, except "New surface" and "If it goes wrong".

```markdown
# <What this does, in plain words>

**Goal:** <one sentence, in the user's words>
**Limits:** <only those the spec sets: deadline, what must not change, new surface allowed>
**Spec check:** <what the spec says about today that the code contradicts>

## What changes
- <who sees what behave differently: today, then after>
- On deploy: <restarts, ordering, or a step someone must do by hand>

## New surface
- <each new table, column, setting, route, job, service, dependency or alert; or "None">
- Removed: <what goes away>

## PRs
1. <title> - <what a reviewer checks> - <rough size> - <needs PR n merged or deployed, or "needs nothing">

## Decisions I made without you
- <decision> - instead of <alternative>, because <reason>

## How we will know
- <metric, baseline, expected size, when to read it>
- To debug it: <what is recorded, and where to look>

## If it goes wrong
- <how to undo it, and what a revert does not undo>
- <each safety mechanism: the failure it protects against, and when it is removed>

## Not proven by tests
- <claim> - <what would settle it> - <what we rely on instead>

## Left out
- <item> - <why, and what would make it due>

## Added by review
- <item> - <reason>. Not in the plan until you say so.

**Checked:** <questions asked, or what was checked if none were needed; reviewed or not, and why>

---

# Implementer detail
```

Below the line, start with the decisions marked `(user)`, the facts from the code with `file:line`, and the path as it is today and after the change. Then, for each PR, give whichever of these apply:
- the files to change;
- the signatures and data shapes that matter;
- how each failure is handled;
- the edge cases, with the expected behaviour;
- the tests, and what each one proves;
- the command that shows it is done.

If there is more than one PR, give the state of the system after each one merges, and end with the check that proves the whole thing works once they are all in.

Do not write the code itself.

## 6. Check it

First, check it yourself. Go back over the spec, the conversation and any mockups. Everything asked for is in the plan or under "Left out". Everything in the plan traces back to the spec, a decision or a named failure.

Then use two review subagents, at the same time, if the plan has more than one PR, contains a one-way door (stored data, a public contract, infrastructure), or touches money, security or personal data. Skip them otherwise, and say that you did.

They look for different things. A reviewer told the intent tends to read the plan as achieving it, so it misses technical faults. A reviewer without it cannot say what is not needed. Neither sees the other's findings.

**Blind.** Paste in only the per-PR implementer detail, the PR order and the path to the repo. Leave out the spec, the goal, the reasons and the conversation.

```
Review this technical plan. You have not been told what it is for, and you should not look for it: do not read plan folders, tickets, PR descriptions or commit messages. Judge it against the code. Make no edits, and do not query any live system.

1. Wrong: which claims about the current code are false? Which signatures, data shapes or callers do not match?
2. Breaks: what fails, and for whom? Consider existing data that does not fit, concurrent use, partial failure, retries, load and security.
3. Order: does each PR have what it needs from the ones before it? Does the system work after each merge, with old and new versions running together? Is any need missing, circular or unnecessary?
4. Brittle or costly: what adds work to a hot path, grows without a bound, or depends on something that is likely to change?
5. Purpose: in one sentence, what does this plan appear to be for?

For each finding give the evidence (file:line), the consequence and the change to make. Mark it FIX or ADD. An empty list is a good answer.
```

**Informed.** Give it the spec, the limits, the decisions marked `(user)`, the path to the whole plan and the path to the repo.

```
Review whether this plan matches what the user asked for. Do not reopen decisions marked (user). Read the code where you need it. Make no edits, and do not query any live system.

1. Missing: what does the spec ask for that the plan does not do?
2. Extra: what is in the plan that the spec, a decision or a named failure does not call for? What could be dropped while still meeting the spec and staying inside the limits? For each safety mechanism, would reverting the PR be enough?
3. Changed: does any existing behaviour change in a way the user was not told about on page one?
4. Crud: does the plan add steps, layers or special cases to a path that could be changed or shortened instead?
5. Page one: would the user be surprised by anything in the detail that page one does not say?

For each finding give the evidence, the consequence and the change to make. Mark it CUT, FIX or ADD. An empty list is a good answer.
```

Compare the blind reviewer's one-sentence purpose with the goal. If they differ, the plan has drifted or is unclear, so find out which.

Check each finding against the code before using it, then:
- **CUT**: apply it, and list the item under "Left out". If it removes something the user asked for, or the other reviewer found a reason to keep it, put it to them instead.
- **FIX**: correct the plan.
- **ADD**: if the spec or a passing build already needs it (a missed caller, a config entry, a stale doc), put it in the plan. If it is new surface or a new step (a PR, migration, setting, gate or rollout stage), list it under "Added by review" for the user to decide.

If the plan changes enough to need a second look, send it back to the same reviewers. Two rounds is the limit.

## 7. Present page one and stop

Show page one in full, not a summary of it, followed by the path to the file. Then ask for approval. Write no code until the user gives it.

When the user changes something, update both parts of the file and show only what changed. After approval, page one is the agreement, and the `build` skill carries it out. Anything built that is not on it gets reported, and new surface that is not on it gets asked about first.
