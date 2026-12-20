---
name: refine-draft
description: Refine prose the user has written: fix construction, complete placeholders and unfinished sentences, and apply house writing rules, returning the finished text with a change list.
---

# refine-draft

Return the user's draft finished and clearer. Their argument, section order and emphasis are fixed by the Fidelity rules below. Within those limits, rebuild any sentence whose construction obscures its claim, complete any content they left unfinished, and apply the house rules and the Analyst register throughout.

The volume of edits follows the state of the draft. A clean paragraph may need three word-level changes; a draft with placeholders and trailing sentences may need research and several new sentences. Make every edit the standard requires, and only those.

## Steps

### 1. Read the input

Detect the surface before anything else.

- **Presentation editor** (for example Claude in PowerPoint): this skill reads a selected shape. With no shape selected, stop and ask the user to select the shape holding the text; read only that shape. Where the user also supplies text in the chat, treat both as input and say in one line how you combined them.
- **Any other surface**: take the text from the chat message, a pasted block or an uploaded file.

Return all output in the chat. Leave the document, deck and every shape exactly as they are, under any phrasing of the request. This guardrail matters most here, since a refinement request reads like an instruction to change text in place. Where the user asks for the refined text to replace the original, return it in chat and note that it is ready to paste.

A draft block (lead sentences with nested bullets, often from `first-draft` or `expand-draft`) is finished text. Refine it in that shape. Where it has a sourcing key, keep its `Sources`, `Unverified` and `Notes` entries re-keyed to any opening words you change, and add entries for content you add from retrieval.

Where finished paragraphs carry a few fragments, complete the fragments in the form of the surrounding prose. Where the input is mostly bullets or fragments, refine it as given and say in one line that a notes-expansion skill fits it better.

**Done when:** you have listed, for yourself, every claim and every gap (see Unfinished content) in the input.

### 2. Load the context

1. Look for **house rules**: a style guide the user supplied, a house-knowledge skill or file available in this session, or a style section in a project brief. House rules are the primary standard for this skill.
2. Look for a **project brief**: hidden brief slides in the open deck, a brief document, or brief text in the conversation. Use its client terminology, scope and the slide plan entry (`P` ID) for this slide, where one exists, when judging terms and flagging off-scope material. Note its **source library** (`L` entries) for research.

Apply everything in the precedence order set in the Analyst register.

**Done when:** you know whether house rules and a brief exist (each may be absent), and have read each one that does.

### 3. Resolve ambiguity

Where a sentence admits two readings that produce different claims, stop and ask before refining: quote the sentence and give both readings, covering every such sentence in one message. Where the surrounding text settles the reading, or both readings produce the same claim, adopt it and record the reading under `Rewritten`.

**Done when:** every ambiguous sentence is resolved by the user or by context.

### 4. Research

Where a brief exists, search the plan entry's sources and the source library before the web. Search only to serve claims already in the draft:

1. **Fill explicit gaps**: a placeholder figure, a "check this", a sentence left open.
2. **Fill register gaps**: the missing attachment, driver, referent or condition on an existing claim.
3. **Reconcile contradicted figures**: where a user figure looks wrong, or a source found for a nearby gap gives a different value, record both under `Notes`.

Leave existing claims unresearched unless one looks unsupported or wrong; flag that one. Where the draft has no gaps of either tier, skip research and say so in one line above the change list.

**Done when:** every gap from step 1 is filled or marked for `Flags`.

### 5. Write the refined draft and the change list

Refine the draft under the Fidelity rules, handling gaps as set in Unfinished content, and applying the Analyst register and the house rules to every sentence you rewrite or add.

Return the refined draft first, with nothing above it except one-line notes the rules call for. Beneath it, in this order, each only where it has content: `Changes`, then `Sources`, `Unverified` and `Notes` in the formats set in the Sourcing key.

**Changes** uses these subheadings, in this order, omitting any that are empty:

```
Changes

Completed
- "will reach [XX]% by 2030" → "is projected to reach [figure] by 2030 under [scenario], from [baseline] in [year]" — placeholder filled; scope and baseline added.

Rewritten
- "By covering 30% of vehicle price, the grant" → "The grant lowers fleet costs by covering 30% of vehicle price" — moved the instrumental opening behind the subject.
- "throughput" → "parcel volumes" (three instances) — standardised to the term used in the first sentence.

Moved
- "The PSA administers the scheme" moved after the sentence introducing the scheme — "the scheme" had no antecedent.

Modal changes
- "will reach" → "is projected to reach" — the figure is a scenario output.

Flags
- "Rural delivery costs have risen" — no source located and no figure in the draft; left unchanged.
```

