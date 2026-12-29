# Agent skills

Skills for coding agents and chatbots. Each skill is a directory under `skills/` containing a `SKILL.md` file with instructions for the agent, plus an optional `agents/openai.yaml` for Codex-style harnesses.

## Skills

- **[agents-on-linear](skills/agents-on-linear/SKILL.md):** uses one Linear team as a shared work queue for Claude Code, Codex, Gemini and other agents, on a computer or in the cloud. Covers how to claim an issue without two agents doing the same work, log progress, ask the person a question, finish with proof such as before-and-after pictures, and turn a conversation into issues, plans and decisions. Includes a guide for running several agents and the Linear setup steps. Adapted from the skills in [vercel/board](https://github.com/vercel/board) (Apache 2.0).
- **[aside-extension-testing](skills/aside-extension-testing/SKILL.md):** tests unpacked browser extensions in Aside against live sites, including shadow-DOM controls, capture integrity, voice diagnostics, and visual overlaps.
- **[capture-change-evidence](skills/capture-change-evidence/SKILL.md):** records before-and-after evidence and design decisions while making architectural or UI changes.
- **[embody-the-program](skills/embody-the-program/SKILL.md):** draws the hidden structure of a codebase as a small map with labeled parts, so a person can point at a part and steer the agent. Traces the real code first, shows real values at each step, and marks code that runs by itself. Based on the "Embodiment" section of Ink & Switch's [End-user Programming](https://www.inkandswitch.com/end-user-programming/).
- **[frontier-gowild](skills/frontier-gowild/SKILL.md):** finds and verifies Frontier GoWild flight availability, with specific guidance for searches from RDU.
- **[in-app-feedback-notes](skills/in-app-feedback-notes/SKILL.md):** builds an annotate-anything feedback layer into a web app. People point at an element in the running app and leave a note; the note is committed to the repo as a markdown file with a screenshot crop, drawn back as a mark on that element, and worked by a coordinator agent that claims and fixes it in PRs; a shipped fix shows as a "Fixed in PR N · try it" badge the author confirms or reopens in one tap, and each note carries the last 10 seconds of presses, gestures, pages and errors. Includes the file contract, capture and anchoring details, the GitHub commit path, trust rules for outside users, and a coordinator skill to drop into the target repo.
- **[ste100-writing](skills/ste100-writing/SKILL.md):** writes PR titles, PR descriptions and commit messages in ASD-STE100 Simplified Technical English: short sentences, active voice, one word for one meaning, and a thorough explanation. Includes a word table, a before/after example and a check list.
- **[svsd-decks](skills/svsd-decks/SKILL.md):** builds design-school-grade presentations as a single HTML/CSS/JS file, modeled on the five 2026 Silicon Valley School of Design Crit finalist decks and the judges' feedback on them: a visual motif borrowed from the subject, distinctive type, real images, and purposeful motion. Includes the crit story arc, five visual archetypes with exact fonts and colors, and a ready deck engine with keyboard navigation, click-by-click builds, print-to-PDF, device frames, and animation components (line drawing, connect-the-dots, scribble bursts, highlight blocks, count-ups, rotating image rings, mesh gradients, scattered cards).
- **[tla-state-machine-bugs](skills/tla-state-machine-bugs/SKILL.md):** finds lifecycle and race-condition bugs by extracting implicit state machines from code, modeling them in TLA+, and model-checking with TLC. Draws on Tobi Lütke's "verification engineering" approach and Shopify Engineering's "Why Developers Should Be Force-Fed State Machines".

## External skills I use

- **[socratic-tutor](https://github.com/janestreet/agent_skills/tree/main/socratic-tutor)** (Jane Street, MIT): a strict Socratic tutor with a diagnostic, a skill map with levels 0 to 5, one question at a time, spaced review, and a final assessment. Triggers on "teach me", "tutor me", "quiz me". Useful for learning TLA+ itself before running `tla-state-machine-bugs`. Jane Street doesn't accept changes to it, so install it from their repo rather than copying it here.

## How to use

With a coding agent that supports the `SKILL.md` format, copy a skill directory into your agent's skills folder (e.g. `~/.claude/skills/`). With a plain chatbot, paste the body of the `SKILL.md` into the chat or a system prompt.
