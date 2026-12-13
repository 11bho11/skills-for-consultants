---
name: "summarise-transcript"
description: "Turn a raw meeting, call or interview transcript into a structured and summarised Word document."
---

## How the output works

The document is built on **progressive disclosure**: each layer summarises the layer below it, so a reader stops at whatever depth they need.

1. Exec summary (themes + one bullet per question, hyperlinked)
2. Theme (Heading 1)
3. Question (Heading 2)
4. Bold `Question:` / `Response:` summaries
5. Verbatim raw transcript

The skill describes the document, and stays neutral on tooling. Build it with whatever the environment offers: a document-editing API when a document is open in an editor, or a library that writes `.docx` files (python-docx, docx for Node, or similar) when working from files. Where the steps below name a Word feature (heading style, bookmark, internal hyperlink, multilevel list), use that tool's equivalent.

## Step 1 — Gather inputs

You need three things:

- **Transcript**: the raw text, from an open document, an attached file, or text pasted in the conversation.
- **Session context**: a one-line description of what the session is about, in the form "{who} {meeting type} on {topics}".
- **Stakeholders**: the named people or organisations and the role each plays in the session.

Take these from the user's request. If session context or stakeholders are missing, skim the transcript, infer a best guess, and put the guess to the user for confirmation (as multiple-choice options if the environment has a question tool, otherwise in plain text). Wait for the answer before Step 2. When nobody is available to answer, proceed with the inferred guess and state it in the final report.

Use the stakeholders to assign each party a role: **asker** (raises topics and questions) or **responder** (answers them). In an interview these roles are fixed; in a discussion or workshop they shift, so treat whoever raises a topic as the asker for that block. Also use the stakeholder list to correct misheard names and terms in your summaries, and leave the raw text exactly as transcribed.

Done when: you have the transcript, a one-line session description, and an asker/responder mapping for every named party.

## Step 2 — Segment into questions

Read the whole transcript. Split it into **question blocks**: one topic raised by the asker plus the response that follows, including follow-up back-and-forth on the same point.

- Anything before the first real question (introductions, agenda, small talk) becomes the **preamble** block.
- Closing remarks and next steps become the last question block ("Remaining questions and next steps").
- Keep transcript order.

Done when: every transcript paragraph is assigned to exactly one block, with no paragraph dropped or duplicated.

## Step 3 — Group into themes and write summaries

Group question blocks into **themes**, typically 5–10. A theme is a subject area named as a short noun phrase. Order themes by first appearance; the last is always wrap-up / next steps.

For each question block write:

- **Title**: a short noun phrase, 2–6 words, naming the specific point.
- **Question summary**: the asker's question as one clean sentence ending in "?".
- **Response summary**: the responder's answer in 1–2 sentences, leading with the direct answer ("Yes –", "No –", "Partly –", "To be confirmed –") and including key figures, owners and follow-up actions.
- **Exec bullet**: one sentence stating the finding, in the form "{Topic}: {what was established}. {Any reaction, open point or action}."

Done when: every block has all four items and every block sits under a theme.

## Step 4 — Write the body

Structure, in order:

- Title paragraph: Heading 1, "Meeting Notes – {session description}".
- *(Exec summary goes here, added in Step 5.)*
- Page break.
- Preamble: a Normal paragraph "Introductions and call structure", then the preamble raw text.
- Page break.
- For each theme:
  - Heading 1: theme name, carrying a bookmark `Sec{n}` (n = theme number, 1-based).
  - For each question in the theme:
    - Heading 2: question title.
    - Bold paragraph: `Question: {question summary}`
    - Raw text paragraphs (not bold).
    - Bold paragraph: `Response: {response summary}`
    - Raw text paragraphs (not bold).
    - Two empty Normal paragraphs as a spacer.
  - Page break before the next theme.

Formatting:

- Use the built-in Heading 1 / Heading 2 styles unchanged, with no font size set on headings.
- Body and raw text: Normal, Aptos 11pt, black.
- Bold the whole Question/Response summary line, including the label. Set bold off explicitly on each raw-text paragraph that follows, since many editors carry the previous paragraph's formatting forward.
- Raw text is **verbatim**: copy transcript paragraphs exactly, keeping the original paragraph breaks and spelling, even where garbled.

When writing into a live document through an API, build one theme per call so each call stays small and a failure costs one theme. When generating a file with a script, writing it in one pass is fine.

Done when: headings read back match the theme/question plan, and the raw-text paragraph count equals the transcript's paragraph count.

## Step 5 — Write the exec summary

Insert directly after the title paragraph:

- One empty Normal paragraph.
- A multilevel list:
  - Level 0, numbered `1.`, `2.`, …: theme name, underlined, as an internal hyperlink to bookmark `Sec{n}`.
  - Level 1, bullet `•`: one exec bullet per question in that theme, in body order.

Done when: there is one numbered item per H1 theme, one bullet per H2 question, and every theme link targets its Heading 1 bookmark.

## Step 6 — Verify

Read the finished document back (reopen the file, or query the open document) and check:

- H1 count = theme count + 1 (the title); H2 count = question count.
- Every H2 is followed by a bold `Question:` line, and later by a bold `Response:` line.
- All raw text is unbolded.
- Bookmarks `Sec1`…`Sec{n}` all exist and each exec-summary link points at one of them.

Fix anything off before reporting.

Report to the user in 2–3 lines: theme count, question count, and any block where the response was unclear or deferred. If you worked from files, deliver the `.docx`.