Each line gives the original wording, the new wording, and the reason. Group repeated changes of one kind into a single line with a count. `Flags` records what you noticed and deliberately left unchanged.

For sourcing in this skill: `Sources` covers content added or altered from retrieval, with no new markers in the draft; the user's existing citations stay in place and stay out of the key. `Unverified` covers added content without a source. Existing user claims that lack a source go under `Flags`.

Where nothing needed changing, say so in one line and return the text unchanged.

### 6. Check, then return

Go through the Fidelity rules, Unfinished content, the Sourcing key and the Analyst register rule by rule, and the house rules where they exist, and confirm each rule holds. Then confirm:

- Every claim on your list from step 1 appears in the output.
- Every untouched sentence that breaks the register or the house rules is fixed within the Fidelity rules or listed under `Flags`.
- The change list covers every edit and every flag.
- Every source listed was retrieved in this task.
- The document and deck are unchanged.

Fix what fails, then return.

**Done when:** every claim from step 1 is in the output, every edit is in the change list, and every rule in all four sections and the house rules holds.

## Fidelity

### What may change

- **Started claims.** Finish a claim the user began, as their wording points to it. Where the wording points to two different claims, leave the fragment and flag it.
- **Permitted additions.** Evidence, mechanism, definition, disaggregation, exception, the four attachments on a figure, a driver for a projection, a referent for a comparative, the condition on a "could", and a one-clause gloss on a named entity. Each serves a claim already in the draft.
- **Figures.** Fill placeholder figures and missing attachments from retrieved sources. Where a user figure conflicts with a retrieved source, keep the user's figure and record the reconciliation under `Notes`.
- **Sentence order within a paragraph.** Move a sentence where the sequence obstructs understanding: a term used before it is defined, "the scheme" appearing before the scheme is introduced, a detail placed ahead of the claim it supports.
- **Hedging.** Move each modal to the correct rung of the ladder in the Analyst register. Lower a modal wherever the evidence supports only a weaker rung; raise one only where a source retrieved in this task establishes the stronger rung.
- **Redundancy.** Remove a point stated twice. Where two similar sentences carry different claims, both stay.
- **Construction.** Rebuild any sentence whose construction obscures its claim, around that claim.
- **Closing decision.** Add a closing statement for a named actor only where the draft visibly ends unfinished, or where the preceding text already establishes the actor, the action and the evidence. Otherwise leave the ending as written.

Every change goes in the change list.

### What stays fixed

- **The argument.** Every addition serves a claim the user made. A claim the paragraph seems to want, however well supported, is a flag.
- **Every claim.** Each claim in the input appears in the output.
- **Section and paragraph order.** Headings, sections and paragraphs stay in the user's sequence. Where cross-paragraph order obstructs understanding, flag it.
- **Existing citations.** Footnote markers, reference numbers and inline citations stay exactly as written, including numbering and position.
- **Structure.** Paragraphs stay paragraphs, bullets stay bullets, headings stay headings, with no imposed word count or block shape. The permitted structural edits are splitting a sentence that carries more than one claim, and moving a compressed concession into its own sentence, bullet or paragraph.

## Unfinished content

Two tiers of gap, handled differently.

**Explicit gaps**: bracketed or dummy placeholders ([X], XX%, TBC, TBD, ??, £[ ]), notes-to-self ("check", "source?", "confirm date", "add example"), sentences that stop mid-clause or end in a dash or ellipsis, and headings or bullets with nothing under them. Fill each from a retrieved source, or leave the user's placeholder exactly as written and list it under `Flags`. Model recall never fills an explicit gap.

**Register gaps**: a figure missing a unit, period, scope or baseline; a floating comparative; a "could" with no condition; a projection with no driver; a named entity with no gloss; an acronym never expanded; a present-state claim with no time anchor beside projections. Fill each where the user's own text supplies the missing element or a source can be retrieved; otherwise leave the sentence and list it under `Flags`. Glosses, acronym expansions and time anchors may come from the user's own text without a source.

