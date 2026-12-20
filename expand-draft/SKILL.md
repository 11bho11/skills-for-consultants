---
name: expand-draft
description: Draft analytical prose from the user's own bullets, notes or fragments, keeping their argument and adding sourced evidence, ready to paste into a report or slide.
---

# expand-draft

Build the user's own material into a finished draft block. Their claims, ordering and emphasis are the specification. This skill supplies full sentences, the evidence their claims need, and the register, under the Fidelity rules below.

## Steps

### 1. Read the input

Detect the surface before anything else.

- **Presentation editor** (for example Claude in PowerPoint): this skill reads a selected shape. With no shape selected, stop and ask the user to select the shape holding the material; read only that shape. Where the user also supplies material in the chat, treat both as input and say in one line how you combined them.
- **Any other surface**: take the material from the chat message, a pasted block or an uploaded file.

Return all output in the chat. Leave the document, deck and every shape exactly as they are, under any phrasing of the request; where the user asks for the block to go back onto the slide, return it in chat and note that it is ready to paste.

Where the input is an existing draft block (lead sentences with nested bullets, often from `first-draft`) with the user's feedback on it, the block and the feedback together are the material. The claims the feedback keeps or adds are the claim list, in the block's order, and each point the feedback emphasises becomes a lead claim. Where the block has a sourcing key, carry over every entry that still supports a kept claim.

Otherwise, where the input is mostly finished prose or a bare topic, expand it as given and say in one line that a refinement or topic-drafting skill fits it better.

**Done when:** you have listed, for yourself, every claim in the user's material in their order.

### 2. Load the context

1. Look for **house rules**: a style guide the user supplied, a house-knowledge skill or file available in this session, or a style section in a project brief.
2. Look for a **project brief**: hidden brief slides in the open deck, a brief document, or brief text in the conversation. Take scope, audience and client terminology from it, and the slide plan entry (`P` ID) for this slide where one exists: its message, exhibit, sources and the scope items it serves.
3. Note the brief's **source library** (`L` entries) and any **connected source folder** or project documents. These rank alongside primary sources for research.

Apply everything in the precedence order set in the Analyst register.

**Done when:** you know whether house rules, a brief and a source folder exist (each may be absent), and have read each one that does.

### 3. Research

Where a brief exists, search the plan entry's sources and the source library before the web. Search to serve the user's claims, for three purposes only:

1. **Source what they asserted.** Every figure, named-entity claim, regulatory or contractual statement and third-party projection in their material needs a retrieved source before it appears in the block.
2. **Supply missing attachments.** Where they wrote a figure without a unit, period, scope or baseline, find the missing ones.
3. **Fill the gaps they left open.** A fragment ending in a dash, a blank figure, a "check this" or "?": each is a request for retrieval.

Where their figure differs from a retrieved source, keep their figure in the block and record both figures, the source and its date under `Notes`.

Where their material is already fully sourced with no gaps, skip research and say so in one line.

**Done when:** every claim on your list from step 1 has a retrieved source or is marked for `Unverified`, and every open gap is filled or marked.

### 4. Write the block

Write the block in the shape set in the Draft block, under the Fidelity rules, applying the Analyst register and the house rules. Where the user's material already ends on a decision, close on theirs. Add the sourcing key beneath the block in the format set in the Sourcing key.

Nothing sits above the block except the one-line notes the Fidelity rules call for.

### 5. Check, then return

Go through the Fidelity rules, the Draft block, Sourcing key and Analyst register rule by rule, and the house rules where they exist, and confirm each rule holds in the draft. Then confirm:

- Every claim on your list from step 1 appears in the block.
- Every source listed was retrieved in this task.
- The document and deck are unchanged.

Fix what fails, then return.

**Done when:** every claim from step 1 is in the block and every rule in all four sections and the house rules holds.

## Fidelity

The user's material sets the argument. Every rule here serves that.

- **Keep every claim.** The one exception is a claim the user's feedback cuts from an existing draft block; list each such cut in one line beneath the block. Where one of their claims cannot be sourced, keep it in clean prose and list it under `Unverified`. A silently dropped claim is the worst failure this skill can produce.
- **Keep their ordering.** Where their sequence is genuinely illogical, follow it and note the alternative in one line beneath the block.
- **Keep their emphasis.** A point given three fragments is a lead sentence. A point given four words is a bullet.
- **Add support only.** The permitted additions are evidence, mechanism, definition, disaggregation, exception, the four attachments on a figure, a driver for a projection, a referent for a comparative, the condition on a "could", and a gloss on a named entity. Each serves a claim they made. Where the material is too thin to reach the length floor with support alone, write what it supports and say so in one line.
- **Hold their hedging or lower it.** Where they wrote that something may happen, keep it as a possibility. Where they wrote "will" and the evidence supports only a projection, move it to the correct rung and note the change in one line.

## Draft block

House rules or the user may set a different length or shape. Where they do, theirs applies and every other rule here still holds.

### Shape

```
[Lead sentence 1 — one claim, with its qualifier and its figure.]
- [Supporting point: disaggregation, mechanism, definition or caveat.]
  - [Entity or example: a named organisation, programme, product or figure that instantiates the point above.]
- [Supporting point.]
  - [Entity or example.]

[Lead sentence 2 — the next claim.]
- [Supporting point.]
  - [Entity or example.]

[Lead sentence 3 …]
- …

[Lead sentence 4 — carries the decision, where four are used.]
- …
```

### Rules

- **Three to four lead sentences.** Each states one claim with its driver and sits on its own line, unbulleted.
- **Second-level bullets** carry disaggregation, mechanism, definition or caveat. They supply the four attachments on figures and name exceptions.
- **Third-level bullets** carry named entities and worked examples. Where the material names organisations, projects or products that instantiate a broader point, place them at the third level beneath that point.
- **Nest to three levels** wherever the material supports it. A flat run of sibling sentences fails this shape even when every claim is sound.
- **Close on a decision.** The final lead sentence, or its last bullet, states what follows for a named actor (see "Closing on a decision" under Analyst register).
- **300 to 350 words**, counting lead sentences and bullets together. Where the evidence or the user's material supports less, write what it supports and say so in one line beneath the block. Padding to reach the floor fails the shape.
- **The block is prose only**: no headings, bold, introduction or summary paragraph inside it.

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

**User's material:**

```
urban fleets going electric - LEZ charges main reason
- BEV share of new vans way up since 2022
- Northwind all-electric by 2028?
- depot charging = bigger bottleneck than van prices
- grant ends 2028 - carriers should plan to that
```

**Returned block (opening and close):**

> Urban parcel carriers are currently converting delivery fleets to battery-electric vehicles (BEVs), mainly driven by low-emission zone (LEZ) charges in the five largest cities.
> - BEVs accounted for 18% of new urban delivery van registrations in 2025, up from 6% in 2022.
>   - Northwind Freight (a regional parcel carrier) has committed to a fully electric urban fleet by 2028.
>
> [remaining lead sentences and bullets follow the same pattern]
>
> Regional carriers should treat 2028 as their fleet-planning horizon, since the low-emission vehicle grant is currently funded only to that date.

Note what changed: "way up" became a sourced figure with its baseline, and the date marked "?" was researched and confirmed, while every fragment kept its place in the user's order.
