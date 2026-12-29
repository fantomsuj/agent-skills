---
name: project-goals
description: Define how a project and each of its subsystems measure success, with a baseline, a target and a limit on what may get worse. Use when starting a project, when asked what to work on next or whether something worked, when "better" has no number, or when a subsystem has no owner for its quality. Not for task lists, roadmaps or status reports.
---

# Project goals

Goals say how the user would know the project is working. Without them an agent can finish every task and still not help.

The name and one-line purpose come from [a post by Lauren Tan (@poteto)](https://x.com/poteto/status/2137630422595231887). Her skill file isn't public. These instructions are our own.

Works with `design-principles` (how to decide) and `empirical-research` (testing new ideas against both).

## Where they live

Use the project's existing file for goals if it has one. Otherwise use `GOALS.md` at the repo root, linked from `AGENTS.md` or `CLAUDE.md`. Keep one copy.

## Write them

1. **Start with the person.** Write one sentence on who the project is for and what changes for them when it works. Get the user's agreement on it before choosing numbers.
2. **Pick one to three measures for the whole project** that would move if that sentence came true.
3. **List the subsystems** from the code as it runs, not the folder names. Give each one or two measures, and say which project measure it supports. A subsystem that supports none is a question for the user.
4. **Measure the baseline now.** Run the command and record the number, the date and the commit. If it can't be measured yet, write "not measured" and what it would take. Never estimate a baseline.
5. **Set a target and a guardrail.** The guardrail is what must not get worse while chasing the target.
6. **Ask how each measure could improve while the person is worse off.** If that is easy, change the measure or add a guardrail.
7. **Show the user the draft.** Targets are their call.

Each entry:

```markdown
### Search (supports: students find a class that fits)
- **Measure:** right course in the top 3, on the 40 saved questions
- **How:** `npm run eval:search`
- **Now:** 31 of 40 (2026-03-02, a1b2c3d)
- **Target:** 36 of 40
- **Guardrail:** median response stays under 800 ms
```

Shipped features, merged pull requests and lines of code are work, not success.

## Use them

- **Before work:** name the measure it should move. If there is none, say so. Fixing a bug or meeting a legal need can be reason enough.
- **After work:** run the measure again the same way, and report before, after and the guardrail. "No change" is a result. If you did not measure, say that.
- **Choosing what is next:** compare the gap to target, how much the project measure depends on it, and the cost. Recommend one.

A small change in a noisy measure may be nothing. Repeat the run before claiming it.

## Keep them true

- Measure again when the baseline is older than the last big change to that subsystem.
- When a target is met, ask the user whether to raise it or only guard it.
- When a guardrail can run in CI, put it there.
- When a measure improves but the user says the product did not, the measure is wrong. Propose a new one.
- Only the user approves a change to a goal or target. Agents may update the measured numbers.
