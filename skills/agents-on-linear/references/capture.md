# Turn a conversation into issues, plans and decisions

Read this when the person thinks out loud, asks you to plan, or decides something that other agents need to know. You don't claim anything for this. You're writing down, not building.

## Where each thing goes

| What you have | Where it goes |
|---|---|
| Something to do | An issue in **Backlog** |
| A goal that takes several issues | One **plan** issue, with the tasks as sub-issues |
| A choice the person made | A `[decision]` comment on the issue it affects, or on the plan if it affects several |
| Background for one task | That issue's description |
| A "maybe" or a thought that isn't a task yet | The plan's "Open" list, or nowhere. Not every thought is an issue |

**New issues start in Backlog. The person moves them to Todo,** or tells you which ones are ready. That way agents never make work for each other that nobody asked for.

Write each task in the format in [lead.md](lead.md), and set Backlog yourself, because the "Agent task" template starts in Todo. If you don't know something, such as the repo, write "Not known yet" and tell the person. If they named a tool for it, add "**For:** Codex". Assigning the issue to that tool would start it.

Before you create one, search the team for the same thing and add to it if it's there. Create issues when the person asks you to capture or plan. Otherwise offer first, with the titles. The exception is one Backlog issue for a problem that you notice while you work on something else.

## A plan

Keep it to one screen. The title says the result, not the activity.

```markdown
**Goal:** what is true when this is done, and for whom
**Why now:** the person's own words, in quotes, if they said
**Not doing:** what was ruled out
**Order:** the sub-issues, and which one waits for which
**Open:** questions that nobody has answered
```

Use "Blocked by" for the order as well, because agents read that and not the prose. An agent that takes a sub-issue reads the plan and its decisions first.

## A decision

```markdown
[decision] <your name>: <what was chosen>
Decided by: <the person, with their words in quotes, or "my suggestion, not confirmed">
Instead of: <what else was possible>
Because: <the reason that would change the choice if it stopped being true>
```

- **Never turn a thought into a decision.** "Maybe we should use Postgres" goes under Open.
- **A new decision replaces an old one out loud.** Say which one it replaces. Don't edit the old comment.
- **Copy a decision that shaped the code** into the pull request description. The code outlives the issue.

## Before you save

- Would an agent that never saw this chat know what to do?
- Is it the person's meaning, or did you add to it? Mark what you added.
- Leave out private details, other people's messages and anything secret. Tell the person what you left out, not Linear.

Then tell the person what you made, as a short list of titles with links, and which ones need them.

---

Written for this skill. It isn't from vercel/board.
