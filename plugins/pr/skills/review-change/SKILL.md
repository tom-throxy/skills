---
name: review-change
description: Reviews a finished change for correctness, security, design and scope before it ships, then fixes the real defects. Reviewers blind to the intent check correctness, design and, when it matters, security. Another knows the spec and plan, and looks for missing work, extra scope, changed behaviour and crud. Every finding is checked against the code. Defects get the smallest fix, and anything that would add scope goes to the user. Use after building a change and before opening a PR, and whenever the user asks to review, audit or sanity-check a diff, branch or PR, or asks "is this the right approach", "what will this break" or "did we overbuild this". On someone else's PR it reports only.
---

# Review a change

Reviews fail in two ways. They miss the bug, because the reviewer knew what the code was meant to do and read it that way. Or they make the change bigger, because every finding turns into more code. This skill uses blind reviewers for the first problem and one informed reviewer for the second.

## 1. Set up

- **The change**: the base, the diff, and uncommitted work that belongs to it. For a stack, review the whole stack once and note which PR each finding belongs to.
- **The intent**: the plan's page one if there is one, otherwise the spec or the user's own words. If there is neither, say so, and use the PR description.
- **The checks**: run the repo's own type, lint and test commands first, unless they have already passed on this exact code. Do not spend a reviewer on something a tool finds.
- **Whose change it is**: on the user's own work, fix what this review finds. On someone else's, or when the user asks only for a review, report and change nothing. Never post to a PR unless asked.

**How much review.** Docs, copy, a dependency bump, a test-only change, or a small fix inside one function that touches no data, money, security or shared contract: read the diff yourself against the informed brief below, and say that no reviewers ran. For anything else, use the three reviewers below, and add the security reviewer when the change touches untrusted input, access checks, secrets, money or personal data.

## 2. Run the reviewers at once

Read the diff yourself first, so you can judge what comes back. Then start the reviewers together, as fresh subagents. None sees another's findings. Give each one the repo path and the exact diff command, not a summary of the change. Add these limits to every brief:

```
Read-only: no edits, commits, pushes or comments. Do not query any live system or start other agents. Public docs and library source are fine to read: cite them. You may run single tests, but leave no files behind.
Read the whole diff, then the changed files, their callers and what they call. Trace each finding in the code before you report it, and give the input or sequence that triggers it.
For each finding: file:line, what happens and to whom, the evidence, the smallest fix, and whether this diff introduced it or it was already there. If you could not verify it, say so.
"Harmless" and "nothing depends on this" are findings too. Say what you opened to reach them, or list them as not checked.
Stay on your own brief: other reviewers cover the rest. An empty list is a good answer. Skip style and naming, and do not list things you found sound unless the brief asks for them. End with what you did not check.
```

Add this to every blind brief:

```
You have not been told what this change is for. Do not look for it: do not read plan folders, tickets, PR descriptions, commit messages, commit history or agent memory. Judge what the code does.
```

**Blind: correctness**

```
Find what is wrong.
- For each changed function, the inputs and sequences that break it: empty, missing, duplicate, concurrent, out of order, partly failed, retried, cancelled, at start-up and at shutdown.
- For everything removed, replaced or made faster, list what it did, including by accident: a delay, an order, a lock, a retry, a side effect, a connection kept open. For each one, name every piece of work that ran before, during or after it, and open that code. Does it still finish, in the right order, now? A call that is awaited may return before its work is done, so read what it waits for.
- Old and new versions running at the same time, and data already stored in the old shape.
- Tests: do they fail if the change is wrong? Was any check weakened or deleted?
Report the list from the second point in full, with what you concluded for each item and the file:line that shows it.
```

**Blind: security** (when it applies)

```
Find what an attacker or a careless caller could do.
- Who can reach this, what is checked, and where? Was a removed line the only check on something that remains?
- What untrusted input reaches, and what it can cause.
- What gets logged, stored or exposed, and to whom.
- Defaults: what happens when a secret, flag or permission is missing?
```

**Blind: design**

The lens and the packs are in `../../references/`, relative to this file. Give the reviewer their full paths.

