# Draft Guidelines — risk factors and indicators of suspicious activity (seven AMLR mandates)

> Source: **Consultation Paper — Draft Guidelines on risk factors** (AMLA), issued under **Articles 20(3),
> 32(1), 34(5), 37(3), 40(2), 42(2) and 69(5) of Regulation (EU) 2024/1624 (AMLR)** — draft Guidelines out for
> public consultation (18 December 2026 – 19 March 2027; **Open**; public hearing 5 February 2027). A single
> Level-3 instrument consolidating **seven AMLR mandates**. Interinstitutional context: EU AML Package
> (AMLR/AMLA/AMLD6).
> **Scope note:** the "Art 40(2)" mandate here is **Article 40(2) of the AMLR (Reg (EU) 2024/1624)** —
> CASP measures for self-hosted addresses/wallets — **not** Article 40(2) of AMLD6 (Dir (EU) 2024/1640), which is
> the separate [non-financial-sector risk-profile RTS](RTS-nonfin-risk-profile-art40-2_consultation-paper.md).
> Keep them apart.
> **Working transcription, not an official text** — operative text only (the consultation paper's background,
> consultation questions and the cost-benefit/impact-assessment annex are omitted). Because the draft Guidelines
> run to ~115 pages of largely enumerated risk-factor catalogues and suspicious-activity indicators, this
> transcription records the **operative framework and the full guideline structure verbatim**, with the exhaustive
> risk-factor / indicator lists **elided to a page pointer into the committed PDF** (marked `[… enumeration elided …]`).
> Verify against the committed PDF
> [`../../sources/amla/GL-risk-factors-art20-69_consultation-paper_2026-12-18.pdf`](../../sources/amla/GL-risk-factors-art20-69_consultation-paper_2026-12-18.pdf)
> and the [AMLA consultation page](https://www.amla.europa.eu/policy/public-consultations/consultation-draft-guidelines-risk-factors_en).
> When AMLA publishes the final instrument, add a sibling `..._final.md` so `git diff` against this draft is
> meaningful. See [`../../NOTICE`](../../NOTICE).

**Analysis:** [`../../docs/amla-pipeline.md`](../../docs/amla-pipeline.md)

---

### <a id="compliance"></a>1. Compliance and reporting obligations

**1.1 Status of these Guidelines.** This document contains Guidelines issued by AMLA pursuant to **Article 54 of
Regulation (EU) 2024/1620 (AMLAR)**. All addressees must make every effort to comply by incorporating them into
their regulatory or supervisory framework in an appropriate manner. Supervisory authorities (Art 2(1)(46) AMLR),
supervisors (Art 2(1)(45) AMLR) and FIUs to whom the guidelines apply should comply by incorporating them into
their practices as appropriate.

**1.2 Reporting requirements.** Under Article 54(3) of Regulation (EU) 2024/1620, supervisors must notify AMLA
whether they (i) comply, (ii) do not comply but intend to, or (iii) do not and do not intend to comply, by
`[dd.mm.yyyy]`; reasons for non-compliance to be notified by `[dd.mm.yyyy]`. Notifications are published on
AMLA's website.

### <a id="subject-matter"></a>2. Subject matter and scope

**2.1 Subject matter, scope and addressees.** These Guidelines address the following **seven mandates under
Regulation (EU) 2024/1624** and bring them together in a single instrument (they also add a dedicated section on
risks associated with non-profit organisations):

- **Article 20(3)** — risk variables and risk factors to be considered when entering into a business relationship
  or carrying out an occasional transaction.
- **Article 42(2)** — criteria to identify close associates of PEPs; levels of risk associated with a category of
  PEPs; assessing the risk of former PEPs.
- **Article 37(3)** — for CASPs in correspondent services: assessment of the respondent's controls,
  risk-mitigating measures, and action where the respondent is unlicensed.
- **Article 40(2)** — for CASPs: measures to identify/verify persons in the case of self-hosted wallets and to
  identify whether a customer owns or controls a self-hosted wallet.
- **Article 32(1)** — risks, trends and methods involving geographic areas outside the Union, and the EDD
  measures to apply where high risks are identified.
- **Article 34(5)** — measures to establish whether a customer holds total assets of at least EUR 50 000 000 and
  how to determine that value.
- **Article 69(5)** — indicators of suspicious activity or behaviour.

The document is structured into four Parts: **Part I** horizontal risk factors; **Part II** sector-specific risk
factors; **Part III** guidance on specific risk-related mandates (PEPs; EUR 50m total assets; geographic areas
outside the Union; CASPs) plus NPOs; **Part IV** indicators of suspicious activity and behaviour (general +
typology-specific). Addressed to obliged entities (Art 3 AMLR) and their supervisors; supervisors use them under
Art 37(5)(c) of Directive (EU) 2024/1640, FIUs when giving feedback on reporting quality.

**2.2 Abbreviations.** AML/CFT; AMLA; CASP; EBA; EDD; EU; FATF; FIU; ML/TF; NPO; PEP; VASP; vIBAN.

### <a id="implementation"></a>3. Implementation

**3.1 Date of issuance and date of application.** Issued on `[dd.mm.yyyy — date of publication in all EU official
languages]`; apply from `[dd.mm.yyyy]`, except for obliged entities referred to in **Article 3(3), points (n) and
(o) AMLR** (football agents/clubs), to which they apply from **10 July 2029**.

**3.2 Status of existing EBA guidelines.** In accordance with Article 54(5) of Regulation (EU) 2024/1620, from
`[dd.mm.yyyy — application date]` these Guidelines **replace the EBA guidelines on the same subject** (the EBA
ML/TF risk-factor guidelines).

---

## 4. Guidelines

### <a id="guideline-1"></a>Part I · 1. Introduction

**Concepts of risk**

1. In accordance with Article 20(3) of Regulation (EU) 2024/1624, these Guidelines identify relevant ML/TF **risk
   variables** and set out **risk factors** that obliged entities should consider when entering into a business
   relationship or conducting an occasional transaction. Risk variables are categories of attributes relating to a
   customer, transaction, product or service, delivery channel or geographic exposure that may affect the type and
   level of ML/TF risk. Risk factors are the specific elements or characteristics within those variables that, when
   present, may indicate a higher or lower level of ML/TF risk.

**Categories of risk factors**

2. Risk variables and risk factors are grouped according to whether they relate to the customer, the transaction,
   product or service, the delivery channel, or the geographic location.
3. **Customer risk** — the ML/TF risks from dealing with a specific customer or, where relevant, beneficial owner.
   Variables to take into account include at least: the customer's business activity, occupation or other means of
   income; the source of funds; information on reputation, conduct or behaviour relevant to ML/TF; and the nature
   of the customer (legal entity/arrangement; complexity and transparency of ownership and control).
4. **Transaction, product and service risk** — variables include at least: transparency/opacity; complexity;
   value; volume; speed.
5. **Delivery channel risk** — the risks arising from how the obliged entity interacts with, or makes products or
   services available to, a customer. Variables include at least: how the entity interacts with and takes
   instructions from the customer; in-person vs non-face-to-face (and tools used); direct communication vs through
   third parties; tools and methods used; and whether products/services are made available through intermediaries
   such as distributors or agents (particularly where their core business is not AML/CFT-supervised or they serve
   many obliged entities).
6. In the context of delivery channel risk, obliged entities should distinguish a **person authorised to act on
   behalf of the customer** (Art 20(1)(h) AMLR — legally represents and binds the customer) from a **third-party
   intermediary** (a point of contact without such power); the two may pose different levels of delivery channel
   risk.
7. **Geographic risk** — the risks from dealing with specific countries, jurisdictions or geographical areas.
   Variables regarding jurisdictions include at least: effectiveness of the AML/CFT regime; levels of corruption;
   levels of terrorism; incidence of organised crime or other predicate offences; geopolitical and security
   environment; political and institutional stability; levels of cooperation for tax purposes; existence of
   sanctions/embargoes (e.g. EU or UN); and beneficial-ownership transparency frameworks.

**How to apply the risk factors in these Guidelines**

8. When assessing the risk factors set out in these Guidelines, obliged entities should take into account the
   following principles (paragraphs 9–21).
9. Article 20(2) AMLR requires obliged entities to determine the extent of CDD measures on the basis of an
   **individual analysis of the risk** of ML/TF; the risk factors contribute to that individual analysis.
10. The risk-based approach is intended to enable identification/assessment of risks and the application of
    commensurate mitigating measures; its application should **not result in undue limitation of services or
    unwarranted de-risking**.
11. These risk factors may also be relevant to the **business-wide risk assessment** under Article 10 AMLR, but
    are not an exhaustive set for it; the BWRA serves a broader, holistic purpose distinct from the individual
    analysis of risks.
12. Horizontal (Part I) and sector-specific (Part II) risk factors should be considered for their relevance to the
    specific relationship/transaction, having regard to the entity's business model, activities, customer base and
    services as identified through its BWRA.
13. Risk factors are **not indicators of suspicion** and do not, in themselves, establish suspicion of ML/TF; the
    existence of a risk factor does not mean the customer/activity/relationship is improper. A risk factor is a
    characteristic or circumstance that may increase inherent exposure to ML/TF (e.g. the purchase of multiple
    properties does not of itself indicate suspicion, though its scale may increase exposure).
14. Identification/assessment of ML/TF risks and detection of suspicious activity are complementary but distinct
    processes; where a relationship/transaction is high risk, EDD measures mitigate and manage (rather than avoid)
    the risk. The Part IV indicators complement the risk factors; suspicion may arise regardless of overall risk
    classification, including in low/standard-risk cases.
15. Some risk factors may only materialise after the relationship begins; as part of ongoing monitoring under
    Article 26 AMLR, obliged entities should assess whether a new or previously unconsidered risk factor affects
    the individual analysis of risks.
16. Risk variables should be considered to the extent the relevant information is known or available, taking into
    account information collected during CDD.
17. As these risk factors are not exhaustive, obliged entities should maintain an ongoing understanding of risks
    (evolving business models, emerging/technological developments, and Union-wide/national/sectoral risk
    assessments).
18. These Guidelines do not prescribe a weighting of individual risk factors; relative significance may vary with
    circumstances.
19. Except where the AMLR requires EDD, one high risk factor does not necessarily result in a high-risk
    relationship/transaction — though, depending on its nature and significance, a single factor may suffice to
    justify a high-risk classification; conversely, a lower risk factor does not automatically decrease the overall
    risk level. Risk factors should be assessed in context and cumulatively.
20. Where a characteristic is identified as a factor that may reduce risk, its absence or opposite should not
    automatically be treated as an increased risk.
21. Where relevant to natural persons, references to the customer should be read as also referring to the
    beneficial owner and any beneficiaries.

### <a id="guideline-2"></a>Part I · 2. Horizontally-applicable risk factors

22. When assessing ML/TF risks, obliged entities should be mindful of the following horizontal risk factors that
    may contribute to increasing or decreasing risk. The section is organised by **CUSTOMER RISK FACTORS**
    (paras 23–27, including factors specific to NPO customers), **DELIVERY CHANNEL RISK FACTORS** (paras 28–29),
    and **GEOGRAPHICAL RISK FACTORS** (paras 30–37, incl. the principle that place of birth/nationality is not of
    itself a higher-risk factor and that a customer is not higher-risk merely because of a geographic link).

[… horizontal risk-factor enumeration (paras 23–37, increasing/reducing lists for customer, delivery-channel and
geographical factors) elided — see committed PDF pp. 12–21 ("2. Horizontally-applicable risk factors"). …]

### <a id="guideline-3"></a>Part II · 3. Sector-specific risk factors — financial sector

38.–116. Sector-specific risk factors that financial-sector obliged entities should consider **in addition to**
the horizontal factors in Part I (common factors are not repeated). Organised by financial sub-sector, including:
**Credit institutions — retail banking**; **credit institutions — corporate finance**; **correspondent
services**; **currency exchange services**; **money remittance services**; **trade finance services**;
**electronic money issuance**; **crypto-asset services**; **payment initiation services**; **investment firms**;
**wealth management**; and others (each with increasing/reducing risk-factor lists and, where relevant,
geographic-risk guidance).

[… financial-sector enumeration (paras 38–116) elided — see committed PDF pp. 22–48 ("3. Sector-specific risk
factors – financial sector"). …]

### <a id="guideline-4"></a>Part II · 4. Sector-specific risk factors — non-financial sector

117.–~200. Sector-specific risk factors for non-financial-sector obliged entities, in addition to Part I.
Sub-sectors include: **estate agents and other real estate professionals**; **lawyers and other independent legal
professionals**; **trust or company service providers (TCSPs)**; **traders in precious metals and stones**
(Annex V AMLR); **traders of motor vehicles, aircraft and watercraft** (value criteria); **providers of gambling
services**; **crowdfunding service providers** (Art 19(6)(e) AMLR); **football agents**; and others.

[… non-financial-sector enumeration (paras 117–end of Part II) elided — see committed PDF pp. 49–76 ("4.
Sector-specific risk factors - non-financial sector"). …]

### <a id="guideline-5"></a>Part III · 5. Assessing risks associated with non-profit organisations

1. When entering into business relationships or carrying out occasional transactions for **NPOs**, obliged
   entities should take into account that NPO access to financial/professional services is important for charitable
   or humanitarian activities; NPOs' nature, activities and operating models may involve particular characteristics
   relevant to ML/TF risk.
2. Risk variables to consider (as relevant, risk-sensitive): who controls the NPO and its beneficial owners; how
   it is/will be funded (donor base, funding sources, fundraising methods); the objectives of its operations
   (mission, programmes, budgets, activities); categories of beneficiaries; types of transactions/products/services
   likely requested; and the geographic areas (domestic, within the Union, outside the Union) of its programmes.

[… NPO customer / other risk-factor sub-lists (governance and control; reputation/adverse media; etc.) elided —
see committed PDF pp. 78–80. …]

### <a id="guideline-6"></a>Part III · 6. Specific guidelines regarding politically exposed persons (Art 42(2) AMLR)

In accordance with **Article 42(2) AMLR**, this section sets out (i) the criteria for identifying **persons known
to be close associates**, and (ii) the level of risk associated with a particular category of PEP, family member
or close associate, including how to assess risk where the person is no longer entrusted with a prominent public
function (Art 45 AMLR). Key operative points:

1. Under Article 42(1) AMLR, obliged entities apply **additional EDD measures** to occasional transactions or
   business relationships with PEPs; these also apply to **family members and close associates** (Art 46 AMLR).
2. The definition of a **person known to be a close associate** (Art 2(1)(36) AMLR) comprises three scenarios:
   (i) joint beneficial ownership of a legal entity/arrangement with a PEP; (ii) any other close business relation
   with a PEP; (iii) sole beneficial ownership of a legal entity known to have been set up for the de facto benefit
   of a PEP.
3. The ML/TF risk associated with PEPs is **not uniform**; the intensity of EDD should reflect the risk level of
   the relevant PEP category.
4. Article 45 AMLR requires assessing whether a **former PEP** still poses a risk; the Art 34(4) measures apply
   for **no less than 12 months** after the person ceases to hold a prominent public function, and longer where the
   ML/TF or sanctions-evasion risk persists.

The section then sets out the **criteria for identifying close associates** (joint beneficial ownership — direct
or indirect, Arts 51–54 AMLR; "any other close business relations"; sole beneficial ownership of a de-facto-PEP
entity), including the General Court judgment in C-509/23 (shared membership of an association's executive body is
not of itself sufficient but is a relevant circumstance), and guidance on levels of risk by PEP category.

[… PEP close-associate criteria detail and category-of-risk sub-lists elided — see committed PDF pp. 81–85. …]

### <a id="guideline-7"></a>Part III · 7. Measures to establish whether a customer holds total assets ≥ EUR 50 000 000 (Art 34(5) AMLR)

Applies to **credit institutions, financial institutions and trust or company service providers** (Art 2(1)(5),
(6), (11) AMLR) to the extent they provide **personalised services** under Art 34(5) AMLR. Key operative points:

1. **"Personalised asset management services"** means services tailored to a customer's individual financial
   situation/objectives involving ongoing interaction or discretion — e.g. wealth management, portfolio
   management, investment advice, discretionary mandates, asset structuring, tailored financial planning, and the
   design/establishment/management/administration of legal persons, trusts or similar arrangements — excluding
   standardised or execution-only services.
2. Such entities should take measures to establish whether a customer holds total assets of at least
   **EUR 50 000 000** (or equivalent) in financial, investable or real-estate assets, **excluding** the customer's
   private residence.
3. Measures apply where **both** conditions are met: (a) the natural-person business relationship has been
   identified as higher-risk for ML/TF or TFS non-implementation/evasion; **and** (b) the relationship involves
   handling assets of at least **EUR 5 000 000** (or equivalent) through personalised services.
4. Keep a record of the assessment, stating reasons and the information/documentation used.
5. Document the process and sources used to determine total assets in internal policies and procedures.
6. Apply a risk-based, proportionate approach (nature/complexity of services, type of assets, quality/availability
   of information).
7. Measures may include calculation of the assets but need **not** amount to a comprehensive asset-calculation
   exercise, and are not an accounting/tax/prudential/investment valuation; a reasonable, documented, proportionate
   **estimate** is sufficient.

Followed by a **"DETERMINING TOTAL ASSETS"** sub-section (reliance on customer information and independent/reliable
sources; records; treatment where available information does not allow determination).

[… determining-total-assets detail elided — see committed PDF pp. 86–88. …]

### <a id="guideline-8"></a>Part III · 8. Risks, trends and methods involving geographic areas outside the Union (Art 32(1) AMLR)

In accordance with **Article 32(1) AMLR**, this section covers ML/TF risks, trends and methods involving any
geographical area outside the Union, and the **EDD measures** obliged entities may consider applying where higher
risks are identified. Key operative points (para 1):

- Exposure may arise through any of the geographical risk-factor links in Part I, assessed holistically with other
  factors.
- The risk factors are **non-exhaustive**; maintain an updated understanding of emerging risks/trends/methods.
- Identification of higher risk is **not** a justification to refuse/terminate relationships **solely** on
  geographic origin; EDD manages and mitigates the risk.
- Increased exposure to one or more geographical areas does not automatically make the relationship/transaction
  overall high-risk.
- ML/TF risks may **transcend national boundaries** (virtual IBANs, digital payment solutions and other
  technology-driven arrangements may facilitate cross-jurisdiction activity not tied to a specific jurisdiction).
- Use credible/reliable sources (Union bodies/agencies, international bodies/standard-setters, civil society,
  academia).
- EDD is mandatory for higher-risk cases, but the AMLR generally does not prescribe specific measures (save
  specified situations); any measure chosen must be proportionate and effective.

Followed by a **"RISKS, TRENDS AND METHODS"** catalogue (e.g. geographic areas used for placement/integration of
illicit proceeds), and guidance on EDD measures.

[… risks/trends/methods catalogue and EDD-measures detail elided — see committed PDF pp. 89–93. …]

### <a id="guideline-9"></a>Part III · 9. Specific guidelines for CASP correspondent relations and transactions with self-hosted addresses (Arts 37 & 40(2) AMLR)

In accordance with **Article 37 AMLR**, this section specifies the criteria/elements CASPs take into account in the
assessment under Art 37(1) and the risk-mitigating measures under Art 37(2), including the minimum action where a
**respondent is not registered/licensed**. In accordance with **Article 40(2) AMLR**, it specifies the mitigating
measures under Art 40(1), including: (a) criteria and means to identify/verify the originator or beneficiary of a
transfer from/to a **self-hosted address** (including reliance on third parties, latest technology); and (b)
criteria and means to verify **whether a self-hosted address is owned or controlled by a customer**. Key operative
points:

1. CASPs are inherently exposed to ML/TF and TFS risks arising from their business models and underlying
   technology — near-instantaneous, large-volume, high-frequency, cross-border crypto-asset transfers and
   multi-jurisdiction onboarding elevate risk, further increased by anonymity-enhancing features.
2. CASPs should periodically review the effectiveness of the technical means used to comply, ensuring tools,
   methodologies, policies, procedures and controls remain appropriate to technological developments and emerging
   typologies/risks.
3. Apply the self-hosted-address and cross-border CASP measures proportionately and risk-based.

Followed by a **"SELF-HOSTED ADDRESSES"** sub-section: when a transfer is individually identified (unique
identifier/transfer hash, or additional information per Art 14 Reg (EU) 2023/1113); determining whether a
self-hosted address is used (blockchain analytics, third-party data providers, messaging-system identifiers;
otherwise obtaining it from the customer); timing of the assessment (originator's CASP before initiation /
transmission under Art 14(5); beneficiary's CASP before making crypto-assets available under Art 16(2) of Reg (EU)
2023/1113); and the **EUR 1 000** threshold for transfers involving a self-hosted address and proof of
ownership/controllership. The section also addresses **CASP correspondent relationships** and action on unlicensed
respondents.

[… self-hosted-address and correspondent-CASP detail (paras 4+) elided — see committed PDF pp. 94–102. …]

### <a id="part-iv"></a>Part IV · Indicators of suspicious activity or behaviours (Art 69(5) AMLR)

**Key provisions on how to apply the indicators.** When consulting the indicators, obliged entities should take
into account (paras 1–12, verbatim summary):

1. Use indicators as a **tool** supporting identification of transactions/activities to be further assessed under
   **Article 69 AMLR** (whether there are sufficient grounds to suspect ML/TF or related criminal activity and
   whether a suspicious transaction report is warranted).
2. Read in conjunction with the **Guidelines on ongoing monitoring** (Art 26(5) AMLR); where appropriate,
   incorporate relevant indicators into the transaction/activity monitoring framework; assess suspicion in early
   phases and before execution where relevant.
3. Do **not** use indicators as a rigid checklist or rule-based trigger (risk of indiscriminate over-reporting);
   they do not replace the required assessment.
4. Indicators are **not exhaustive**; report suspicions even where they do not match a described scenario.
5. Remain vigilant to further activity; take account of FIU/competent-authority recommendations and warnings
   (recital (136) AMLR — AMLA indicators are complementary to FIU-issued indicators).
6. Take into account indicators relevant to the entity's business model and risk exposure.
7. A single indicator (or combination) should **not** automatically result in a report; identify/report on the
   basis of a **holistic analysis** of all relevant circumstances.
8. Assess transactions/activities in light of customer and counterpart characteristics, size/nature,
   methods/patterns, links between transactions, origin/destination/use of funds, and consistency with available
   information (Art 69(2), second paragraph AMLR).
9. Take into account all relevant facts, including CDD/record-keeping information and information on connected
   persons/entities.
10. Indicators may emerge over time or only when transactions are considered collectively — do not assess in
    isolation.
11. Conclude there is a reportable suspicion only after a proper holistic assessment; suspicion may be excluded
    where a clear, legitimate rationale is established.
12. Indicators are divided into **two lists**: (A–E) **general indicators** related to persons/entities, their
    profile, activities, transactions and behaviours; and (F–M) **typology-specific indicators** for higher-risk
    situations (based on EU FIU inputs).

**General indicators (A–E):** A. information/behaviour from interaction with the person (appearance and behaviour;
unusual requests); B. inconsistency with the customer profile (unusual changes in sources of funds;
inconsistencies in supporting information); C. customer's transaction/activity (sudden changes;
structuring/smurfing; circular transactions; many-to-one/one-to-many; unusual counterparties; coordinated group
behaviour; unusual timing); D. unusual geographical and digital patterns (unexplained change of location; reuse of
devices across unrelated customers; unusual cross-border flows); E. possible infiltration of the obliged entity.

**Typology-specific indicators (F–M):** F. business structures and misuse of legal entities (shell/SPE; lack of
genuine operations; transactions inconsistent with business profile; misuse of insolvent entities); G. cross-border
payment accounts and account-routing (master accounts; short-term vIBANs; mixed fiat/vIBAN/crypto chains;
concentrated activity; inbound-then-cash-withdrawal; multi-institution/jurisdiction account networks); H.
cross-border value-transfer systems and underground banking; I. crypto-asset transfers and related services; J.
misuse of international trade / trade-based money laundering; K. mule, rebound and pass-through account networks;
L. real-estate acquisition, financing and ownership; M. transfer of value through non-obliged entities.

[… full indicator catalogue (general A–E and typology-specific F–M, each with numbered sub-indicators and
descriptions) elided — see committed PDF pp. 103–123 ("Part IV - Indicators of suspicious activity or
behaviours"). …]
