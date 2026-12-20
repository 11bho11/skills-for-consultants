---
name: setup-knowledge
description: One-time setup that captures your unwritten house rules (fonts, colours, layout, charts, spelling, numbers, tone, banned words) and turns them into an always-on house-knowledge skill.
disable-model-invocation: true
---

# setup-knowledge

Capture the house rules a consultant carries in their head and write them into a skill that every later chat applies automatically. The drafting, refinement and review skills in this collection already look for **house rules** and rank them above their own defaults, so this skill's output changes how all of them write and check.

The output is a model-invoked skill named `powerpoint-knowledge-context` (the user may choose another name). Run this skill once, then again whenever the rules change.

## Steps

### 1. Detect the mode

Look for an existing house-knowledge skill: `powerpoint-knowledge-context` or a similar skill available in this session, or a house-knowledge SKILL.md the user supplies.

- **Found**: update mode. Read it in full. The existing rules are the starting set, and every later step works on changes to it.
- **Absent**: create mode.

**Done when:** you know the mode and, in update mode, have read every rule in the existing skill.

### 2. Gather material

Ask the user, in one message, for whatever of these they have:

1. A **template**: the house PowerPoint template or a deck built on it.
2. A **style guide**: any written house style, brand guide or editing standard.
3. **Exemplar work**: one to three recent finished decks or reports that the user considers house standard.
4. **Review feedback**: comments, tracked changes or edit lists a reviewer has made on the user's drafts. Feedback is the richest source of rules nobody wrote down, since every repeated correction is a rule.
5. **Personal preferences**: anything the user wants applied that the materials will not show.

Read everything supplied. Where a deck is open in a presentation editor, read it too: theme fonts, theme colours, slide master and layouts (placeholder positions, sizes and default text formatting).

Where the user supplies nothing, go straight to step 4 and build the rules by interview alone.

**Done when:** every item supplied has been read, and you have recorded the source of each observation you plan to use.

### 3. Extract candidate rules

Go through the Categories below in order and, for each item, record one of three results:

- **Read directly**: a fact the template or style guide states outright (a theme font, a hex colour, a written rule). Record it as a candidate rule.
- **Observed convention**: a form the exemplar work or feedback shows. Count the forms across the material. Where one form is clearly the convention, record it as a candidate rule with its count as evidence. Where the material is split, mark the item `ask` and note the competing forms with their counts.
- **No evidence**: mark the item `ask`.

Record every rule as a concrete form with an example from the material ("thousands separator: a space, as in 5 000"). A rule the agent cannot apply mechanically is incomplete.

**Done when:** every item in every category holds a candidate rule or `ask`.

### 4. Interview

Ask about the `ask` items, in rounds of at most eight questions grouped by category. Use a multiple-choice question tool where the environment has one, offering the competing forms found in step 3 as options. Ask early about the categories that materials rarely show: voice and tone, banned words and constructions, title register, and personal preferences.

Where the user says a point does not matter or wants to stop, mark the remaining items `not set`.

**Done when:** every item holds a confirmed rule or `not set`.

### 5. Confirm the rule set

Show the full rule set in chat, grouped by category, with `not set` items listed together at the end. In update mode, show only the changes against the existing skill: added, changed and removed rules. Ask the user to confirm or correct, and apply every correction.

**Done when:** the user has confirmed the rule set.

### 6. Write the skill

Write the house-knowledge SKILL.md in the format set in Output skill. Then check it line by line:

- every confirmed rule appears exactly once, in its category;
- every rule states a concrete form, with an example where the form is not self-evident;
- `not set` items and empty categories are absent;
- the text names no person, client or project, so the skill stays valid across every project.

**Done when:** every check above holds.

### 7. Deliver

Deliver the file the way this environment saves skills: a skill-proposal tool where one exists; otherwise a downloadable `SKILL.md` inside a folder named after the skill, with one line telling the user to add it as a skill in their Claude settings. In update mode, keep the existing skill's name so the new version replaces it.

Reply with the skill name, the number of rules by category, and the `not set` items, then suggest `setup-project` as the next step.

**Done when:** the file has been delivered and the reply sent.

## Categories

The examples use invented values. Collect the house's real ones.

1. **Typography**: font and size for each role (titles, body, sub-bullets, tables, chart labels, footnotes and source lines, diagram text); weights; capitalisation for each role, judged separately (sentence case titles with title case diagram labels is a common split).
2. **Colour**: the palette as hex values with their theme slot, and the role of each colour (headline series, comparison series, highlight, neutral, negative). Series order in charts.
3. **Layout**: margins; column grid (for example exhibit in the left half, text in the right); title position; where the source line and footnotes sit and their format; zones reserved for logos, trackers or slide numbers.
4. **Titles**: register (topic label or a sentence stating the finding and its implication); length in words; number of sentences.
5. **Body structure**: bullet levels in use; one idea per bullet or several; order within a block (lead claim first, implication last, or another order); bullet end punctuation; how linked sentences are joined; word limit per slide.
6. **Charts and tables**: chart title and axis label pattern (for example "Measure, period (unit)"); legend and data label placement; gridlines; table font, borders, header style and fill; a source line under every exhibit.
7. **Diagrams**: box sizes; shape and colour for each node role (input, process, output, headline product); line weight; connector style (elbow or straight, arrowheads); text style; flow direction.
8. **Spelling and grammar**: spelling variant (UK or US, -ise or -ize); contractions; serial comma.
9. **Numbers, units and dates**: thousands separator; decimal mark; "%" or "per cent"; range format; currency symbol or code and its position; unit abbreviations (m, bn, kt); date format; fiscal or calendar years; rounding.
10. **Naming and defined terms**: first-mention format (full name with a short form in brackets); the form used after that; acronym policy; how the client and its assets are named.
11. **Voice and tone**: first or third person; how the team's own judgement is attributed ("our analysis indicates", "in-house analysis forecasts"); how third-party claims are attributed ("the company has stated"); how scope limits are stated ("has not been reviewed as part of this work"); hedging level; policy on promotional adjectives and intensifiers.
12. **Banned words and constructions**: each banned word with a preferred replacement where one exists; banned sentence patterns written as patterns ("This is not X, it is Y").
13. **Sources and footnotes**: citation format on slides; footnote markers; how own calculations are labelled.
14. **Personal preferences**: anything else the user wants applied.

## Output skill

The generated skill is model-invoked, so its description stays loaded in every chat: keep it to two sentences, front-loaded with what it holds, then the branches that should fire it.

```
---
name: powerpoint-knowledge-context
description: House rules for slides and report text: fonts, colours, layout, charts, tables, diagrams, spelling, numbers, tone and banned words. Apply whenever writing, editing, formatting, building or reviewing slides, exhibits or report prose.
---

# House rules

These are the house rules. They rank below an instruction in the current request and below the project brief, and above every default in other skills. Where a rule here conflicts with another skill's default, this rule applies.

Updated: [date]

## Typography
- Titles: [font], [size] pt, [weight], sentence case.
- [one line per rule]

## [Next category with confirmed rules]
- [rule, with an example where the form is not self-evident]
```

Write one line per rule, in the category order above, using the category names as headings. Banned words go in a single comma-separated line, followed by one line per banned construction. Keep the body to the rules themselves: their sources, counts and the interview stay out of the file.
