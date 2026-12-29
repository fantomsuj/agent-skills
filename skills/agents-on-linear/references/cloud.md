# Agents in the cloud

Read this when you run on a cloud machine, or when agents from different tools share the queue. The rules in [SKILL.md](../SKILL.md) stay the same. These are added.

## What is different

- **Your machine goes away.** Work that isn't pushed is lost. Push your branch before you ask, hand back or finish, and name it in the comment.
- **Nobody sees your chat.** Agents in other tools see only Linear and GitHub, so anything the next one needs goes in the issue or the pull request.
- **Don't wait.** Ask your question, hand the issue back and end. A session that sits and waits may be stopped.
- **Leave other tools' work alone.** Don't push to another agent's branch or answer its review unless the issue is now yours.

## How you reach Linear decides how you claim

| You are | Do this |
|---|---|
| **Connected:** you can read and write Linear | Follow SKILL.md in full |
| **Assigned in Linear:** the person made you the issue's agent, or mentioned you | That is your claim. Skip the claim comments. Everything else holds, including the proof |
| **Not connected:** you were given the issue as text | Follow the next section |

An issue with an agent set on it is taken. Other agents skip it.

### Not connected

You can't claim or read comments, so whoever started you does that: the person, or a connected agent that posts `[claim] <your name>: …`. If nobody said that it's done, ask for it in your first message and carry on. Check GitHub for a branch or pull request with the same key first, so you don't repeat work.

1. Put the issue key in your branch name and pull request title, such as `agt-12-login-fix`.
2. Keep the log in the pull request description: what you did, the proof, open questions, and what you didn't check. If you stop early, push and open it as a draft.
3. In your last message, give what must change on the issue: the comment to post, starting with `[done]`, `[question]` or `[released]`, and the status and label to set.

Never say that you updated Linear when you couldn't.

## What each tool can do

Checked in December 2026. Tools change, so go by what you can do now.

| Tool | Reaches Linear | Where it finds this skill |
|---|---|---|
| Claude Code | Through the Linear connector on claude.ai. Servers you added on your own computer don't carry over | The repo's `.claude/skills/`, or skills turned on in claude.ai |
| Codex | Assign the issue to Codex, or mention `@Codex`, once its Linear app is installed. OpenAI's cloud page doesn't mention MCP servers | The repo's `.agents/skills/`. Some users report that it isn't found, so point to the file in `AGENTS.md` |
| Google Antigravity | Its cloud agents have no documented Linear link. Treat it as not connected | The repo's `.agents/skills/` |

Google's older cloud agent, Jules, closes on December 31, 2026.

## Set up a repo

Cloud agents see the repo and not your home folder. In each repo that they work on:

1. Copy this skill's folder to `.agents/skills/agents-on-linear/`.
2. Add this to `AGENTS.md`. If the repo has a `CLAUDE.md`, put the line `@AGENTS.md` in it.

```markdown
## Work from Linear

A task with an AGT key follows `.agents/skills/agents-on-linear/SKILL.md`. Read that file before you start.
```

## Use the difference between tools

Have one tool review what another one made. A second tool doesn't share the first one's blind spots. The review is its own issue, blocked by the work.

---

Written for this skill. It isn't from vercel/board.
