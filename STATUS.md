# Status snapshot — EU AML Package (AMLR / AMLA / AMLD6)

| Field | Value |
|---|---|
| **Instruments** | **AMLR** (Reg (EU) [2024/1624](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng)) · **AMLA** (Reg (EU) [2024/1620](https://eur-lex.europa.eu/eli/reg/2024/1620/oj/eng)) · **AMLD6** (Dir (EU) [2024/1640](https://eur-lex.europa.eu/eli/dir/2024/1640/oj/eng)) — [digests](docs/instruments/) |
| **Status** | **Adopted and in force** (OJ L, 19 Jun 2024). What still moves is the detail: AMLA's standards and guidelines, and national transposition |
| **Legal basis** | Article 114 TFEU (all three) |
| **Applies / transposes from** | **10 July 2027** (AMLR, and AMLD6's general deadline); football agents and clubs from **10 July 2029**. AMLA operational since 1 July 2025 |
| **Latest live workstream** | AMLA pipeline: **13 final drafts with the Commission** (none adopted), **2 sets of guidelines published**, **3 consultations open** — [pipeline](docs/amla-pipeline.md) · [what the final texts changed](docs/what-changed.md) |
| **As of** | **25 December 2026** (= `data/tracker-state.yaml` `last_run`) |

> Living snapshot — **not legal advice** ([`DISCLAIMER.md`](DISCLAIMER.md)). The three acts are sourced from
> EUR-Lex, the pipeline from AMLA's [single rulebook tracker](https://www.amla.europa.eu/policy/single-rulebook-tracker_en),
> the Dutch bill from the Tweede Kamer. A final draft RTS or ITS is not law until the Commission adopts it and it
> appears in the Official Journal. Extracts are working transcriptions — verify before relying on them.

## One-line status

The package is **adopted** and applies from **10 July 2027**. AMLA has delivered **15 of its 40 mandates**, but the
**Commission has not adopted any of the 13 draft standards** yet. The Dutch implementation act (**Kamerstuk 37075**)
is before the **Tweede Kamer**. History: [`TIMELINE.md`](TIMELINE.md).

## Where each institution stands

<!-- Post-adoption profile: Commission (adopts Level 2), AMLA (drafts Level 2/3, future supervisor), Netherlands
     (transposition + national supervisors). The co-legislators finished in May 2024 and have no block here.
     Format: docs/reporting-standard.md. Replace fields, do not append to them. -->

### European Commission — adopts the Level-2 acts
- **Stage:** Holds **13 final draft RTS/ITS** from AMLA; **none adopted**.
- **Latest act:** None on an AMLA draft. The last submissions it received are the reporting-format ITS and the cross-border FIU RTS (30 Nov 2026) — [table](docs/amla-pipeline.md#final-drafts-with-the-commission).
- **Owner:** DG FISMA.
- **Position:** Not stated on the individual drafts. By **10 July 2029** it must assess whether some high-risk companies get a lower beneficial-owner threshold, in principle at most 15% (Art 52(2) AMLR) — [provision](docs/provisions/ubo-threshold.md).
- **Next:** Adopts the first delegated or implementing regulation; its OJ date starts the clock for the CDD, business-relationship and group-wide RTS, which apply **six months after entry into force**.

### AMLA — drafts the single rulebook, future direct supervisor
- **Stage:** **15 of 40 mandates delivered**; 3 consultations open, 4 closed and awaiting a final text — [pipeline](docs/amla-pipeline.md).
- **Latest act:** Consultation on the **risk-factors guidelines** (18 Dec 2026, open to 19 Mar 2027 — [extract](extracts/amla/GL-risk-factors-art20-69_consultation-paper.md) · [AMLA](https://www.amla.europa.eu/policy/public-consultations/consultation-draft-guidelines-risk-factors_en)); first two final guidelines on 2 Dec 2026 ([business-wide risk assessment](extracts/amla/GL-business-wide-risk-assessment-art10-4_final.md), [ongoing monitoring](extracts/amla/GL-ongoing-monitoring-art26-5_final.md) · [AMLA](https://www.amla.europa.eu/press-release-amla-publishes-guidelines-assessing-and-monitoring-money-laundering-risks_en)).
- **Owner:** Chair **Bruna Szego**; Executive Director **Nicolas Vasse**; Frankfurt.
- **Position:** The final texts leave more room for a risk-based approach than the drafts did (CDD, group-wide, monitoring) — [draft → final](#what-changed-in-the-latest-text-vs-earlier-reporting).
- **Next:** Final RTS on the non-financial risk profile and supervisory colleges by 31 Mar 2027; selects ~40 entities for direct supervision in 2027, supervises them from **2028** — [provision](docs/provisions/amla-direct-supervision.md).

### Netherlands — transposition and national supervisors
- **Stage:** Bill **37075** (*Implementatiewet ter voorkoming van witwassen en terrorismefinanciering*, Iwt) in **written preparation in the Tweede Kamer**. It replaces the Wwft.
- **Latest act:** **Verslag** of the finance committee, 18 Dec 2026 (37075 nr. 5); bill, explanatory memorandum and Raad van State advice submitted 20 Nov 2026 — [what they say](docs/netherlands.md) · [register](sources/README.md).
- **Owner:** Minister of Financiën, with Justitie en Veiligheid. Supervisors: DNB, AFM, BFT, the local deken, DFEI and the Kansspelautoriteit.
- **Position:** Uses the options for a **€3,000 cash limit**, **EDD for trust service providers** and an exemption for **low-risk gambling** (football: decided later); **does not use** the lower beneficial-owner threshold — [options](docs/netherlands.md#member-state-options). The "lastenluw" claim is [contested](docs/fault-lines.md#1-light-touch-implementation-in-the-netherlands).
- **Next:** *Nota naar aanleiding van het verslag*, then plenary debate; no date set.

### Advisory bodies & Member States

| Body | Latest act (date) | Position |
|---|---|---|
| **EBA** | AML/CFT mandates transferred to AMLA (end-Dec 2025) | Its guidelines stay valid until AMLA replaces them (Art 54(5) AMLAR) |
| **Raad van State (NL)** | Advice W06.26.00123/III (12 Aug 2026) — [points and response](docs/netherlands.md#raad-van-state-advice) | Asked for monitoring of the risk-based approach, discrimination safeguards and a firmer basis for special-category and criminal data |
| **ATR (NL)** | Advice ATR4058 (29 Sep 2025) — [response](docs/netherlands.md#light-touch-implementation-contested) | On several points **not** "lastenluw"; advised against submitting the bill unless amended. The government followed this in part |

## Next milestones to watch

- [ ] **First AMLA standard adopted by the Commission** and published in the OJ; then add the adopted text and compute its application date — [13 candidates](docs/amla-pipeline.md#final-drafts-with-the-commission).
- [ ] **Netherlands — nota naar aanleiding van het verslag** on bill 37075, then the plenary debate — [page](docs/netherlands.md).
- [ ] **12 January 2027** — AMLA hearing on the base-amount guidelines for fines (Art 53(11) AMLD6).
- [ ] **5 February 2027** — AMLA hearing on the risk-factors guidelines (seven AMLR mandates).
- [ ] **10 February 2027** — AMLA hearing on the outsourcing and reliance guidelines (Arts 18(8), 50 AMLR).
- [ ] **25 February 2027** — consultation on the base-amount guidelines closes — [extract](extracts/amla/GL-pecuniary-sanctions-base-amount-art53-11_consultation-paper.md).
- [ ] **26 February 2027** — consultation on the outsourcing and reliance guidelines closes — [extract](extracts/amla/GL-outsourcing-reliance-art18-8_consultation-paper.md).
- [ ] **19 March 2027** — consultation on the risk-factors guidelines closes — [extract](extracts/amla/GL-risk-factors-art20-69_consultation-paper.md).
- [ ] **31 March 2027** — AMLA target for the final RTS on the non-financial risk profile and on supervisory colleges.
- [ ] **Q2 2027** — AMLA–EDPB consultation on joint guidelines for information-sharing partnerships (Art 75 AMLR).
- [ ] **10 July 2027** — AMLR applies; AMLD6 transposition deadline; target date for the Iwt.
- [ ] **During 2027** — AMLA selects ~40 entities for direct supervision, which begins in 2028.
- [ ] **Netherlands — implementatiebesluit** and the ministerial exemptions under the Iwt; consultation not announced.
- [ ] **Netherlands — UBO guide** for foundations and associations, promised by the minister; no date set — [page](docs/netherlands.md).
- [ ] **Central contact points** — Commission adoption of the EBA-era RTS amending Delegated Regulation (EU) 2018/1108 ([pipeline](docs/amla-pipeline.md#eba-era-instrument)).

Resolved milestones are in [`TIMELINE.md`](TIMELINE.md) and [`docs/triage/`](docs/triage/).

## What changed in the latest text vs earlier reporting

Two things moved. The first table reads **current law → adopted package**. The second reads **consulted draft →
AMLA final text**, for the standards that private parties have to build to.

| Provision | Current law (AMLD4 / NL Wwft) | Adopted package |
|---|---|---|
| [**Single rulebook**](docs/provisions/cdd-harmonisation.md) | Directive, transposed into the Wwft | **Directly applicable** AMLR; the Wwft is withdrawn |
| [**UBO threshold**](docs/provisions/ubo-threshold.md) | "more than 25%" | "**25% or more**" (Art 52 AMLR); NL does not use the option to go lower |
| [**Cash limit**](docs/provisions/cash-limit.md) | No EU cap; NL €3,000 for goods since 1 Jan 2026 | EU cap **€10,000** (Art 80 AMLR); NL **€3,000**, services included from 10 Jul 2027 |
| [**Who is covered**](docs/provisions/scope-expansion-casps.md) | Narrower list | Adds **all CASPs**, crowdfunding, credit intermediaries, football, high-value goods; virtual IBANs in scope |
| [**Reporting (NL)**](docs/provisions/reporting-suspicious.md) | "ongebruikelijke" transactions | "**verdachte**" transactions; five working days to answer an FIU request |
| [**Supervision**](docs/provisions/amla-direct-supervision.md) | National supervisors only | **AMLA directly supervises** ~40 high-risk entities from 2028 |

| Standard | Consulted draft | AMLA final text |
|---|---|---|
| [**CDD** (Art 28(1))](docs/provisions/cdd-harmonisation.md) | Fixed lists; organigram and rationale for "complex" structures; eID as default for remote onboarding | Lists mostly "**may include**"; organigram and complex-structure test **gone**; remote "alternative solutions" allowed if justified — [text](extracts/amla/RTS-cdd-art28-1_final.md#changed-against-the-consulted-draft) |
| [**Group-wide** (Arts 16(4), 17(3))](docs/provisions/cdd-harmonisation.md) | Fixed minimum sharing; five third-country scenarios; from 10 Jul 2027 | Sharing "**when relevant**"; one third-country regime; from **six months after entry into force** — [text](extracts/amla/RTS-group-wide-art16-17_final.md#changed-against-the-consulted-draft) |
| [**Reporting format** (Art 69(3))](docs/provisions/reporting-suspicious.md) | No application date; nine templates | From **10 Jul 2031**, suspicion reports **10 Jul 2032**; four datasets — [text](extracts/amla/ITS-reporting-format-art69-3_final.md#changed-against-the-consulted-draft) |
| [**Risk assessment and monitoring guidelines**](docs/provisions/cdd-harmonisation.md) | No application date | From **1 Jan 2028**, almost six months after the AMLR itself — [BWRA](extracts/amla/GL-business-wide-risk-assessment-art10-4_final.md#changed-against-the-consulted-draft) · [monitoring](extracts/amla/GL-ongoing-monitoring-art26-5_final.md#changed-against-the-consulted-draft) |

**Full diff** (every tracked provision, with deep links): [`docs/what-changed.md`](docs/what-changed.md).