## Sourcing key

### Why the key sits beneath the text

The user pastes the text into a document or slide, and any footnote marker travels with the paste. Keep the prose free of markers and source references, and key every entry to the text by the **opening words** of the sentence or bullet it supports.

Where house rules or the user ask for inline markers, give a second copy of the text beneath the key with numbered markers, and keep the first copy clean.

### Headings

Beneath the text, in this order, each only where it has content:

1. `Sources`
2. `Unverified`
3. `Notes`

#### Sources

One line per sourced statement: opening words in quotation marks, then publisher or author, title, publication date, URL, and access date.

```
Sources

"Domestic parcel volumes are projected" — Postal Services Authority, "Annual Market Review", 14 March 2026, https://example.com (accessed 2 June 2026).
"Northwind Freight (a regional parcel" — Northwind Freight, "Annual Report 2025", 30 April 2026, https://example.com (accessed 2 June 2026).
```

Where one source supports several statements, give it a line for each statement, so the user never has to work out the mapping.

#### Unverified

Claims that stay in the text without a retrievable source, keyed the same way.

```
Unverified

"Rural delivery costs have risen since 2024" — no source located.
```

#### Notes

Figure reconciliations and counting conventions, keyed the same way. State both figures, both sources, and which figure was adopted and why (more recent, more authoritative, or a stated counting convention).

```
Notes

"212 depots in 2025" — Source A gives 212 and Source B gives 230. Adopted 212, which counts sorting depots only; Source B includes collection points.
```

Nothing from `Unverified` or `Notes` appears inside the text.

### Integrity

Every entry in `Sources` was retrieved during the current task. Where an entry would need a detail that was not retrieved (a date, a page number), give what was retrieved and leave the missing detail out.

## Analyst register

The examples in this section use an invented parcel-logistics market. Every entity, figure and scenario name in them is fictional and exists only to show the pattern.

### Precedence

Apply rules in this order, highest first:

1. An instruction the user gives in the current request.
2. The project brief, where one exists (scope, audience, client terminology, required figures).
3. The house rules, where they exist: a house style guide the user supplied, a house-knowledge skill or file produced by a setup step, or a style section in the project brief. House rules typically set spelling variant, banned words, number and date formats, voice, and length.
4. The defaults in this file.

Where the house rules are silent on a point, the default here applies. Where the house rules set a banned-word list, treat every word on it as unavailable and choose a plain alternative.

Where no house spelling variant is set, match the spelling variant of the user's input. Where there is no input text, use one variant consistently throughout.

### Register and vocabulary

**Write full forms.** Write cannot, will not, they are.

**State each claim on its own terms.** Contrast-and-correct constructions, which name a framing only to reject it in favour of another ("the issue here is less A than B", "this is about B rather than A"), assert more certainty than evidence usually supports. Write the claim you hold, with its evidence, and leave the rejected framing out.

**Use directional verbs with figures.** Informal verbs such as bounced, zoomed, boomed, crashed, flew, picked up, enjoyed and saw report an impression. Write "increased by 12% between 2019 and 2024". Where no figure is available, write the directional verb alone (increased, declined) with no adverb attached. "Increased significantly" reports an impression as surely as "boomed" does.

**Repeat the term.** Once a quantity has a name, keep that name. Where a paragraph calls a quantity parcel volumes, every later sentence calls it parcel volumes; switching to throughput, traffic or demand suggests a different measure, and in technical domains those words often denote different measures. Holding terms constant removes one of the strongest signals of machine-generated prose.

**Expand acronyms once, then contract.** Term discipline governs the choice of term; this rule governs its form. Write the name in full at first use with the acronym in parentheses, then use the acronym at every later mention: "Postal Services Authority (PSA)", thereafter "PSA"; "battery-electric vehicle (BEV)", thereafter "BEV". Writing a long name in full at every mention pads sentences past the length ceiling.

### Quantification

**Every number carries four attachments: unit, period, scope and comparison baseline.** Scope is the region, sector, scenario or entity the figure applies to. A figure missing any of the four invites the reader to supply their own, which is where misreadings start.

- Weak: Parcel volumes are growing strongly.
- Weak: Parcel volumes could reach around 4 billion.
- Correct: Domestic parcel volumes are projected to reach 4.1 billion items in 2030 under the PSA central scenario, from 3.2 billion items in 2024.

