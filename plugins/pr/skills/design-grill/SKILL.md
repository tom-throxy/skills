---
name: design-grill
description: Finds the gaps in a spec or design before a plan is written, and asks only about those. Reads the code first, then questions the design issues the user overlooked, how the change interacts with existing data and system performance, and any infrastructure it needs. Asks four questions or fewer in most cases, and none when the spec already covers it. Each question has a recommended answer, a reason and the pattern at stake. Use it when the user has a spec or a described change and asks "what have I missed", "grill me on this", "poke holes in this design", or wants a design checked before building. The write-plan skill runs it as its second step, so do not run both.
---

# Design grill

The user has already thought about this change. They have usually talked it through and written down what they want. This skill finds what that thinking missed. It does not walk them through the whole design again.

A question earns its place only if all three hold:

1. The spec, the conversation and the code do not answer it.
2. Its answer would change what gets built.
3. A wrong guess would be expensive to undo, or the user could plausibly disagree with your default.

Anything else gets a sensible default, listed as an assumption.

## 1. Read before asking

- **The spec and the conversation.** List what the user has already decided. Do not reopen a decision unless the code contradicts it. If it does, show the contradiction.
- **The code the change touches.** Follow the real path from entry point to storage. Check the spec's claims about how things work today, because a wrong belief about the current system is the most valuable thing you can find.
- **Data and load.** Read the schemas, the row counts or volumes if they are recorded anywhere, the hot paths, and what else reads or writes the same data. Take these from schemas, docs and dashboards. Do not query a live database without permission.
- **Standards.** Read the repo's agent guide, decision records, contributing docs and lint rules.

For a change confined to one component, with nothing hard to undo, stop reading here. Otherwise read `../../references/design-lens.md`, and only those packs in `../../references/domains/` that the change touches: `api.md`, `data.md`, `infra.md`, `async.md`. Use them to notice gaps, not as a list of questions to ask.

If there is no spec and the goal itself is unclear, ask what should be different for whom once this ships, and stop there until it is answered.

## 2. Look in these places

- **Overlooked design issues**: a user, flow or failure case the spec does not mention; two parts of the spec that conflict; a simpler route through code that already exists.
- **Data**: a new or changed shape, existing rows that do not fit it, a second writer, a reader whose meaning changes, growth without a bound.
- **Performance and cost**: work added to a hot path, a query that grows with the data, a price per call.
- **Infrastructure**: anything new to run, a deploy order, a permission, a secret, a limit.
- **Limits, if the spec leaves them out**: the deadline, and how much new surface (tables, settings, routes, services) is acceptable. These are the most common cause of an overbuilt plan. Ask only when the likely designs differ by it.

## 3. Cut hard

Rank by the cost of guessing wrong. A one-way door (a schema, a public contract, a vendor, an infrastructure choice) outranks anything a later PR can undo.

- Keep at most four questions. If more than four truly qualify, ask the top four and say that the design is not ready to plan.
- Cut generic questions. "Have you considered scale?" is not a question. "Accounts have under 50 seats today. Will any reach thousands within a year? That decides whether the seat check can scan" is one.
- Asking nothing is a good result. Say what you checked, and carry on.

## 4. Ask once

Ask all the questions in one batch. If the agent has a question tool, use it. Each question carries:

- **What you found**, with a `file:line` when it comes from the code.
- **The question.**
- **Your recommended answer**, first, with a reason in one sentence.
- **The pattern at stake**, when one truly fits, in a few words. For example: "This is a **dual write**: if the publish fails after the commit, the event is lost silently."

Ask a second batch only if an answer opened a new question that passes the same three tests. There is no third batch.

A better design that goes beyond the spec is **scope creep**. If it passes the three tests, ask about it; if not, list it as deferred. Give the cost of doing it now, the cost of deferring it, and what would make it due. The user chooses. Never fold it in yourself.

## 5. Hand over

Return these, for the plan to use:

- decisions the user made, marked `(user)`;
- defaults you chose, marked `(agent)`, each with the alternative you rejected;
- facts from the code that shaped the design, with `file:line`;
- deferred items, each with what would make it due.

If `write-plan` called this skill, continue with its next step. Otherwise put the list where the repo keeps design notes, or in the conversation if it has no such place. Decisions marked `(user)` are not reopened in review.
