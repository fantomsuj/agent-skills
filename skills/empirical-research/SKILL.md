---
name: empirical-research
description: Research a new ask or idea against the project's principles and goals, then check it with real evidence before building it. Use when the user proposes a feature, tool, rewrite or approach, asks "should we", shares something another team did, or when a plan rests on an untested claim. Ends in one verdict. Not for clear bug fixes, small changes that are cheaper to make than to study, or general reading on a topic.
---

# Empirical research

Find out whether an idea is right for this project before paying for it. Reading tells you what might be true. A check tells you what is true here.

The name and one-line purpose come from [a post by Lauren Tan (@poteto)](https://x.com/poteto/status/2137630422595231887). Her skill file isn't public. These instructions are our own.

Read the project's principles and goals first (see `design-principles` and `project-goals`). If there are none, state the ones you are assuming, mark them as assumptions, and continue.

## 1. Turn the ask into a claim

Write what would be true if the idea is good: "Adding X moves [measure] from A to B without hurting [guardrail]." Then name the **riskiest assumption**, the one that sinks the idea if it is false.

Keep the user's underlying need separate from the solution they named. The need can be right when the solution is not.

## 2. Check what is already known

- **Principles:** does one rule it out, or favor another form of it?
- **Goals:** which measure should move, and what is it now?
- **The project:** was this built, tried or rejected before? Search the code, pull requests and notes.
- **Outside:** what happened when others did it? Prefer primary sources, and look for a failure as well as a success.

Stop here if this settles it. A clear conflict with a principle needs no experiment, but tell the user which principle it was, since they may want to change it.

## 3. Run the cheapest check that could prove it wrong

Take the first of these that can test the riskiest assumption:

1. Query data, logs or usage you already have.
2. Call the real API, file or page the idea depends on.
3. Measure the current system.
4. Build a throwaway version of the risky part only.
5. Compare old and new on the same saved cases.

Before running it, write down which result would mean yes and which would mean no. If every result would mean yes, choose another check.

Use real inputs, including awkward ones. Compare against doing nothing and against the simplest alternative. Keep trials away from production, and ask before a check that costs real money, contacts people or can't be undone.

## 4. Give one verdict

- **Build it:** the check passed. Say which measure to watch afterward.
- **Change it:** the need is real but another form is better. Say which form.
- **Drop it:** say what would have to change to look again.
- **User's call:** what remains is taste, risk or direction. Ask one question and recommend an answer.

"Needs more research" is not a verdict. If the check could not run, say what blocked it and give the best verdict the evidence allows, marked untested.

## 5. Report

Lead with the verdict, in this shape:

```markdown
**Change it.** Add search by meaning, but only as a fallback when word search finds nothing.
- **Tested:** both searches on the 40 saved questions
- **Found:** meaning alone 29 of 40, words alone 31, fallback 37
- **Decided by:** Search goal (36 of 40); P3, simplest thing that works
- **Not tested:** questions in Spanish
```

Mark each statement as measured here, reported by a source (with the link), or your guess. Include results that went against the idea.

Save the note where the project keeps decisions, or in `docs/research/` if it has no place, so a dropped idea isn't studied again from the start. If the result shows a principle or goal is wrong, propose the edit to the user.
