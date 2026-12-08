---
name: "svsd-decks"
description: "Create excellent, design-school-grade presentations as a single HTML/CSS/JS file, in the style of the Silicon Valley School of Design (SVSD) 2026 Crit decks: real images, distinctive fonts, a visual motif drawn from the subject, and thoughtful animations. Use whenever the user asks for a presentation, slide deck, pitch deck, keynote, crit/demo-day deck, or slides in HTML."
---

# SVSD-style HTML decks

Built from studying all five 2026 SVSD Crit presentations (youtube.com/@svsd.school) and the feedback judges from OpenAI, Clay, Robinhood, Instrument, Google, Cosmos and DoorDash gave them. Visual systems: `references/archetypes.md`. Engine and components: `assets/deck-template.html`.

## What made the winning decks win
1. **The deck's look comes from the subject's own world.** Presto (children's books) used paint-by-number dots; Parallel (reading) used real book covers and literary serif; Palit (color) used color specimens and highlight blocks. Judges named this first, every time. Pick a motif before writing any slide.
2. **Motion is part of the product story.** "My favorite part is the motion, throughout the product and the presentation." Every slide has an entrance; nothing is gratuitous; motion often *is* the metaphor (stories "fading into the past" = covers blurring and going gray).
3. **Distinctive typography.** A deck using Inter was told it was "doing itself a disservice... feels pretty generic." Never default to Inter, Arial, or system fonts for display type.
4. **Real things, really shot.** Real objects (books, swatch cards, toys), real hands holding real phones, documentary B&W photos of research, actual screen recordings. No stock-gradient filler or emoji.
5. **One idea per slide, very few words.** Most slides are 3-15 words. Detail lives in the voiceover or the appendix.
6. **A clear spine.** The brief or the agenda recurs as a tracker (gray lines with the current one in ink; a chapter nav with the active section dark).
7. **Say who it's for, early.** The winner was asked "who is this for? That wasn't clear from the start."
8. **Device chrome must be right.** Status bar, Dynamic Island in the right place, a real frame: "those little things help it feel like a real app instead of a picture on a screen."
9. **If you built it, use it live.** "You built this thing, you should use it in the presentation."

## Narrative structure (the crit arc)
Use as default; cut what the subject doesn't need. Aim for roughly 25-45 slides for 10-12 minutes.
1. **Cold open** (1-2 slides): an audience question ("How many of you have read a book you loved?"), a person ("This is Holly Lee, an incredible storyteller"), or the product running.
2. **Title**: name + one-line promise, split around a looping video or hero object. Corner meta: team, date, event.
3. **Context**: Timeline / Team / Skills row, or the brief quoted (eyebrow "THE BRIEF").
4. **Problem space**: 2-4 slides; one real stat with a footnoted source ("Across 39 studies and nearly 2,000 children..."); a collage of real artifacts.
5. **Opportunity**: one "How can / How might..." question on a bold color field.
6. **Reveal**: logo/wordmark on an animated surface (mesh gradient, pixel mark, typewriter).
7. **Walkthrough**: the product doing the main job, in a correct device frame.
8. **Agenda**: "The Problem / The Solution / Deep Dives", or the brief as tracker.
9. **Deep dives × 3**: each opens with a question slide carrying the motif, then "Design Decision 0N" cards, then feature slides (name | media | one-line why). Show iterations and options considered (e.g. Author-led / Prompt agent / Autonomous).
10. **Insights**: eyebrow "INSIGHT", one sentence each, plus big numerals for research.
11. **Close**: a belief statement on a bold field ("We don't think AI should replace storytellers..."), an imperative ("Go find a color."), or a question back to the room.
12. **Appendix**: numbered list on its own colored slide; extra detail lives here.

## Workflow
1. **Brief**: get topic, audience, length, and any content/assets the user provides (notes, docs, screenshots). Write the story first as a slide-by-slide outline (one line each: purpose, on-screen words, visual, motion). Show it only if the brief is ambiguous; otherwise proceed.
2. **Pick an archetype** from `references/archetypes.md` and a **subject motif**. Write both down in one line, e.g. "Specimen + blueprint linework for a contractor-scheduling tool".
3. **Copy the engine**: `cp <skill-dir>/assets/deck-template.html <out>/deck.html`, set the `<body>` theme class, delete demo slides you don't use, keep all CSS and the script.
4. **Gather real images** into `<out>/assets/` (always local files, never hotlinked):
   - an image-search tool if your agent has one, Wikimedia Commons, Unsplash/Pexels, official press kits, product sites. Prefer objects on white (use class `melt` = multiply blend) or clean cut-outs (`obj` = drop shadow).
   - Screens: real screenshots or screen recordings of the actual product/site (capture with the browser; convert to mp4 loops if needed with ffmpeg when available, otherwise use stills).
   - Make B&W documentary images with class `bw`. Generate an image (if an image-generation tool is available) only for illustrations that can't be found, and keep its style consistent with the motif.
   - Check every downloaded file opens and is >~600px wide for full-bleed use.
5. **Build slides** with the template components (below). Keep the 1920×1080 stage; all sizes are in px at that scale.
6. **QA in the browser** (required; use Playwright or any browser automation you have): open the file, step through every slide with the Right arrow (`deck.next()`), and screenshot each final state at 1600×900 viewport. Check: no overflow/clipping, no missing images (broken image = fix or replace), text contrast on color fields, device frames correct, motion actually fires (screenshot mid-animation on 2-3 slides). Fix, re-check.
7. **Deliver**: save `deck.html` + `assets/` together, and export a PDF from the print view (all steps visible), e.g. Playwright `page.pdf({width:'1920px',height:'1080px',printBackground:true})` or the browser's Print > Save as PDF (press `P` in the deck). Show the user 3-4 slide screenshots.

## Components in the template (class → what it does)
| Need | Use |
|---|---|
| Entrances | `rise` (up + unblur), `fade`, `pop` (springy), `slide-l/-r`, `unblur`; delay with `style="--d:.4"` |
| Staggered lists/cards | parent `stagger` (`--gap:.12s`) |
| Word-by-word headline | `words` |
| Click-by-click builds | `data-step="1..n"` on elements |
| Question that "lights up" | `ink-in` (gray → ink) |
| Keyword highlight block | `<mark class="hl" style="--c:#C8401E">word</mark>` |
| Brief/agenda tracker | `<p class="track"><span>..</span><span class="on">..</span></p>`; `.chapters` nav with `.on` |
| Line drawing | `<svg class="draw">` paths stroke themselves in |
| Connect-the-dots motif | `<svg class="dots" data-count="14" data-color="#B8C240"><path d=".."/></svg>` |
| Hand-drawn jitter | `boil` on an svg; scribbles that burst out: wrap in `.burst`, give each `--fx/--fy` |
| Turning ring of objects | `.ring[data-radius] > .spin > img*`; add `.fog` (with `data-step`) to blur/gray half of it |
| Brand reveal surface | `.mesh` with four `<i>` |
| Scattered card field | `.scatter[data-seed] > img*` |
| Counting stat | `<span class="count" data-to="20516">0</span>` inside `.big` |
| Typewriter | `class="type"` |
| Mood orbs | `.orb` with `--o1/--o2/--o3` |
| Device frames | `.iphone > .status + .screen`, `.macbook > .lid > .screen + .base`, `.browser > .bar + img` |
| Layouts | `l-center`, `l-left`, `l-wrap` (headline around media), `l-tri` (label/media/caption), `l-rail` (media + deep-dive rail), `l-2`, `l-3`, `fill` (full-bleed) |
| Surfaces | `paper` (grain), `grid-paper`, `bg-violet/-magenta/-plum/-lime/-blush/-lilac/-ink` |
| Corner chrome | `.meta.tl/.tr/.bl/.br`, `.source`, `.eyebrow`, `.hand` (pencil note) |

Write new motifs as small SVGs (stroke-only paths) and run them through `draw`/`boil`/`dots`; that is how to make a custom visual language quickly.

## Craft rules
- Type scale at 1920 wide: hero 150, xl 104, l 76, m 54, s 34, body 26, caption 19. Headlines max ~12 words; tracking tight on sans (-0.03 to -0.05em), normal on serif.
- Two typefaces max (display + body), plus optional mono for eyebrows and a hand font only for tiny pencil notes. Good pairs: Fraunces + Inter Tight; Newsreader alone; Inter Tight 300 alone; Xanh Mono / Courier Prime alone; Instrument Serif + Instrument Sans; Special Elite for a wordmark only.
- Generous margins (≥96px), lots of empty space, content optically centered or hard left; never fill a slide edge to edge with text.
- Color: one neutral ground + 1 accent in content slides; saturated fields only for section/question/closing slides, and never two identical fields in a row.
- Motion timing: entrances 0.6-1.2s on `--ease`; stagger 60-120ms; loops (rings, meshes, orbs) slow (12-120s). Nothing bounces except small pops. Every slide gets at least one entrance; big moments (reveal, questions) get the richest motion.
- Text over images needs a solid field or a dimmed/blurred backdrop (`dimmed`), never raw text on busy photos.
- Charts: draw them as SVG in the motif (dots and lines), not default chart libraries.
- Never leave template placeholders (`assets/obj-1.jpg`, "Name One") in a delivered deck.

## Talk track
If the user wants speaker notes, put them in `<aside class="notes" hidden>` per slide and also export a short markdown script. Match the user's voice.
