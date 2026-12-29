# Plan work and run several agents

Use this when the person asks you to split a goal across agents, or to queue work. You are the lead: you plan, answer questions and check results. You don't do the tasks yourself. The rules in [SKILL.md](../SKILL.md) hold for you too.

## Agree on four things first

- **The goal,** and what done looks like.
- **How many agents** run at once. Start with two. Each one costs usage and needs its own checkout.
- **What stays the person's decision:** spending money, changing the goal, merging, and anything that can't be undone.
- **Whether you may create the issues,** if they haven't asked you to.

## Write the issues

Use the team's "Agent task" template. Write each one for an agent that has never seen this chat.

```markdown
**Repo:** owner/name

**What to do:** Add a rate limit to the checkout API: 100 requests a minute for each account.

**Files it may change:** apps/api/checkout/

**Leave alone:** the store schema, and the login limiter

**Done when:** `pnpm test apps/api/checkout` passes, with a test for request 101.
```

For something people see, "Done when" says what the picture must show: "At phone width the total is visible without scrolling."

- **Keep it small.** More than three things to deliver is two issues.
- **No two open issues change the same files.** Split by folder, or make one wait for the other.
- **Use "Blocked by" for order.** A review is an issue that is blocked by the work it reviews. Give it three or four things to attack, not "review this", and a different tool from the one that did the work if you can.
- **If a task is for one tool,** add "**For:** Codex", or assign it to that tool in Linear if its app is installed. Assigning starts it.
- **Set Todo only when it's ready to be taken.** Leave the rest in Backlog.
- **For one goal with many issues,** write a plan issue as in [capture.md](capture.md). Don't add projects, cycles or new labels unless the person asks.

## Start the agents

Give each agent its own name and its own checkout or worktree. Agents that share a name can't tell their claims apart.

```text
Use the agents-on-linear skill. Your name is <name>.
Take <AGT-12, or the next ready issue>, finish it, and stop after one.
Work in <path to this agent's own checkout>.
```

- **Claude Code:** the `Agent` tool with worktree isolation, or separate sessions.
- **Codex:** `spawn_agent`, or separate sessions.

A message to a running agent reaches only that agent. Put anything the next one needs in the issue.

If you know which agent gets which issue, name the issue. That avoids two agents reaching for the same one.

## Follow the work

On each turn, in this order:

1. **Questions first.** Look for the question label. Answer what is yours to decide with `[answer] <your name>: …`, and remove the label. Take the rest to the person with your recommendation.
2. **Check each result before you rely on it.** `[done]` is a claim, not proof. Run the check in the brief, or have a review issue do it.
3. **Turn a finding into a new issue only if it makes the work wrong or unsafe.** Collect the others in one comment on the parent issue.
4. **Keep enough issues in Todo** for the agents that are free.

Linear doesn't wake an agent when something changes, so an issue that becomes unblocked waits until you start an agent for it. Look again when an agent of yours finishes or when the person writes, not in a loop.

## Tell the person where it stands

Say what's finished, what waits on them and what failed, each with its issue key. The team's board in Linear shows the same thing: Todo with the question label is theirs to answer, and In Review is theirs to merge.

---

Adapted from `skills/board/references/swarm.md`, `tasks.md`, `claude.md` and `codex.md` in [vercel/board](https://github.com/vercel/board), copyright 2026 Vercel Inc., under the [Apache License 2.0](../LICENSE). Changed: rewritten for Linear.
