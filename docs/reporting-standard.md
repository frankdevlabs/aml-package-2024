# Reporting standard — how the status pages are written

The spec for [`STATUS.md`](../STATUS.md) and the pages in `docs/`. The trackers in this family share one principle:
**current state first, history elsewhere**. A reader must be able to see where the file stands in one screen, without
reading how it got there. [`STATUS.template.md`](../STATUS.template.md) is the blank copy.

This file is **adopted**, so it uses the **post-adoption profile**: the actors are those who fill in and apply the law, not
those who negotiated it.

## Writing rules

1. **Current state first.** The first sentence of every field, section and page says what is true now.
2. **One or two sentences per field.** Key fact in bold, then the date, then the links.
3. **Replace, do not append.** New information overwrites the old. No "update:", no chains of dates, no "previously".
4. **History has its own place.** The superseded state moves to [`TIMELINE.md`](../TIMELINE.md) or to `## History` at the bottom of the page.
5. **Remove expectations once they are met or missed.** "Expected in Q3" does not survive Q3.
6. **Event date, not detection date.** Use the date on the document. The day the tracker noticed it belongs in `docs/triage/`.
7. **Mark what is not confirmed:** "reported, not confirmed", with the source.
8. **No provenance stories.** How a document was found or downloaded belongs in the register or in `docs/triage/`.
9. **Say what is not decided.** "No date set" and "none adopted" are useful facts.
10. **Plain words, short sentences.** Explain an abbreviation on first use. One fact per bullet.
11. **Same claim, same words.** The status line in `README.md`, `STATUS.md` and `docs/summary.md` must agree.

## What goes where

| Place | Holds |
|---|---|
| [`STATUS.md`](../STATUS.md) | Now, in one screen |
| [`TIMELINE.md`](../TIMELINE.md) | Every dated event, with a source |
| [`docs/amla-pipeline.md`](amla-pipeline.md) | Every AMLA instrument, one table per stage |
| [`docs/netherlands.md`](netherlands.md) | The Dutch bill, options, supervisors |
| [`docs/provisions/`](provisions/) | One page per tracked change |
| [`docs/what-changed.md`](what-changed.md) | The full comparison; `STATUS.md` holds the headline rows |
| [`docs/fault-lines.md`](fault-lines.md) | What is contested, by whom, why it matters |
| [`docs/triage/`](triage/) | How a tracker finding was judged |

## `STATUS.md`: fixed section order

1. `# Status snapshot — …` with the **dashboard table** and the not-legal-advice note
2. `## One-line status`: at most three lines, ending with a link to `TIMELINE.md`
3. `## Where each institution stands`
4. `## Next milestones to watch`
5. `## What changed in the latest text vs earlier reporting`

**Dashboard.** Six rows: **Instruments** · **Status** · **Legal basis** · **Applies / transposes from** ·
**Latest live workstream** · **As of**.

**Institutions.** One block each for the **Commission** (adopts Level 2), **AMLA** (drafts Level 2 and 3, future supervisor) and the
**Netherlands** (transposition and national supervisors), always with the same five fields:

- **Stage** — where this actor is now
- **Latest act** — its newest document or event, with links
- **Owner** — who is responsible
- **Position** — its stance in one line
- **Next** — its next expected step

Advisory bodies follow in a table: `Body | Latest act (date) | Position`.

**Milestones.** Forward-looking only, one line each, date in bold at the start. Remove a line once it has happened and add the event to
`TIMELINE.md`.

**What changed.** Two tables: **current law → adopted package**, and **consulted draft → AMLA final text**. Never put a rule that is
current law in the column for the new text. Link the provision to its page and the text to its extract.

## Provision pages: fixed shape

`**Tracked because:**` one sentence → `## Where it stands` (a bullet per actor) → `## Current law` → `## Adopted text` → sections on
detail or the Netherlands → `## Status` → `## Open questions` → `## History`.

## Headings and columns that scripts read

Keep these exactly as they are. The deadline radar and the daily tracker look for them.

- `## Next milestones to watch`, with unchecked `- [ ]` items and full dates (`25 February 2027`).
  Never put a **past** date in an open milestone, not even as provenance: the script reads it as an overdue deadline
- the dashboard row `| **As of** | **DD Month YYYY** (= …) |`
- in the pipeline, `## Consultation status table` with the columns `Instrument`, `Closes` and `Status`; open rows say **Open**
- explicit anchors (`<a id="…">`), because other pages link to them

## Linking

- **Internal** link first: a `docs/` page or an `extracts/` anchor, otherwise the row in [`sources/README.md`](../sources/README.md).
  Relative paths only. Do not link to a page inside a PDF; GitHub cannot open it there.
- **External** link second: the authoritative URL from [`data/documents.yaml`](../data/documents.yaml). Do not invent URLs.
- CI checks links with lychee; hosts that block bots are listed in [`lychee.toml`](../lychee.toml).

## "As of"

**As of** is the date of `last_run` in [`data/tracker-state.yaml`](../data/tracker-state.yaml). The daily tracker keeps it in sync. It
says when the sources were last checked, **not** that the text was reviewed that day.

## Where each update lands

| New information | `STATUS.md` | Also update |
|---|---|---|
| AMLA opens a consultation | AMLA **Latest act**; milestones for the hearing and the closing date | pipeline (open table), `extracts/amla/`, `positions.csv`, `TIMELINE.md` |
| A consultation closes | AMLA **Stage**; remove the milestone | pipeline (closed table), `positions.csv` |
| AMLA publishes a final text | AMLA **Latest act**; Commission **Stage**; second what-changed table | pipeline, `_final.md` extract, provision page, `what-changed.md`, `positions.csv`, `TIMELINE.md` |
| The Commission adopts a standard | Dashboard; Commission **Stage** and **Latest act** | pipeline, instrument digest, application dates, `TIMELINE.md` |
| A step in the Dutch bill | Netherlands **Stage**, **Latest act**, **Next** | `netherlands.md`, `sources/README.md`, `TIMELINE.md` |
| An opinion or position | Advisory table | `stakeholders.md` or `fault-lines.md` |

Any change to a count or a stage: check `README.md` and `docs/summary.md` too.
