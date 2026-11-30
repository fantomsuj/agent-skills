---
name: ste100-writing
description: Write pull request titles and descriptions, and commit messages, in ASD-STE100 Simplified Technical English, short and unambiguous sentences that still explain the change thoroughly. Use when drafting or updating a PR or commit message, or when asked to rewrite text in STE or Simplified Technical English.
---

# ASD-STE100 Simplified Technical English for PRs and commits

ASD-STE100 is the controlled language that aerospace maintenance manuals use. A reader who
skims, or who reads English as a second language, gets one meaning from each sentence. Use
its writing rules for PR titles, PR bodies and commit messages. Do not check every word
against the STE dictionary, which is licensed. Follow the rules below and use simple,
common words.

Keep the repository's own PR template and required sections. STE changes how you write
each section, not which sections there are.

## What the rules cover

- The PR title, every section of the PR body, and the commit subject and body.
- Not covered: a quote of the user's request. A quote stays as the user wrote it.
- Not covered: pasted tool output and code.

## Words

1. Use simple, common words. Use a word only with its most common meaning.
2. Use one word for one meaning. Do not use synonyms for variety. If you write "notebook" in
   the first section, do not write "workspace" or "document" for the same thing later.
3. Use one meaning for one word. Do not use "save" for "upload to the cloud" in one sentence
   and for "keep on the device" in the next. Use two different words.
4. Use the product's own nouns (from its docs or UI) as technical names. Use the same name
   each time.
5. File paths, function names, commands and flags are technical names. Put them in
   backticks. Keep them in the reviewer section of the body, after the user-facing part.
6. Use a verb for an action. Do not change the verb into a noun. Write "the merge removes
   the link", not "the merge performs the removal of the link".
7. Do not use more than three nouns in a row. Write "the sync queue for highlight rows", not
   "the highlight row sync queue retry".
8. Do not use slang, idioms or jargon that a new reader cannot find in a dictionary
   ("land", "bump", "nuke", "happy path", "under the hood", "no-op"). Say what happens.
9. Keep the articles and small words ("the", "a", "that"). Do not delete them to make a
   sentence shorter.

Use these replacements for words that STE does not approve:

| Do not write | Write |
| --- | --- |
| ensure | make sure |
| utilize | use |
| prior to | before |
| subsequent to | after |
| in order to | to |
| approximately | about |
| commence, initiate | start |
| terminate | stop |
| obtain | get |
| via | through, with |
| leverage | use |
| e.g., i.e., etc. | for example, that is, (list all items) |

## Verbs

1. Use the simple tenses: simple present ("the reader opens"), simple past ("the reader
   opened") and future ("the reader will open").
2. Use the active voice. Say who or what does the action: "The merge deletes the link",
   not "The link is deleted". In descriptive text, use the passive voice only when you do
   not know who or what did the action.
3. Do not use the "-ing" form of a verb, except in a technical name or a quote. Write "when
   you drag a card", not "when dragging a card".
4. Use the past participle only as an adjective ("a deleted card") or with "is" or "are"
   when the passive voice is necessary.

## Sentences

1. A sentence that tells the reader to do something (an instruction) has a maximum of
   20 words.
2. A sentence that describes something has a maximum of 25 words.
3. Write about one topic in each sentence.
4. Write one instruction in each sentence. Two actions can be in one sentence only if the
   reader does them at the same time.
5. Write instructions in the command form ("Open the document."). Put a condition before
   the instruction: "If the card is in a section, drag it out."
6. Write a warning or a caution before the step it applies to. Start it with the command,
   then give the reason: "Do not run this migration before the frontend deploys. Old
   clients will fail to sync."
7. Write a paragraph about one topic. A paragraph has a maximum of six sentences. Start it
   with the sentence that gives the main point.
8. Use a vertical list for a series of items or steps. Use a numbered list for steps that
   the reader must do in order.

## Explain thoroughly

STE makes each sentence short. It does not make the explanation short. A full PR body tells
the reader all of these facts:

- What the user asked for (the quote).
- What a person who uses the product sees now that is different.
- For a bug: what was wrong, who saw it, and when.
- Why the change is necessary, and why this approach is the correct one.
- What the change does not do, and why.
- What the reader must do: try it, apply a migration, rebuild an app, or nothing.
- How the change was tested, with the commands.

Give each fact one time. Do not repeat a fact in two sections.

## Before and after

Before (not STE):

> This PR refactors the merge logic to ensure dangling refs get cleaned up prior to
> persisting, leveraging the new sanitize pass, which was previously being skipped in
> certain edge cases when a collaborator nuked a card mid-sync.

That one sentence has 37 words. It has two passive verbs ("get cleaned up", "was being
skipped") and four "-ing" forms. It has slang ("nuked", "edge cases") and unapproved words
("ensure", "prior to", "leveraging"). It also does not say what a user sees.

After (STE):

> **What changed**
> - A merge now removes each link that points to a deleted card.
> - Before this change, a collaborator could delete a card during a sync. The other person's
>   document then kept a link to that card. The link line went to an empty place on the page.
>
> **How to try it**
> 1. Open the same document on two devices.
> 2. On device A, delete a card that has a link.
> 3. On device B, look at the page. The link line is not there.
>
> **Approach**
>
> The merge now calls `sanitizeRefs` before it saves the document. Before this change, the
> merge did not call `sanitizeRefs` when a collaborator deleted a card during a sync.

Each sentence has one topic and fewer than 25 words. The verbs are active and simple. The
same names ("link", "card", "document") have the same meaning in each sentence.

## Check before you post

- Count the words in each long sentence. Divide a sentence that has more than 25 words.
- Search the body for "-ing ", " is ", " was ", " were " and " been ". Change each passive
  or "-ing" form that is not necessary.
- Search for each word in the replacement table above.
- Read the body one time as a new collaborator. If a sentence has two meanings, write it
  again.