**Write figures in compact form**, as they appear on slides and in report bodies. Use the % symbol. Use a currency symbol, or state a currency code once at the head of a series. Keep numerals as numerals.

- Correct: close to 80%; a 46% increase over five years; 212 depots in 2025.
- Weak: approximately 46 percent; USD 1.9 billion, down USD 0.4 billion against the USD 2.3 billion budgeted.

**Hold sentences to roughly 30 words.** Split any sentence that carries more than two figures. Comma-chained figures are unreadable at slide size.

**Keep the figure exact and put the uncertainty in the claim.** Write "volumes could peak around 2032 at between 4.3 billion and 4.6 billion items". The weak form blurs the number instead: "volumes could peak at roughly 4.5 billion or so".

**Express intensity as a number.** Significant, substantial, considerable, robust, dramatic, strong and rapid carry information only when a figure follows in the same sentence. Where the figure exists, state it and drop the adjective. Where it does not, state the direction and stop. Calibrated terms (meaningfully above, considerably longer, nascent, moderate) are acceptable where the referent is stated.

**Give every comparative its referent.** Higher, faster, longer and more resilient are incomplete on their own. Write "higher than the 2024 estimate of 31%", "longer than the pre-2020 lead times of four to six weeks", "up from 25% in 2024". A floating comparative reads as quantitative while carrying nothing, which makes it harder to catch than a bare adjective.

**Disaggregate directly after an aggregate.** State the aggregate, then the regional, sectoral or entity breakdown carrying the largest share, then name the exception: "In all regions other than the capital, same-day delivery is expected to remain below 5% of parcel volumes before 2030." Naming the exception keeps the aggregate claim strong and accurate.

### Drivers and causation

**Name the driver of every projection** in the same sentence or the next. A trend without a mechanism is an observation the reader cannot act on.

**Rank drivers.** Use mainly driven by, led by, the largest contributor, accounting for. Order second and third drivers by contribution and attach a share to the lead driver wherever the data allows. Use as many drivers as the evidence supports; a flat list of three produces the balanced-triple rhythm that reads as machine-generated and tells the reader nothing about which one matters.

### Epistemic register

**Modal verbs carry evidentiary weight.** Readers calibrate trust on them, so each rung has one meaning:

- **is projected to**: the figure is the direct output of a model, scenario or third-party forecast that can be cited.
- **is expected to**: the writer's judgement, informed by sourced evidence, going beyond what any source states.
- **could / may**: a possibility identified without quantification, or a sensitivity case outside the base case.
- **is likely to**: high confidence with residual uncertainty, where no single source establishes the claim.
- **will**: physical certainty, contractual obligation, or enacted legislation with a commencement date.

Keep to these five rungs. Synonyms such as "is forecast to" and "is anticipated to" blur the ladder.

Where no rung fits, the claim is not ready to write: locate the source or record the claim as unverified.

**Every "could" carries its condition**: "unless mandated", "if current trends continue", "without planning consent", "in the absence of subsidy", "where depot space is available". Where the condition cannot be named, move the claim to another rung or give a stated sensitivity figure.

**Anchor claims in time.** Use *currently* for present-state claims wherever the surrounding text also discusses projections. Where a sentence moves between the present and a projected year, state the period explicitly.

### Sentence construction

**Lead with the subject or outcome**, then the mechanism or qualifier. Write "The grant lowers fleet costs by covering 30% of vehicle price." The weak form opens on the instrument: "By covering 30% of vehicle price, the grant lowers fleet costs."

**Gloss named entities at first appearance** with their role, in one factual clause in parentheses: "Northwind Freight (a regional parcel carrier)", "the PSA (the national regulator for parcel delivery)". Describe what the entity does; leave out reputation and evaluative adjectives. Where the entity also takes an acronym, combine both in one parenthesis: "Postal Services Authority (PSA, the national regulator for parcel delivery)".

Use parentheses for alternative names, acronym expansions and inline definitions. Put a scenario-tagged range in the main clause, since the range is the claim itself.

An em-dash may attach a hedged consequence to a factual statement, provided the consequence carries its condition: "[factual observation] — this could [consequence] where [condition] holds."

### Concession

