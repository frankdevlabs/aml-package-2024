<!-- ============================================================================
     STATUS.template.md — blank one-screen snapshot, POST-ADOPTION profile.
     Copy to STATUS.md and fill in the <PLACEHOLDERS>. Spec: docs/reporting-standard.md.

     Keep the section order, the headings and the five fields per institution.
     Current state first, 1-2 sentences per field. Replace fields, do not append.
     History goes to TIMELINE.md. Relative links only inside the repo.
     ============================================================================ -->

# Status snapshot — <FILE-TITLE>

| Field | Value |
|---|---|
| **Instruments** | **<SHORT NAME>** (<Reg/Dir (EU) nnnn/nnnn>, linked to EUR-Lex) — [digests](docs/instruments/) |
| **Status** | **<Adopted and in force>** (<OJ reference, date>). <What still moves, in one sentence> |
| **Legal basis** | <TFEU article> |
| **Applies / transposes from** | **<DD Month YYYY>**; <staggered dates> |
| **Latest live workstream** | <n with the Commission, n published, n open> — [pipeline](<internal>) |
| **As of** | **<DD Month YYYY>** (= `data/tracker-state.yaml` `last_run`) |

> Living snapshot — **not legal advice** ([`DISCLAIMER.md`](DISCLAIMER.md)). <Where the facts come from, in one or two sentences.>

## One-line status

<!-- At most three lines. Use the same sentence in README.md. -->
<status>. History: [`TIMELINE.md`](TIMELINE.md).

## Where each institution stands

### European Commission — adopts the Level-2 acts
- **Stage:** <where it is now>
- **Latest act:** <newest document or event, date> — [internal](<path>) · [source](<url>)
- **Owner:** <DG>
- **Position:** <stance in one line>
- **Next:** <next expected step, or "no date set">

### <EU authority> — <role>
- **Stage:** <…>
- **Latest act:** <…>
- **Owner:** <…>
- **Position:** <…>
- **Next:** <…>

### <Member State> — transposition and national supervisors
- **Stage:** <…>
- **Latest act:** <…>
- **Owner:** <…>
- **Position:** <…>
- **Next:** <…>

### Advisory bodies & Member States

| Body | Latest act (date) | Position |
|---|---|---|
| **<body>** | <act, date> — [internal](<path>) · [source](<url>) | <stance in one line> |

## Next milestones to watch

<!-- Forward-looking only. Keep this heading verbatim: scripts read it. -->

- [ ] **<DD Month YYYY>** — <event>.
- [ ] **<undated event>**; no date set.

Resolved milestones are in [`TIMELINE.md`](TIMELINE.md).

## What changed in the latest text vs earlier reporting

| Provision | Current law | Adopted text |
|---|---|---|
| [**<provision>**](docs/provisions/<slug>.md) | <current law> | <adopted rule> |

| Standard | Consulted draft | Final text |
|---|---|---|
| [**<standard>**](docs/provisions/<slug>.md) | <draft> | <final> — [text](<extract#anchor>) |

**Full diff:** [`docs/what-changed.md`](docs/what-changed.md).
