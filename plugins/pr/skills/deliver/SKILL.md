---
name: deliver
description: Takes a spec all the way to PRs that are ready to merge, by running the other skills in order. Asks about gaps in the spec, stops once for approval of a one-page plan, then builds, reviews, opens the PRs, gets CI green and handles review comments without stopping again unless something needs a decision. Keeps a status file, so it can resume after an interruption or in a new session. Use only when the user asks for the whole journey - "deliver this", "take this spec to PRs", "plan, build and ship this", "run the whole flow" - or asks to resume a delivery. For one step alone, use that step's skill. Never merges.
---

# Deliver a change

This skill only joins the others together. Each step's rules live in its own skill. Invoke that skill at each step instead of working from memory.

| Step | Skill | Ends when |
|---|---|---|
| 1. Plan | `write-plan` (runs `design-grill`) | **The user approves page one** |
| 2. Build | `build` | Every PR that can be built is built, and the checks pass |
| 3. Review | `review-change`, on the whole change. It decides how much review is needed | No defects are left, or its limit is reached |
| 4. Open | `prepare-pr` | The PRs are open |
| 5. Land | `land` | Each PR is ready to merge, or a limit is reached |
| 6. Report | below | The user knows what to merge, in what order |

## Where it stops

There are two planned stops, both in step 1: the questions about the spec, and approval of page one. A small change may have no questions, but it always has the approval.

Say what approval covers when you ask for it: creating branches, committing, pushing, opening the PRs, fixing CI, and replying to review comments for up to two rounds. It does not cover merging, deploying, changing live data or settings, or anything that page one does not mention.

After approval, stop only when:

- a step's skill says to ask: new surface, a changed agreement, a limit reached;
- the riskiest assumption turns out to be false;
- the next action would affect something outside the PRs.

Ask one question, with a recommendation, and carry on with any work that does not depend on it. Collect smaller questions for the final report.

A remark the user made about one task is not a standing rule for the next. Take the stops from this skill, the repo's guide and what the user has said about this change.

## The status file

Keep `status.md` beside the plan, and update it at the end of every step and every review round:

```
Goal: <one sentence>
Approved: <when, and any change the user asked for>
Step: <1 to 6, and in progress or done>
Next: <the next action>
PRs:
- <n or branch> - <title> - <not built | built | reviewed | open | ready | merged | waiting for ...> - comment rounds <n of 2>
Open questions:
- <question> - <what is waiting on it>
```

Read it first when resuming, and after the conversation has been summarised. Then check it against git and the PRs themselves, because people push and merge in between. Where they differ, the real state wins. If the file does not show an approval, ask for one.

## Between the steps

- **Build to review**: give the reviewer who knows the intent page one and the "Built differently" list.
- **Review to open**: `prepare-pr` needs the review's report and the same list. It does not need to run the review again. If the review ends "not ready", do not open the PRs. Tell the user.
- **Open to land**: `land` starts straight away. It has its own limits. Do not call it again to get round them.
- **PRs waiting for a deploy**: finish the ones that are ready, and list the rest as waiting.

If the main branch moves a lot during the work, let `land` deal with it. Do not rebase at every step.

## Report

Lead with what the user has to do. Keep it to one screen, and leave out empty lines.

```
<goal> - <ready to merge | needs you | stopped at step n, because ...>

Merge, in this order:
1. <PR link> - <title> - <what happens on merge>
Needs you:
- <question> Recommended: <answer>, because <reason>
Different from the plan:
- <item> - <why>
Found, not fixed:
- <fault that was there before, or a leftover for later> - <where>
Not proven:
- <claim> - <what would settle it>
After merging:
- <what to check, and when>
Waiting:
- <PR> - <what for>
```

When the user says something has merged, update the status, carry on with whatever was waiting for it, and record its ship metrics if the repo uses them.
