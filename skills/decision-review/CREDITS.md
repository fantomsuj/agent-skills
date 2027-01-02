# Credits

- **The skill, the decision record and the review policy** are by [Matt Pocock](https://github.com/mattpocock), copied from [mattpocock/skills#1622](https://github.com/mattpocock/skills/pull/1622) at commit `6e4d39b`. That pull request is a draft trial, so check it for changes before you update this copy.
- **The Visuals section** comes from [Dex Horthy](https://github.com/dexhorthy)'s [`show-me`](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) skill, by way of Matt's copy.

## What is different here

- Setup is part of this skill. In Matt's set it belongs to `setup-matt-pocock-skills`, and seven other skills record decisions. Here the repo's `AGENTS.md` or `CLAUDE.md` tells agents to record them.
- Agents never merge under the template policy. Matt's lets an agent merge once the blocking reviews are done.
- Records go in a repo no more public than the code, and the page is published privately.
- Only reviews from the people named in the policy count, because anyone can comment on a public repo.
- The commands use GitHub's REST API through `gh api`, which also works where `gh issue` is blocked. The `--attach` option for screenshots is gone, because `gh` 2.89 doesn't have it.
