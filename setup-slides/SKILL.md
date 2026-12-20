---
name: setup-slides
description: Plans the deck's storyline (sections, slides in order, what each slide shows and which scope items it serves) and stores it as an editable hidden Slide Plan in the project brief.
disable-model-invocation: true
---

# setup-slides

Plan the **storyline** before any slide is drafted: the governing thought, the sections that support it, and each slide in order with the message it carries and the evidence it needs. The plan is the specification for the drafting work, so the user leads it: their outline, hypothesis and ordering come first, and this skill supplies structure, coverage checks and the gaps they have not planned for.

The plan is stored as `Project Brief: Slide Plan` slides, following the brief-slide convention `setup-project` sets: hidden, after the other brief slides, titled `Project Brief: <part>`, continued on `(2)`, `(3)` slides when long. The drafting skills read a slide's plan entry when drafting it, and `review-project` uses the plan to check storyline and section coverage.

## Steps

### 1. Read the brief and the deck

Read every `Project Brief:` slide in the open deck, or `project-brief.md` on other surfaces. Take the objective, audience, deliverable, scope items (`S`), out-of-scope items (`X`), client requests (`R`), known data gaps (`G`) and source library (`L`).

Where no brief exists, tell the user that `setup-project` builds one, and offer to plan from a scope they give in chat instead. On that path, number their scope items and requests yourself and record them in the plan's header.

Where `Project Brief: Slide Plan` slides exist, this is revise mode: read the plan in full. Then read the title of every content slide in the deck and match each to its plan entry.

**Done when:** you hold the brief's lists (or the scope given in chat) and, in revise mode, the current plan with every content slide matched to an entry or marked unmatched.

### 2. Take the user's direction

Ask the user, in one message, for what they already have:

1. Their **hypothesis**: the answer they expect the deck to give, where they have one.
2. An **outline**: sections or slides they have in mind, in any form.
3. **Constraints**: slide count or length limit, required slides (executive summary, agenda, methodology, appendix), and any house or client deck structure to follow.

Their outline is the specification: keep its sections, order and emphasis, and add only what coverage requires. In revise mode, ask instead what should change, unless the user has already said.

**Done when:** you have the user's answer, or their instruction to propose a storyline unaided.

### 3. Draft the storyline

1. Write the **governing thought**: the answer to the brief's objective in one or two sentences. Where the evidence is still open, write it as the working hypothesis and label it so.
2. Write the **sections**, typically three to six, each with a one-sentence section message that supports the governing thought. Order them so each section's message follows from the one before it.
3. Write the **slide entries** for each section in the format set in Slide entries. Give each content slide a working title that states the finding the slide is expected to show, following any title rules in the house rules.

Place structural slides (title, executive summary, agenda, section dividers, appendix) where the constraints and house structure require them.

**Done when:** every section has a message and at least one slide entry, and every entry has every field filled.

### 4. Check coverage

Build a coverage table: every scope item, client request and known data gap against the slide entries that serve it.

- A scope item or client request with no entry: add an entry or extend one, and tell the user which.
- A data gap with no entry: assign it to the slide that will fill it or state it.
- A content slide that serves no scope item, request or gap and carries no step of the storyline: flag it as a cut candidate.
- An entry that draws on out-of-scope material (`X`): flag it.

**Done when:** every `S`, `R` and `G` item maps to at least one entry, and every content entry serves at least one item or carries a stated storyline step.

### 5. Confirm

Show the plan in chat: the governing thought, the sections with their messages, the slide entries as a table, and the coverage table. In revise mode, show only the changes and any coverage that changed. Iterate until the user confirms.

**Done when:** the user has confirmed the plan.

### 6. Write the plan

Write the plan to `Project Brief: Slide Plan` slides, placed after the other brief slides (after the last slide of the deck where none exist), or as a `Slide Plan` section of `project-brief.md`. Order: the governing thought, the sections with their messages, then the slide entries in deck order, one block per entry with each field label on its own line. Hide every plan slide; in slide XML a hidden slide carries `show="0"` on its root `p:sld` element. Use the theme's body font at the size that fits, no smaller than 10 pt. In revise mode, edit the plan slides in place.

Then read the plan slides back and confirm that every plan slide is hidden, every entry appears with every field, entry IDs are unique, and all text fits.

**Done when:** every check above holds.

### 7. Offer the skeleton

In create mode, offer to add one slide per planned content slide, in plan order, carrying the working title and an empty body, placed before the brief slides. Add them only on the user's yes, using the layout the house rules or the deck's existing content slides use, and fill each entry's `Deck slide` field with the new slide number.

### 8. Report

Reply with the number of sections and slide entries, any coverage gaps you added slides for, any cut candidates, and whether skeleton slides were added. Suggest drafting the first slide with `first-draft`.

## Slide entries

Each entry keeps its ID for the life of the plan. A new entry takes the next unused number, and order in the plan sets deck order, so moving or deleting entries never renumbers the others. This keeps the `P` IDs safe to quote in notes, reviews and conversations.

The examples use an invented parcel-logistics project.

- **ID**: `P1`, `P2`, …
- **Section**: the section name.
- **Working title**: the finding the slide is expected to show. "Same-day volumes in the five largest cities are projected to triple by 2030, mainly driven by grocery delivery."
- **Message**: what the slide must establish for the storyline, in one sentence.
- **Exhibit**: the planned chart, table, diagram or text block, with the data it shows. "Stacked bar: same-day parcel volumes by city, 2024–2030."
- **Sources**: source library IDs (`L4`), or `research needed` with what to look for.
- **Serves**: the `S`, `R` and `G` IDs the slide answers.
- **Status**: `Planned`, `Drafted` or `Reviewed`.
- **Deck slide**: the slide number once the slide exists, otherwise `None`.

## Revising the plan

The user may ask at any point to add, move, merge, cut or retitle slides, change a section, or bring the plan up to date with the deck. For an update, use the step 1 matching: fill `Deck slide` for each matched entry, move `Status` to `Drafted` where the slide holds body text, and list unmatched deck slides for the user to assign or add. Every revision passes steps 4 to 6 before the plan slides change.
