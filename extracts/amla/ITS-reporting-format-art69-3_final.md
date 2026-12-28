# Final ITS — format for reporting suspicions and providing transaction records

> Source: **Final report on the draft implementing technical standards specifying the format to be used for the
> reporting of suspicions and for the provision of transaction records under Article 69(3) of Regulation (EU)
> 2024/1624** (AMLA, published 30 November 2026), legal basis **Article 69(3) AMLR** — final draft ITS submitted
> to the Commission. Interinstitutional context: EU AML Package (AMLR/AMLA/AMLD6).
> **Working transcription, not an official text** — operative text only (background, impact assessment and
> feedback statement are omitted; Annexes I and II are a separate PDF, see the
> [overview](#annexes-overview)); verify against the committed PDF
> [`../../sources/amla/ITS-reporting-format-art69-3_final-report_2026-11-30.pdf`](../../sources/amla/ITS-reporting-format-art69-3_final-report_2026-11-30.pdf).
> This is the `_final.md` sibling of the consulted draft
> [`ITS-reporting-format-art69-3_consultation-paper.md`](ITS-reporting-format-art69-3_consultation-paper.md)
> — `git diff` the two for what the consultation changed. **Not yet adopted by the Commission; the
> Official-Journal text may differ.** See [`../../NOTICE`](../../NOTICE).

**Analysis:** [`../../docs/amla-pipeline.md`](../../docs/amla-pipeline.md)

## <a id="changed-against-the-consulted-draft"></a>Changed against the consulted draft

**Numbering changed after Art 5:** 11 draft articles became 9. Draft → final: 1–5 → 1–5; 6 → 3(7); 7 and 8 → 6;
9 → 7; 10 → 8; 11 → 9. Recitals went from 28 to 25.

- **Application dates** — [Art 9](#article-9) (draft Art 11): the draft left the dates open ("[…]"). The final applies "from 10 July 2031"; Article 8 (transition) applies "from 10 July 2027" and Article 3 (reports of suspicions) "from 10 July 2032".
- **Transition** — [Art 8](#article-8) (draft Art 10): the first phase, in which FIUs assess the annexes against their own platforms and AMLA reviews them, goes from "Within two years" to "one year following the publication". Then FIUs publish their national requirements "Within one year following the adoption" of the reviewed annexes, and obliged entities must be able to submit "within three years following the publication" of those requirements. The draft left these periods blank ("[...] years").
- **Datasets instead of templates** — [Art 3(2)](#article-3) and [Annex I](#annex-i): the draft tied each obliged entity to "their corresponding template"; the final uses "the dataset corresponding to the activity concerned by the suspicion reported". According to the feedback statement, Annex I "now contains 4 different datasets" instead of the "initial 9 datasets".
- **Technical specifications** — [Art 3(1) and (8)](#article-3) (draft Art 3(1)(b), (7), (10)): in the draft the format included "attributes and values" from an "interpretative note published by AMLA". The final articles no longer mention that note. AMLA provides a "semantic data model", and FIUs "shall ensure that their related syntactic rules are consistent" with it.
- **Missing information** — [Art 3(4)](#article-3) (draft Art 3(5)): data points that are "mandatory if available" now expressly "shall not prevent the submission of a report". Only "technically required" data points block a report, as in the draft.
- **National extras** — [Art 3(5)](#article-3) (draft Art 3(6)): FIUs may ask for "FIU-required" data points under national legislation or specific national circumstances, as in the draft, and now also for "emergency reasons defined by the General Board of AMLA".
- **Review and urgent additions** — [Art 6](#article-6) (draft Arts 7–8): the review "every four years" becomes a review "periodically or in case of emergencies, emerging trends or adaptation to European or national laws", run by an internal AMLA committee. The draft article under which FIUs "may add data points to their national reports of suspicions" in urgent cases is gone.
- **Transaction records** — [Art 4(1)](#article-4): the draft asked credit and financial institutions for "all requested information that is in their possession"; the final asks for "all information corresponding to templates based on the set of data points set out in Annex II".
- **Definitions** — [Art 2](#article-2): "attribute", "value" and "template" are dropped; "dataset" and "semantic data model" are added. Transaction records may now cover "completed, pending, rejected, refused, cancelled, suspended, refrained or frozen" transactions (draft: "completed, scheduled, attempted, rejected, cancelled, suspended, refrained or frozen").
- **Reporting-entity registration data** — draft Art 3(9) said FIUs set the identity, contact and authentication data of the reporting entity as "technical reporting requirements that are not covered by this Regulation". That sentence moved out of the articles into the introduction to Annex I.
- **Unchanged in substance** — [Art 1](#article-1) (subject matter), [Art 5](#article-5) (language and labels), [Art 7](#article-7) (data quality, draft Art 9) and the duty to attach supporting documents ([Art 3(7)](#article-3), draft Art 6).

▸ **Inconsistency in the source:** section 1.1 of the report says that Article 8 "will apply as of the twentieth day
following its publication"; Article 9 of the operative text says "10 July 2027". The operative text is transcribed as
printed. Also as printed: the points of Art 8(2) are lettered (c), (d), (e), so the
reference in Art 8(3)(a) to "the adoption referred to in paragraph 2, point (c)" lands on the FIU assessment, while the
submission of the reviewed annexes for adoption is in point (e).

## <a id="annexes-overview"></a>Annexes and interpretative note — overview (not operative text)

▸ This section is a summary by this repository, not legal text. The data points themselves are not transcribed here.

**Annexes I and II** (79-page PDF:
[`ITS-reporting-format-art69-3_final-annexes_2026-11-30.pdf`](../../sources/amla/ITS-reporting-format-art69-3_final-annexes_2026-11-30.pdf)).
Annex I lists for each data point a reference number, category, sub-category, definition, treatment and dependency;
Annex II a reference number, category, name, description and treatment.

| Annex | Section | For | Table codes |
|---|---|---|---|
| I (reports of suspicions) | 1 | Credit and financial institutions (Article 3(1) and (2) AMLR) | ASR.01.01–ASR.09.01, ASR.11.01 |
| I | 2 | Crypto-asset service providers | ASR.01.01–ASR.09.01, ASR.11.01 |
| I | 3 | Obliged entities in Article 3(3) AMLR, except gambling | ASR.01.01–ASR.09.01, ASR.11.01 |
| I | 4 | Gambling service providers | ASR.01.01–ASR.11.01 |
| II (transaction records) | 1 | Banking activities | TRR.01.01 |
| II | 2 | Money remittance activities | TRR.02.01 |
| II | 3 | Crypto-asset service providers | TRR.03.01 |
| II | 4 | Correspondent services | TRR.04.01 |

ASR categories: 01 report · 02 natural person · 03 legal entity · 04 contact and address · 05 adverse information ·
06 account · 07 transaction · 08 object · 09 attachment · 10 sector-specific extension · 11 links.

**Interpretative note** (153-page PDF, 17 December 2026:
[`ITS-reporting-format-art69-3_interpretative-note_2026-12-17.pdf`](../../sources/amla/ITS-reporting-format-art69-3_interpretative-note_2026-12-17.pdf)).
It follows the same table codes: section 1 covers reports of suspicions (ASR.01.01–ASR.11.01), section 2 transaction
records (the four activities of Annex II). It proposes technical specifications and guidance per data point. The note says it
"does not create, amend or supersede any legally binding requirement".

---

COMMISSION IMPLEMENTING REGULATION (EU) …/...

of XXX

on laying down implementing technical standards for the application of Regulation (EU) 2024/1624 of the European Parliament and of the Council with regard to the format to be used for the reporting of suspicions and the provision of transaction records

(Text with EEA relevance)

Having regard to the Treaty on the Functioning of the European Union,

Having regard to Regulation (EU) 2024/1624 of 31 May 2024 of the European Parliament and of the Council on the prevention of the use of the financial system for the purposes of money laundering or terrorist financing<sup>2</sup>, and in particular Article 69(3) thereof,

Whereas:

### <a id="recitals"></a>Recitals

(1) For the purpose of enhancing uniformity and therefore lesser the difficulties experienced by obliged entities regarding AML/CFT compliance and improve the quality of the data shared and the analysis capacities of Financial Intelligence Units (FIUs), these Implementing Technical Standards (ITS) specify the format to be used by obliged entities for the reporting of suspicions and for the provision of transaction records to FIUs.

(2) The format to be used for the reporting of suspicions and the provision of transaction records should comprise the set of data points provided in annexes with related descriptions, treatment and dependency rules.

(3) The dataset for the reporting of suspicions should correspond to a semantic data model defined by the Authority for Anti-Money Laundering and Countering the Financing of Terrorism (AMLA) in coordination with FIUs.

(4) FIUs should ensure that their related syntactic rules are consistent with the semantic model on the basis of a data mapping whose validation rules are set by an internal committee set up by AMLA pursuant to Article 58 of Regulation (EU) 2024/1620 of the European Parliament and of the Council<sup>3</sup>. To ensure interoperability with their national reporting platforms, general and limited validation rules should be set before the gap analysis and applied to each data point on a case-by-case basis informed by the gap analysis. Those rules should allow for options in the way some of the datapoints are technically implemented and collected, where uniform implementation or collection method would have a disruptive impact on the technical architecture of national reporting platforms that would result in disproportionate adaptation costs or pose a risk to FIUs’ analysis capacities.

(5) The dataset for the provision of transaction records prescribes the information that obliged entities should use to provide such records.

(6) Transaction records should be provided in a machine-readable format decided by FIUs to ensure interoperability with their respective data analysis systems or reporting systems.

(7) The format is specified for all the information that may be provided by obliged entities to FIUs notwithstanding the legal obligation on obliged entities to collect this information.

(8) Due to the customer due diligence obligations laid down by Chapter III of Regulation (EU) 2024/1624 and the technical standards deriving from them, obliged entities should collect various information from their customers, business relationships, occasional or linked transactions. This Regulation takes into account the collected information stemming from this obligation to determine some of the characteristics of the data points to be used for reporting suspicions.

(9) To enhance information sharing among stakeholders, to promote harmonisation and convergence across the European Union, and to address the difficulties experienced in their AML/CFT compliance by obliged entities that have a cross-border presence or operations, convergence should be sought, to the maximum extent possible, between the formats used across the European Union for the reporting of suspicions and the provision of transaction records.

(10) Simplification is a core component of the mandate of the Authority. By introducing standardised formats, the instrument reduces reporting differences across the European Union, facilitates cross-border businesses across the EU and enhances the efficiency of cooperation among FIUs.

(11) Notwithstanding the convergence objective, harmonised datasets should accommodate for national specificities and therefore provide for adapted data points where they cannot be used by all FIUs. Such FIU-required data points should be limited to situations where their use or absence would lead to disproportionate adaptation costs or pose a risk to FIUs’ analysis capacities.

(12) To ensure efficiency and accuracy of the reporting of suspicions and the provision of transaction records while facilitating the reporting process for the obliged entities, the formats should be adapted to the specificities of the various obliged entities and to the type of suspicion they report. Therefore, the information to be provided is differentiated depending on the activity of the reporting obliged entity and the suspicion reported through data points identified as “dependent” and “mandatory if available”. Consequently, the data model and the reporting platforms should ensure that only the necessary and relevant data points are required from the reporting obliged entity, depending on its type and on the suspicion reported. Additionally, the information should be requested only where necessary and relevant to support the reported suspicion, and respect the accuracy principle as laid down by Article 5 of Regulation (EU) 2016/679 of the European Parliament and of the Council<sup>4</sup> (‘the GDPR’).

(13) This Regulation specifies the format for the provision of transaction records by credit institutions and financial institutions where required by an FIU pursuant to article 69(1), point (b) of Regulation (EU) 2024/1624, as stated by Recital 140 of Regulation (EU) 2024/1624. To adapt to the different information available to different types of institutions, different data sets have been developed for various activities, including banking and payment activities, money remittance flows, crypto-assets accounts and correspondent services activities.

(14) The transaction records provided by the credit institutions and financial institutions should include all necessary information related to each of the transactions carried out to or from an account on the period requested by the FIU.

(15) Obliged entities and FIUs always remain subject, when collecting and transmitting data for the implementation of the ITS, to their applicable data protection regimes, with particular attention to the purpose limitation and data minimisation principles to ensure not encroaching in the fundamental rights of those affected by the measure. Personal data processed by obliged entities in the context of this Regulation should be processed in accordance with the GDPR.

(16) To foster quality of analyses and information exchanges, obliged entities shall ensure that the data reported meet the quality requirements set by FIUs.

(17) To ensure a consistent and structured approach for addressing future needs for adaptation of the data set and allow for flexibility in cases of emergencies, emerging trends or adaptation to EU or national laws, the internal committee referred to in recital 4 should be responsible for discussing the changes of the annexes before their approval by the General Board of AMLA in FIU composition.

(18) Considering the technical and practical implications of the implementation of the new format for the reporting of suspicions and for the provision of transaction records, sufficient adaptation time should be allocated to FIUs and obliged entities.

(19) To strive for the highest possible harmonisation of the reporting formats and enable FIUs and obliged entities to adapt their IT systems, a two-phase transitional period should be established. Consequently, the date of application of some provisions should be deferred.

(20) The national systems for reporting of suspicions as formatted by this Regulation will be assessed by 10 July 2032 pursuant to Article 87(a) of Regulation (EU) 2024/1624. This assessment may lead to the identification of obstacles and opportunities to establish a single reporting system at Union level.

(21) The annexes set out before these two phases should be considered as a core data set to be used as a common basis for further harmonisation.

(22) The first phase should consist of the elaboration of the mapping validation rules and of the assessment by FIUs of the completeness and accuracy of the data points referred to as forming the core data set, as per recital 21. This assessment should include a gap analysis and a mapping, based on the validation rules referred to in recital 4, between data points already used by FIUs and the data points set out in the annexes to this Regulation under a development and decision-making process coordinated by AMLA to adapt, where necessary, these annexes, with the objective of defining and finalising harmonised datasets applicable, to the extent possible, across all FIUs.

(23) The second phase should be dedicated to the technical implementation of the new format into FIUs’ and obliged entities’ reporting systems. It should be initiated starting from the end of the first phase referred to in Recital 22.

(24) This Regulation is based on the draft implementing technical standards submitted to the Commission by the Authority for Anti-Money Laundering and Countering the Financing of Terrorism.

(25) The Authority for Anti-Money Laundering and Countering the Financing of Terrorism has conducted open public consultations on the draft implementing technical standards on which this Regulation is based and analysed the potential related costs and benefits,

HAS ADOPTED THIS REGULATION:

### <a id="article-1"></a>Article 1 — Subject matter

This Regulation lays down implementing technical standards on reports of suspicions and transaction records by specifying the format to be used by the obliged entities for the reporting of suspicions pursuant to Article 69, paragraph 1, point (a) of Regulation (EU) 2024/1624, and for the provision of transaction records pursuant to Article 69, paragraph 1, point (b) of Regulation (EU) 2024/1624. This format will be used as a uniform basis throughout the Union, pursuant to Recital 139 of Regulation (EU) 2024/1624.

### <a id="article-2"></a>Article 2 — Definitions

For the purposes of this Regulation the following definitions shall apply:

(1) “reporting of suspicions” means the reporting without a prior request, by an obliged entity, of any knowledge or suspicion that funds or activities, including transactions and any type of behaviour, and regardless of the amount involved, are the proceeds of criminal activity or are related to terrorist financing or criminal activity, in accordance with Article 69(1)(a) of Regulation (EU) 2024/1624;

(2) “transaction record” means the details of operations which have been carried out during a defined period through a specified payment account, as defined in Article 2, point (5), of Regulation (EU) No 260/2012 of the European Parliament and of the Council<sup>5</sup>, or a bank account identified by IBAN, as defined in Article 2, point (15), of that Regulation, or the details of transfers of crypto-assets, as defined in Article 3, point (10), of Regulation (EU) 2023/1113 of the European Parliament and of the Council<sup>6</sup>, or through a money or value transfer services provider. At the request of the FIU or upon voluntary basis, those operations may relate to completed, pending, rejected, refused, cancelled, suspended, refrained or frozen transactions;

(3) “obliged entities” means any entity pursuant to Article 3 of Regulation (EU) 2024/1624 and any entity to which a Member State decides to apply Article 69 of Regulation (EU) 2024/1624, pursuant to Article 3 paragraph 1 of Directive (EU) 2024/1640;

(4) “data point” means the designation of any digital representation of acts, facts or information and any compilation of such acts, facts or information to which refers Articles 3 and 4 of this Regulation;

(5) “dataset” means a structured set of definitions that specifies the concepts, and relationships to be included in a report, ensuring consistent interpretation, representation, and usage of information across the report content;

(6) "semantic data model" means a formal, machine-interpretable representation of business concepts, their properties, relationships, and constraints, which is derived from the predefined set of data points that capture the business requirements.

The description of the data points referred to in Article 3 and Article 4 of this Regulation are provided in Annexes I and II.

### <a id="article-3"></a>Article 3 — Format for the reporting of suspicions

1. The format to be used for the reporting of suspicions pursuant to Article 69(1), point (a) of Regulation (EU) 2024/1624 shall be understood as the following elements framing the reporting of the required data points:

(a) their descriptions;

(b) their dependency on the category of obliged entity and the case reported or on other related data points;

(c) their treatment as “mandatory”, “mandatory if available”, “optional”, “dependent”, or “FIU-required”.

2. When reporting suspicions, obliged entities shall report the information requested in the dataset corresponding to the activity concerned by the suspicion reported provided in Annex I.

3. Data points shall be requested by FIUs depending on the activity carried out by the reporting obliged entity as well as on the type of suspicion being reported on the basis of the treatment provided in Annex I.

4. The data points listed in Annex I shall be reported by obliged entities to FIUs either on a mandatory, mandatory if available, or optional basis.

Data points referred to as “mandatory” shall be required by FIUs and provided by obliged entities in a systematic manner. Among them, data points referred to as "technically required” are mandatory data points whose absence shall prevent the submission of a report of suspicions.

Data points referred to as “mandatory if available” shall be required by FIUs and provided by obliged entities where the information is available to the obliged entity at the time of reporting and shall not prevent the submission of a report, notwithstanding further investigation conducted on the basis of other legal obligations related to customer due diligence or transaction monitoring or upon general request from FIUs, and in compliance with Article 73(1) of Regulation (EU) 2024/1624.

Data points referred to as “optional” shall be provided to FIUs on a voluntary basis where they are considered by obliged entities as relevant to better substantiate the reported suspicion.

5. In addition to the treatment mentioned in paragraph 4, data points can be of dependent and FIU-required nature.

Data points referred to as dependent shall be required by FIUs and provided by obliged entities only when a specific parent data point or circumstance is present. Where the relevant condition is met, the treatment to be applied to such datapoints shall be specified (mandatory, mandatory if available, optional).

Data points referred to as FIU-required may be required by FIUs only if they are required under national legislation, specific national circumstances or required for emergency reasons defined by the General Board of AMLA. Obliged entities shall report them if they are required to by the FIU, which decides the treatment to be applied. FIUs not applying them may decide not to implement them in their national reporting systems.

6. Reports of suspicions shall be transmitted electronically in a machine-readable format through the reporting platforms of the FIU. In case of emergency or of impossibility to use the usual reporting channels and file formats, FIUs may accept a different secure transmission format, in accordance with national regulations.

7. Obliged entities shall attach any available supporting document to their report of suspicion in the following situations:

(a) upon request or general instruction from FIUs;

(b) on a spontaneous basis, where they identify that documents in their possession may be of interest to support the report of suspicion.

8. AMLA shall provide further detailed semantic data model, which shall be based on the data set provided in annex I. FIUs shall ensure that their related syntactic rules are consistent with the semantic model on the basis of a data mapping.

### <a id="article-4"></a>Article 4 — Format for providing transaction records

1. When providing transaction records upon request referred to in Article 69(1), point (b) of Regulation (EU) 2024/1624, credit institutions and financial institutions pursuant to Article 2, points (5) and (6), of Regulation (EU) 2024/1624 shall provide all information corresponding to templates based on the set of data points set out in Annex II.

2. Transaction records shall be transmitted electronically in a machine-readable format specified by FIUs through the reporting platforms of the FIUs or upon request through the most adequate channel specified by the FIU. In case of duly justified emergency or of impossibility to use the usual reporting channels and file formats, FIUs may accept a different secure transmission format, in accordance with national law.

### <a id="article-5"></a>Article 5 — Other characteristics of the dataset

1. The formats for the reporting of suspicions and for the provision of transaction records shall be filled in the language used or requested by the FIU to which it is reported.

2. The labels of the data points as provided in the templates set out by FIUs shall correspond to the exact definition and scope provided in this Regulation.

### <a id="article-6"></a>Article 6 — Review

1. Annexes I and II may be reviewed, periodically or in case of emergencies, emerging trends or adaptation to European or national laws.

2. This review shall be carried out by a dedicated internal committee set up by AMLA pursuant to Article 58 of Regulation (EU) 2024/1620, that shall be responsible for discussing the changes of the annexes before their approval by the General Board of AMLA in FIU composition and their submission to the European Commission.

### <a id="article-7"></a>Article 7 — Data quality

When submitting to FIUs the data referred to in Articles 3 and 4 of this Regulation, obliged entities shall ensure that such data are complete and address the validation rules verifying their technical accuracy, data quality checks ensuring consistency and completeness of the information reported, and plausibility checks put in place by FIUs.

### <a id="article-8"></a>Article 8 — Transitional arrangements

1. The application of the provisions related to the format for the reporting of suspicions shall follow a two-phase process.

2. The first phase shall be of one year following the publication of this Regulation and carried out as follows:

(c) FIUs shall carry out an assessment of the completeness and the accuracy of the Annexes as well as the impact of their implementation in their reporting platforms, including a gap analysis and a mapping between the Annexes and their respective datasets, including the treatment applied to data points. This gap analysis shall follow validation rules decided by the internal committee referred to in Article 6. It shall form the basis on which AMLA shall, in cooperation and mutual agreement with FIUs, review the Annexes to this Regulation with the aim of developing a harmonised reporting format and seeking for converging the data collection methods where possible. It shall accommodate national specificities through data points referred to as FIU-required, but shall limit them to situations where their use or absence would lead to disproportionate adaptation costs or pose a risk to FIUs’ analysis capacities.

(d) The General Board of AMLA shall adopt decisions on that review, including the addition, removal, merging, or amendment of the data points set out in the Annexes.

(e) The General Board of AMLA shall submit the reviewed Annexes to the European Commission for adoption.

3. The second phase shall be carried out as follows:

(a) Within one year following the adoption referred to in paragraph 2, point (c), FIUs shall develop and publish the requirements of their national reporting framework and syntactic layer.

(b) Obliged entities shall be able to submit the required information laid down in the Annexes within three years following the publication referred to in paragraph 3, point (a).

### <a id="article-9"></a>Article 9 — Entry into force and application

This Regulation shall enter into force on the twentieth day following that of its publication in the Official Journal of the European Union.

It shall apply from 10 July 2031, with the exception of Article 8, which shall apply from 10 July 2027 and Article 3, which shall apply from 10 July 2032.

This Regulation shall be binding in its entirety and directly applicable in all Member States.

Done at Brussels,

For the Commission
The President

## <a id="annex-i"></a>Annex I

[see separate document - Report of suspicions pursuant to Article 3 of this Regulation]

## <a id="annex-ii"></a>Annex II

[see separate document – Transaction records pursuant to Article 4 of this Regulation]

**Footnotes** (printed at the page bottoms in the PDF; collected here so they do not interrupt the text)

<sup>2</sup> OJ L, 2024/1624, 19.6.2024, ELI: http://data.europa.eu/eli/reg/2024/1624/oj.

<sup>3</sup> Regulation (EU) 2024/1620 of the European Parliament and of the Council of 31 May 2024 establishing the Authority for Anti-Money Laundering and Countering the Financing of Terrorism and amending Regulations (EU) No 1093/2010, (EU) No 1094/2010 and (EU) No 1095/2010 (OJ L, 2024/1620, 19.6.2024, ELI: http://data.europa.eu/eli/reg/2024/1620/oj).

<sup>4</sup> Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data, and repealing Directive 95/46/EC (OJ L 119, 4.5.2016, pp. 1–88, ELI: http://data.europa.eu/eli/reg/2016/679/oj).

<sup>5</sup> Regulation (EU) No 260/2012 of the European Parliament and of the Council of 14 March 2012 establishing technical and business requirements for credit transfers and direct debits in euro and amending Regulation (EC) No 924/2009 (OJ L 94, 30.3.2012, pp. 22–37, ELI: http://data.europa.eu/eli/reg/2012/260/oj).

<sup>6</sup> Regulation (EU) 2023/1113 of the European Parliament and of the Council of 31 May 2023 on information accompanying transfers of funds and certain crypto-assets and amending Directive (EU) 2015/849 (OJ L 150, 9.6.2023, pp. 1–39, ELI: http://data.europa.eu/eli/reg/2023/1113/oj).

---
Slices: [`tracker.yaml` `extract_slices`](../../tracker.yaml) · siblings in this directory share the same structure.
