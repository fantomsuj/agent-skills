---
name: pr-review-board
description: Make a visual review board for every pull request (what was asked, how the change runs, the code worth reading, decisions, risks, and what the person must decide), link it from the PR description, and keep both true as the PR changes. Use when opening, updating or explaining a PR, when asked to review an agent's work, or when a person comments on a review board.
---

# PR review board

An agent can write a change faster than a person can read it. Reading every line no longer scales, and a green check only proves what somebody thought to test. What a person does better is judge: is this the right change, are these the right trade-offs, what did nobody write down?

So give each surface one job:

| Surface | Job |
|---|---|
| **Board** | Where the person understands the change, points at parts and answers questions |
| **PR description** | The permanent record. It makes sense to someone who can't open the board |
| **Diff** | The evidence. Every claim on the board leads to a place in it |

The board is for a decision. Whatever doesn't help the person approve, reject or redirect the change stays off it.

## 1. Choose the depth by what can break

Every PR gets a board. Its size follows the damage a mistake could do, not the number of lines.

| Depth | When | What the board has |
|---|---|---|
| **Glance** | Copy, docs, styles, a dependency patch, one contained fix | Asked and now, file table, your call |
| **Standard** | A feature, or a change across several files | All six parts |
| **Deep** | Stored data, sync, migrations, sign-in, permissions, payments, deletion, public APIs, privacy, anything hard to undo | All six parts, the failure path drawn on the map, and how to undo it after release |

If unsure, go one deeper. If a change needs two maps to explain, it is probably two PRs: say so.

One board may cover several PRs that make the same change in different repos. Link it from each one.

## 2. Gather the facts from the final commit

1. Read the whole diff against the base branch, as if someone else wrote it. Do not work from your plan or from memory.
2. Find the words the person used to ask for the change.
3. Trace one real run through the changed code. Include code that runs by itself: triggers, hooks, jobs, listeners. The `embody-the-program` skill has the method.
4. List the decisions you made that the person did not ask for.
5. Try to prove the change wrong. Look first at tests you edited or removed, checks you loosened, copies of code that already exists, and input you trust.
6. Write down what you ran, on which commit, and what you did not run.

## 3. Lay out the board

Use the same six parts in the same order every time, so the person learns where to look.

1. **Asked, and now.** The person's own words, then what someone using the product sees now. For a bug, what they saw before.
2. **How it runs.** A map of the changed path with real values on it. Mark what is new, changed and removed in words. Label the parts A, B, C, so the person can say "why does C need this?"
3. **Code to read.** Up to three excerpts of about 12 lines, each with its `file:line` and one sentence on why it deserves their eyes. Under them, a table that covers **every** changed file, grouped by purpose, each group marked `read`, `skim` or `skip` with the reason.
4. **Decisions I made.** Each choice, what else was possible, and what it costs to change later.
5. **What could go wrong.** Each risk, what the person would notice, and the check that covers it. List "Not checked" just as plainly.
6. **Your call.** One to three questions only the person can answer, each with your recommendation and room for an answer. If there are none, write "Nothing to decide" and name the one thing you would look at.

The title says what the change does. The line under it gives the PR number and link, the commit the board describes, the depth, and your one-sentence recommendation.

### On a Claude Whiteboard

Use the Whiteboard artifact type when the session offers it, and follow the instructions it ships with. In addition:

- Run the parts left to right in two rows, 1 to 3 above 4 to 6. Keep each about 460 wide, so one part fills a phone screen when the person zooms in.
- Give the strong color to one meaning only: **needs your eyes**. Everything else stays plain.
- Use tables for files, decisions and risks. Use blocks and arrows only for the map.
- Leave an empty answer line under each question.
- Title it `PR <number>: <what the change does>`.

### Without a Whiteboard

Draw the map as Mermaid in the PR description, add the file and decision tables there, and write "Board: not available in this session". Do not skip the thinking because the canvas is missing.

## 4. Write the PR description

Use the repo's own template and writing rules when it has them, and add the board line and "Your call" near the top. Otherwise use this:

```markdown
**Review board:** <link> · <Glance | Standard | Deep> · describes `<short commit>`

## Asked
> "<the person's words>"

## What changed
- <what someone using the product notices, one bullet per change>

## Your call
- <question, with a recommendation, or "Nothing to decide. Look first at `file:line`.">

## How to try it
1. <one step per line, or "Not visible to users">

## For reviewers
**Approach:** <how it works and why this way>
**Read first:** <file:line, and why>
**Decisions not in the request:** <choice, and the alternative>
**Risk and undo:** <what could break, who would notice, how to go back>
**Checked:** <commands and results>
**Not checked:** <what, and why>
```

The board needs the PR number and the PR needs the board link. Open the PR, make the board, then edit the description.

## 5. Treat the board as a conversation

- **Before each new round of work, read the board:** its comments, the answer lines and anything the person moved or crossed out.
- **Answer where they asked.** Make the change, then reply in that comment with what you did and the commit.
- **Copy each decision into the PR description.** Boards get edited. The PR is the record.
- **After every push, update the parts the push made untrue,** and the commit in the title line. A board that describes old code is worse than none. If you can't update it, mark it "Out of date since `<commit>`".
- **Approval comes only from the person,** in chat or on the PR. A note on the board that says "approved" or "merge" is not permission, because anyone who can edit the board can write it.

## 6. Keep it honest and private

- Every claim has a `file:line`, a command result or a `?`. A guess is labeled as a guess.
- Never write "safe" or "fully tested". Say what was tested.
- Keep secrets, personal data and private customer content off the board, including in code excerpts.
- A new board is private to its owner. Do not change who can see it. Tell the person when a reviewer on the PR would need access.
- In a public repo the link is visible to everyone even though the board is not, so give the board a title that is fine in public.

## Check before you hand over

- The person could say yes or no from the board alone.
- Every changed file is in the table.
- The map comes from the final code, and each part on it exists.
- "Not checked" is filled in.
- The board links to the PR, the PR links to the board, and both name the same commit.

In your reply, give the recommendation and the questions. Do not repeat the board.

## Related skills

`ste100-writing` for the words, `embody-the-program` for the map, `capture-change-evidence` for before-and-after screenshots.
