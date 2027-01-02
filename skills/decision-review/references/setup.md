# Set up the decision store

Do this once per repo. Show the person a draft of every file and wait for their yes before you write anything.

1. **Choose the home repo**, where the decision issues live: the one they already use (another repo's `docs/agents/decisions.md` names it), else a private `<owner>/decisions` for several repos, or this repo if it is the only one. It must be no more public than the code it describes: never record a private repo's decisions in a public one.
2. **Agree the review policy.** If the home repo has no `REVIEW-POLICY.md`, start from [review-policy.md](review-policy.md). It is the strictest version: a person reviews every agent decision before the merge. Ask whether they want that or review after the merge.
3. **Create the missing labels** in the home repo: `decision`, `repo/<this-repo>`, `planned`, `live`, `superseded`, `undecided` and `adr`.

   ```sh
   gh api repos/<owner>/<home-repo>/labels -f name=decision
   ```

4. **Write the files.** Copy [decisions.md](decisions.md) to `docs/agents/decisions.md` in this repo with the placeholders filled in, and put the agreed `REVIEW-POLICY.md` at the root of the home repo.
5. **Tell agents about it.** Add this to the repo's `AGENTS.md`, or to `CLAUDE.md` if that is the file it uses:

   ```md
   ### Decisions

   The decision store is [<owner>/<home-repo>](https://github.com/<owner>/<home-repo>), the source of truth for why the code is shaped as it is. When the user settles a choice, or you make one for them, **record** it. Before you record a decision or merge a PR, read `docs/agents/decisions.md`.
   ```

6. **Old decision files.** If the repo has ADRs (`docs/adr/`), offer to move them: each becomes a closed issue with the `adr` label, decided by the author of the commit that added it. Delete the files only if the person agrees, because that step is hard to undo.

Without step 5 nothing gets recorded, and there is nothing to review.
