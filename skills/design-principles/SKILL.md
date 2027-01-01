---
name: design-principles
description: Write, apply and test the durable principles a project uses to make decisions, so agents can decide without asking each time. Use when starting a project, when a choice has two reasonable answers, when the same kind of decision keeps coming back, or when the user corrects a judgment call. Covers product, architecture and taste, not only visual design. Not for coding style or steps a linter or test can enforce.
---

# Design principles

A principle is a rule that picks a side when two good things conflict. It lets an agent make the call the user would have made.

The name and one-line purpose come from [a post by Lauren Tan (@poteto)](https://x.com/poteto/status/2137630422595231887). Her skill file isn't public. These instructions are our own.

Works with `project-goals` (what success is) and `empirical-research` (testing new ideas against both).

## Where they live

Use the project's existing file for principles if it has one. Otherwise use `PRINCIPLES.md` at the repo root, linked from `AGENTS.md` or `CLAUDE.md`. Keep one copy.

## Write them

1. **Collect real decisions.** Read closed and rejected pull requests, review comments, reverts, docs and the user's corrections. Decisions the user made against the obvious option teach the most.
2. **Find the rule behind each.** Group decisions that share a reason. Something decided once is an example, not yet a principle.
3. **Draft 3 to 7**, most important first. When two conflict, the higher one wins.
4. **Try to break each one.** Name a reasonable proposal it would reject. If you can't, it decides nothing: sharpen it or drop it.
5. **Show the user the draft** with its evidence, and ask about the choices the evidence left open. A principle is a proposal until the user agrees to it.

Each entry:

```markdown
## P2. A missing answer beats a wrong one
When we can't confirm a fact, say so and link the source. Don't fill the gap.
- **Gives up:** answers that look complete.
- **Rejects:** estimating a seat count when the live lookup fails.
- **From:** PR 41, PR 88
```

"Care about quality" fails step 4. "Always run the tests" is a check, so put it in CI.

## Apply them

1. Read the file before listing options.
2. Name the one or two principles that bear on the choice, and what each one picks.
3. If they settle a choice that can be undone, decide, carry on, and report it in one line: "Showed no seat count when the lookup failed (P2)."
4. If they don't settle it, take the option that is easiest to undo and report the gap. Ask first when the choice can't be undone or would change the project's direction.

Cite a principle only if it changed or settled the choice. Don't pick first and look for a principle afterward.

## Test them

Principles earn trust by predicting the user's decisions.

1. Take about 10 past decisions that were not used to write the principles.
2. Give a fresh agent the principles and each situation, without the outcome.
3. Compare its choices with what the user chose.

Each miss is an unclear principle, a missing one, or a decision the user would now make differently. Ask which. Report the score as a count, such as "8 of 10". Until agents match the user reliably on a kind of decision, keep the user in the loop for that kind.

## Keep them true

- When the user overrides a decision, propose the edit that would have produced the right one.
- Rewrite or remove a principle before adding another beside it.
- When a principle can become a type, test or lint rule, make it one and delete the prose.
- Only the user approves a change to a principle.