```
Read <path to references/design-lens.md> and these packs: <only those in references/domains/ that the diff touches>.
Judge how this is built.
- In one sentence, what does this change appear to be for?
- Brittleness: what does it assume about callers, data, timing, other services or the environment? How does each assumption break, and would anyone notice?
- Speed: what work was added to a hot path? What grows with data or traffic?
- Cost: what does it add to run, store, call or watch?
- Operating it: with only an id and a time, could someone find out what happened and why? How is it undone?
- Which choices are hard to reverse, and does each look deliberate?
```

**Informed: intent, scope and crud**

```
Here is what the user asked for and agreed: <spec, page one of the plan, decisions marked (user)>. Do not reopen those decisions.
- Missing: what was agreed and is not built?
- Extra: what is built and was not agreed? Include settings, options, guards, helpers, fallbacks and unrelated edits.
- Changed: which existing behaviour now differs in a way the user was not told?
- Crud: take each main path the change touches. List its steps, layers and special cases before and after. If it got longer, is each addition needed, or could existing code be changed, shortened or deleted instead? Name the shorter version.
- Leftovers: code, settings, tests and docs that this change made dead or untrue.
- Tests that prove nothing, or that only repeat the implementation.
- Evidence: which claims about the change have not been shown? Would a simulation or replay available in this repo settle any of them?
```

## 3. Check every finding

A reviewer's report is a lead, not a fact. Open the code and confirm each one. If two reviewers found the same thing, merge them. When several reviewers saw the same thing and called it harmless, check it yourself: they may share one unproven assumption. Then sort:

| Kind | What it is | What to do |
|---|---|---|
| **Defect** | The change is wrong, unsafe or breaks something | Fix it |
| **Cut** | Something added that nobody agreed to and the change works without | Remove it |
| **Adds scope** | A new guard, abstraction, setting or file, or a different design | Ask the user, with the cost now and the cost of leaving it |
| **Later** | A leftover this change causes but the user put out of scope, or a good idea that can wait | List it with what makes it due |
| **Already there** | A fault this change did not cause | List it. Do not fix it here |
| **Declined** | Wrong, or not worth it | List it with the reason |

If a defect can only be fixed by changing an agreed decision, ask. Before a cut, check why the code is there: another reviewer may have found the reason.

Compare the design reviewer's one-sentence purpose with the real one. A mismatch means the change drifted, or the code hides what it is for.

## 4. Fix without adding crud

- Make the smallest fix at the place that causes the fault, not a guard around the symptom.
- A fix for wrong behaviour comes with a test. Show that the test fails without the fix.
- Put each fix in the PR it belongs to, as a new commit.
- Read the whole diff again afterwards. If the fixes left the path longer or harder to follow, look for the change that makes them unnecessary.
- Run the repo's checks again.

If a fix changed behaviour, send only that fix back to the reviewer that found the problem. Two rounds is the limit. If the second still finds defects, stop and tell the user: the design is probably wrong, not the patch.

## 5. Report

Lead with whether it is safe to ship. Use "needs you" only when an open question should hold the merge. In a report-only review, put defects under "Found" in place of "Fixed" and "Cut". Leave out empty sections, and always say what was declined.

```
Review: <safe to ship | needs you | not ready>. <n> fixed, <n> cut, <n> need you

Found:
- <defect, for whom> - <smallest fix>
Fixed:
- <what went wrong, for whom> -> <fix> (<test that proves it>)
Cut:
- <what> - <why it was not needed>
Needs you:
- <question> Recommended: <answer>, because <reason>. Leaving it costs <cost>.
Paths:
- <main path>: <n> steps before, <n> after - <why, if it grew>
Purpose: <only if what the code appears to do differs from what was asked>
Later:
- <item> - <what makes it due>
Already there, not fixed:
- <fault> - <where>
Declined:
- <finding> - <reason>
Not proven:
- <claim> - <what would settle it>
```

When `prepare-pr` follows, it uses this report: agent decisions go to "Assumptions & decisions", open questions to "Needs you", and "Later" to "Follow-ups".
