---
name: embody-the-program
description: Draw the hidden structure of a codebase as a small map whose parts the user can point at to steer the work. Use before a change that spans several files or alters a data model, flow or state; when the user asks how code works, what a change will affect, or which design to pick; or when they are new to a repo. Not for one-file fixes, charts of data, or before-and-after change reports.
---

# Embody the program

Coding agents hide the program. The user types a request and files change, but the structure that decides whether the change was right stays in the agent's context. The user is left to steer from a diff.

Draw that structure as a **map** made of **handles**. A handle is a labeled part the user can point at and say "change that". A map with no useful handles is decoration, so leave it out.

The idea comes from the "Embodiment" section of Ink & Switch's [End-user Programming](https://www.inkandswitch.com/end-user-programming/): making parts of a working program concrete and visible frees the user to think about the problem instead of simulating code in their head.

## 1. Choose the one thing to embody

Start from the question the user needs answered. Draw one map per question. A map that covers structure, flow and data together becomes the clutter it was meant to remove.

| The user needs to know | Embody | Form |
|---|---|---|
| What are the main parts? | Concepts and what each is responsible for | Boxes grouped by the user's concepts |
| What happens when I do X? | One real run | Numbered path in execution order |
| What does the data look like? | Actual records and their links | Small tables with sample rows |
| How does this become that? | Each transformation | Pipeline with the value at every step |
| Why is it in the wrong state? | States and what moves between them | State diagram, current state marked |
| What will this change affect? | Parts touched and their neighbors | Path or boxes with differences marked |
| Which rule applies? | Conditions and outcomes | Decision table |

## 2. Trace before drawing

The user will steer by this map, so a confident wrong one is worse than none. Folder and framework names suggest a structure that the code often does not follow. Trace the code itself:

1. Follow the path from its entry point to its last effect. Open each file on the way.
2. Search for code that runs without a visible call: database triggers, hooks, middleware, event listeners, webhooks, scheduled jobs, timers, caches, workers. This is where a user's picture is most often wrong.
3. Find where each piece of state lives and what erases it: memory, URL, local storage, database.
4. Collect a real value to carry through the map, from a test, fixture, log or safe local run. Leave out secrets and personal data. Label an invented value "example".

Tracing is done when every handle has a source such as `src/notes.ts:88`, or a `?` with a note on what would confirm it.

## 3. Draw the map

- **Label each handle** A, B, C, so the user can say "move the check from C to A".
- **Name it in the user's words**, then the code name: "Saved highlight (`HighlightRecord`)". Keep the same names in later replies and maps.
- **Show the value beside the step.** `"Sat 9am" -> 2026-01-10T09:00` explains a parser. "Input -> normalized input" does not.
- **Mark automatic code** with `[auto]`, and state that is lost with `[lost on reload]` or similar.
- **Stop at about 9 handles.** Fold the rest into a named group and offer to open it.
- **Label arrows with what moves**, not "uses" or "calls".

Use an inline visual or HTML page if the interface renders one, Mermaid if the destination renders it (GitHub, a PR), and plain text everywhere else. Run it top to bottom so it reads on a phone, and never rely on color alone.

Under the map, write up to three lines: what to notice, the decision that is the user's to make, and what they could point at next.

## 4. Treat a reply as an edit

When the user moves, renames, removes or connects a handle, say what that means in code and name any consequence they may not expect. Then make the change.

## 5. Keep the map true during a change

Before editing, show only the affected region, with `+` added, `~` changed and `-` removed. Continue without waiting when the user has already asked for the change and the design is clear. Stop when the map exposes a real choice or a surprising effect.

After editing, redraw the region from the code as it now is, not from the plan. State where the two differ and what you ran to check it.

Commit a map to the repo only if the user asks, and record the commit it describes, because maps go stale.

## Example

User: "Add a way to undo when someone archives a note."

Without a map: "I'll update the archive handler, add a restore endpoint and modify the cleanup job."

With a map:

```
What happens when you archive "Trip ideas"

A   Tap Archive             NoteRow.tsx:31
    |
B   Mark archived           notes.ts:88
    |  archived_at: empty -> Jan 10, 23:59
    |
    +-- C+  Undo message, 10 seconds
    |       tap: archived_at -> empty
    |
D~  Nightly cleanup [auto]  cleanup.ts:12
       now:      deletes every archived note
       proposed: only if archived over 30 days ago
```

- **Notice:** D runs by itself at midnight. A note archived at 23:59 is gone a minute later, with or without C.
- **Your call:** is 30 days right for D?

The user never mentioned D. The map found it and turned it into one decision.