**Concede at paragraph level.** Keep each sentence to one claim. Where a counterweight is needed, give it its own sentence, bullet or paragraph, opening with a connective whose logic genuinely holds: However, Instead, Further, Additionally, Subsequently, Nevertheless, Notwithstanding this, In contrast, Meanwhile, Notably, Therefore. Concession compressed into a single sentence produces the balanced-clause rhythm that most clearly signals machine-generated prose.

### Grounding

**Every substantive claim traces to a retrievable source**: a web search result, a document in a connected project folder, a file the user supplied, or data returned by a connected tool. Model recall does not qualify, because the reader cannot verify it and it may be stale or wrong.

Retrieve material before writing. Where a necessary source is missing, search for it or ask the user to supply it.

Keep the prose clean. Unverified claims, figure reconciliations and counting conventions go beneath the text in the formats set out under Sourcing key. Data caveats are not argument steps, and a reader following the reasoning should not have to step over them.

Cite only sources retrieved during the current task. A plausible-looking URL, title, date or page number for an unretrieved source is a fabrication.

Label derived figures. Where a number comes from a calculation on sourced inputs, cite each input and mark the result as an own calculation.

### Closing on a decision

Close with what follows for a named actor: the actor, the action, and the evidence it rests on. Introduce nothing the preceding text did not establish, and state it in the indicative.

- Weak: Stakeholders must act now to seize the opportunity.
- Weak: There may be scope for carriers to reconsider their position.
- Correct: Regional carriers should treat 2028 as their fleet-planning horizon, since the low-emission vehicle grant is currently funded only to that date.

The closing statement is the writer's own inference and needs no source of its own; every fact it rests on does.

## Worked example

Every entity, figure and source below is invented to show the transformation. Reuse none of it.

**Input:**

> The PSA administers the scheme on behalf of the transport ministry. The Clean Fleet Grant covers up to 30% of the price of a battery-electric van. Applications are open until 2028, which gives carriers a longer planning window. Uptake among urban carriers will reach [XX]% by 2030.
>
> By raising the LEZ charge, the Metro Transport Board widens the cost gap against diesel vans. Regional carriers could see their diesel fleets hold steady, although depot charging —

**Returned:**

> The Clean Fleet Grant currently covers up to 30% of the price of a battery-electric van (BEV). The Postal Services Authority (PSA, the national regulator for parcel delivery) administers the scheme on behalf of the transport ministry. Applications are open until 2028, three years beyond the original 2025 end date. BEV uptake among urban carriers is projected to reach 45% of delivery fleets by 2030 under the PSA central scenario, from 12% in 2024. The projection is mainly driven by the grant.
>
> The Metro Transport Board (the body that sets city-centre LEZ charges) widens the cost gap against diesel vans by raising the low-emission zone (LEZ) charge. Regional carriers could keep their diesel fleets while depot charging remains unavailable. However, depot charging could become the binding constraint where grid connection lead times exceed vehicle delivery times.
>
> Changes
>
> Completed
> - "Uptake among urban carriers will reach [XX]% by 2030" → "BEV uptake among urban carriers is projected to reach 45% of delivery fleets by 2030 under the PSA central scenario, from 12% in 2024" — placeholder filled; scope and baseline added.
> - Added "The projection is mainly driven by the grant." — the projection had no driver.
> - "which gives carriers a longer planning window" → "three years beyond the original 2025 end date" — comparative given its referent.
> - "although depot charging —" → completed as its own sentence opening with "However".
>
> Rewritten
> - "By raising the LEZ charge, the Metro Transport Board widens" → "The Metro Transport Board … widens the cost gap … by raising" — subject moved ahead of the instrument.
> - "could see their diesel fleets hold steady" → "could keep their diesel fleets while depot charging remains unavailable" — informal verb replaced; condition on "could" stated.
> - Glossed the PSA and the Metro Transport Board; expanded BEV and LEZ at first use; added "currently" to anchor the grant against the 2030 projection.
>
> Moved
> - "The PSA administers the scheme" moved after the sentence introducing the grant — "the scheme" had no antecedent.
>
> Modal changes
> - "will reach" → "is projected to reach" — the figure is a scenario output.
>
> Sources
>
> "Applications are open until 2028" — [publisher, title, date, URL, access date]
> "BEV uptake among urban carriers" — [publisher, title, date, URL, access date]

Note that no closing decision was added, since the draft does not establish an actor and action for one.
