# Status snapshot — EU AML Package (AMLR / AMLA / AMLD6)

| Field | Value |
|---|---|
| **Instruments** | **AMLR** (Reg (EU) [2024/1624](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng)) · **AMLA** (Reg (EU) [2024/1620](https://eur-lex.europa.eu/eli/reg/2024/1620/oj/eng)) · **AMLD6** (Dir (EU) [2024/1640](https://eur-lex.europa.eu/eli/dir/2024/1640/oj/eng)) — see [digests](docs/instruments/) |
| **Status** | **Adopted and in force.** OLP concluded May 2024 (OJ L, 19.6.2024). Not a pending file. |
| **Legal basis** | Article 114 TFEU (all three) |
| **Applies / transposes from** | **10 July 2027** (AMLR + AMLD6 general date); AMLR football sub-set from **10 July 2029**. **AMLA operational since 1 July 2025** (Frankfurt). |
| **Latest live workstream** | AMLA **Level-2/3 pipeline** — 15 of 40 mandates delivered, three guideline consultations open. See [AMLA pipeline](docs/amla-pipeline.md). |
| **As of** | **25 December 2026** (= `data/tracker-state.yaml` `last_run`) |

> Living snapshot — **not legal advice** ([`DISCLAIMER.md`](DISCLAIMER.md)). The three instruments are sourced
> from [`docs/instruments/`](docs/instruments/) + EUR-Lex; the live implementation workstream from AMLA's
> [consultations hub](https://www.amla.europa.eu/policy/public-consultations_en) (mirrored in
> [`docs/amla-pipeline.md`](docs/amla-pipeline.md)) and NL transposition ([`docs/netherlands.md`](docs/netherlands.md)).
> Forward-looking dates (e.g. "direct supervision from 2028") are AMLA targets, not
> completed events — verify before relying on them.

## One-line status

The AML Package is **adopted and in force**: AMLR and AMLD6 apply/transpose from **10 July 2027** and AMLA has
been operational in Frankfurt since **1 July 2025**. The live action is no longer the legislature but **AMLA's
Level-2/3 single-rulebook pipeline** — 15 of 40 mandates delivered, 13 of them now with the Commission — plus
**national transposition**, where the Dutch Iwt is before the Tweede Kamer (Kamerstuk 37075).

## Where each institution stands

<!-- POST-ADOPTION: the OLP co-legislators (Council, Parliament) concluded their role on adoption in May 2024.
     The live actors are the Commission (Level-2 delegated acts), AMLA (the implementation engine) and the
     Member States (transposition). The five-field skeleton is kept for cross-tracker comparison. -->

### European Commission — Level-2 / delegated-act adopter
- **Stage:** Holds 13 final draft RTS/ITS from AMLA; adopts them as delegated/implementing acts.
- **Latest act:** No AMLA instrument adopted yet.
- **Owner:** DG FISMA.
- **Position:** Endorses the single-rulebook architecture; may set a lower UBO threshold (15% or below) for high-risk sectors under Art 52 AMLR.
- **Next:** Adopt the first delegated regulations (CDD, business-relationship triggers, pecuniary sanctions) after AMLA submission; publication in the OJ is the benchmark that changes status. — [pipeline](docs/amla-pipeline.md)

### AMLA — Authority for Anti-Money Laundering (the implementation engine)
- **Stage:** Operational since 1 Jul 2025; building the single rulebook (Level-2/3) and preparing direct supervision.
- **Latest act:** **15 of 40 mandates delivered** (23 Dec 2026): 13 final RTS/ITS submitted to the Commission and two sets of guidelines published on 2 Dec 2026. Three guideline consultations are open. — [pipeline](docs/amla-pipeline.md) · [timeline](TIMELINE.md)
- **Owner:** Chair **Bruna Szego**; Executive Director **Nicolas Vasse**; Frankfurt (MesseTurm).
- **Position:** Deliver 24 of 40 mandates in 2026 (financial sector first, then non-financial); ~430 staff "cruising capacity" by end-2027. *Year-end self-report ("2026 in review", 23 Dec 2026): **15 of 40 mandates delivered** — below the 24-of-40 plan.*
- **Next:** Close the three open consultations (25 Feb – 19 Mar 2027); select ~40 high-risk entities for direct supervision during 2027; direct supervision from **2028**. — [AMLA digest](docs/instruments/amla-2024-1620.md)

### Co-legislators (Council & Parliament) — concluded
- **Stage:** OLP concluded. AMLR/AMLA/AMLD6 adopted 31 May 2024, published OJ L 19.6.2024. No further co-legislator role on the basic acts.

### Advisory bodies & Member States

| Body | Latest act (date) | Position |
|---|---|---|
| **EBA** | AML/CFT mandates & functions transferred to AMLA (end-Dec 2025 / Jan 2026) | Legacy EBA AML guidelines remain valid until replaced (Art 54(5) AMLAR) |
| **Netherlands** | Iwt before the Tweede Kamer as **Kamerstuk 37075** (submitted 20 Nov 2026; committee questions in the verslag of 18 Dec 2026); cash limit €3,000 for goods in force since 1 Jan 2026 | Transposing via the **Iwt** (replaces the Wwft on 10 Jul 2027). EDD option used for trust-service providers, 15% UBO option declined; "lastenluw" intent contested by ATR — [`docs/netherlands.md`](docs/netherlands.md) |

## Next milestones to watch

- [ ] **Pecuniary-sanctions RTS (Art 53(10) AMLD6) — final operative text pending.** AMLA finalised it (8–9 Jul 2026) but the Commission Delegated Regulation is not yet published; when it appears in the OJ, build `extracts/amla/RTS-pecuniary-sanctions-art53-10_final.md` against the consulted draft and clear `pending_operative_text`. — [pipeline](docs/amla-pipeline.md)
- [ ] **Supervisory-cooperation ITS (Art 15(3) AMLAR) — Commission Implementing Regulation pending.** AMLA finalised the ITS on 21 Jul 2026 and the [operative text is transcribed](extracts/amla/ITS-supervisory-cooperation-art15-3_final.md); the status-changing event is its adoption and publication in the OJ. — [pipeline](docs/amla-pipeline.md)
- [ ] **CCP RTS (amending Delegated Regulation (EU) 2018/1108) — Commission Delegated Regulation pending.** An EBA legacy instrument, not one of the AMLA mandates: the single rulebook tracker lists the draft RTS on central-contact-point appointment criteria (Art 45(9) AMLD) as *"To be adopted by the Commission and published in the OJEU"* (17 Aug 2026); the status-changing event is the Commission Delegated Regulation in the OJ, at which point register it and move it into the pipeline status table. — [pipeline](docs/amla-pipeline.md)
- [ ] **26 February 2027** — AMLA **outsourcing / reliance guidelines** consultation closes (Arts 18(8)/50 AMLR + own-initiative Art 54 AMLAR; opened 26 Nov 2026, public hearing **10 Feb 2027**). From application these Guidelines **replace the EBA Guidelines on the same subject** (Art 54(5) AMLAR). — [pipeline](docs/amla-pipeline.md) · [extract](extracts/amla/GL-outsourcing-reliance-art18-8_consultation-paper.md)
- [ ] Commission adopts the first AML **Delegated Regulation(s)** and publishes in the OJ (benchmark: any final RTS appears as a Commission Delegated Regulation).
- [ ] **12 January 2027** — public hearing on the **base-amount pecuniary-sanctions Guidelines** (Art 53(11) AMLD6); **consultation closes 25 February 2027**. — [pipeline](docs/amla-pipeline.md)
- [ ] **5 February 2027** — public hearing on the **risk-factors Guidelines** (7 AMLR mandates); **19 March 2027** — its consultation closes. — [pipeline](docs/amla-pipeline.md)
- [ ] **H1 2027** — AMLA/EDPB public consultation on the **information-sharing-partnerships joint Guidelines** (Art 75 AMLR); stakeholder event held on 30 Nov 2026 with technology providers.
- [ ] **NL Iwt (37075)** — nota naar aanleiding van het verslag, then plenary debate; no date set. — [`docs/netherlands.md`](docs/netherlands.md)
- [ ] **NL implementatiebesluit** — secondary legislation under the Iwt, to be consulted separately.
- [ ] **NL UBO-determination handleiding** — guide for determining the UBO of common structures (stichtingen/verenigingen), in preparation by Financiën with DFEI, the KvK and JenV (announced in the 5 Nov 2026 Kamervragen answer); no date. — [`docs/netherlands.md`](docs/netherlands.md)
- [ ] Re-verify the [AMLA consultations hub](https://www.amla.europa.eu/policy/public-consultations_en) at least monthly (11 consultations were planned for Q2 2026 alone).
- [ ] **2027** — AMLA selects ~40 high-risk financial groups for direct supervision; **2028** — direct supervision begins.
- [ ] **10 July 2029** — AMLR football-agents/clubs sub-set applies; AMLD6 Article 18 deadline.

## What changed: from the Wwft/AMLD4 regime to the AML Package

<!-- The myth-buster for a compliance audience: the operational shifts from the current (AMLD4/Wwft) regime to
     the adopted AMLR. "Latest text" = the adopted AMLR/AMLD6, not a Council compromise. Full table:
     docs/what-changed.md; provision detail: data/positions.csv + docs/provisions/. -->

Each row traces a provision **current law (AMLD4 / Wwft) → adopted AML Package (in force; applies 10 Jul 2027)**.
Headline subset only; the full table is in [`docs/what-changed.md`](docs/what-changed.md). Positions:
[`data/positions.csv`](data/positions.csv).

| Provision | Current law (AMLD4 / NL Wwft) | Adopted AML Package |
|---|---|---|
| [**Single rulebook**](docs/provisions/cdd-harmonisation.md) | Directive (AMLD4) transposed into the Wwft; national divergence | **AMLR directly applicable**; most of the Wwft revoked 10 Jul 2027 |
| [**UBO threshold**](docs/provisions/ubo-threshold.md) | "**more than 25%**" | "**25% or more**" (Art 52 AMLR); Commission may set 15% (or lower) for high-risk sectors |
| [**Cash limit**](docs/provisions/cash-limit.md) | No EU-wide cap | EU cap **€10,000**; NL applies **€3,000** (goods since 1 Jan 2026; services from 10 Jul 2027) |
| [**Obliged-entity scope**](docs/provisions/scope-expansion-casps.md) | Limited | + all CASPs, crowdfunding, certain credit intermediaries, football clubs/agents, high-value goods dealers; **virtual IBANs** in scope |
| [**Reporting trigger (NL)**](docs/provisions/reporting-suspicious.md) | "ongebruikelijke" (unusual) transactions | shift toward "verdachte" (suspicious); FIU 5-working-day deadline; FIU-NL broader powers |
| [**Supervision**](docs/provisions/amla-direct-supervision.md) | National supervisors only | **AMLA direct supervision** of ~40 high-risk groups (selected 2027, supervised from 2028) |

**Full diff** (every provision, deep-linked to the operative text): [`docs/what-changed.md`](docs/what-changed.md).
