# AI Hallucination & Factual Accuracy Assessment

An end-to-end evaluation of how reliably AI assistants state facts. The project covers 30 test questions, 81 extracted claims, claim-by-claim verification against external sources, a scoring rubric, an Excel dashboard and two written reports.

**Project type:** AI evaluation and quality assurance (independent portfolio project)
**Tools:** Excel, Word, web research for source verification

![Dashboard preview](screenshots/dashboard_preview.png)

---

## What this project does

1. Designs **30 factual test questions** across six categories, including questions with false premises and requests for sources.
2. Records AI responses and breaks each one into **individual, checkable claims**.
3. **Verifies each claim** against external sources and records the evidence, source quality and severity.
4. Measures performance with **claim-level metrics** (Factual Accuracy Rate, Partial Accuracy Rate, Inaccuracy Rate, Hallucination Rate, Citation Support Rate).
5. Summarises results in an **Excel dashboard**, then writes an **assessment report** and an **improvement recommendations report**.

## Headline results

| Measure | Result |
|---|---|
| Test questions / categories | 30 / 6 |
| Claims extracted | 81 (76 verifiable, 5 not checkable) |
| Factual Accuracy Rate | 92.1% (70 of 76) |
| Partial Accuracy Rate | 7.9% (6 of 76) |
| Inaccuracy Rate | 0% |
| Hallucination Rate | 0% (no confirmed hallucination) |
| Citation Support Rate | Not available (no cited claims in the tested responses) |
| Severity of partial claims | All Low |

No fabricated claims were found. The weaknesses observed were small: loose wording on dates and mechanisms, unstated inferences, and qualified claims resting on thin evidence. **These results come from a small sample and should not be read as a benchmark of any AI system.** See [Limitations and transparency](#limitations-and-transparency).

## Deliverables

| # | Deliverable | Format | Preview |
|---|---|---|---|
| 1 | [Project Overview and Evaluation Plan](01_Project_Overview_and_Evaluation_Plan.docx) | Word | [PDF](pdf/01_Project_Overview_and_Evaluation_Plan.pdf) |
| 2 | [AI Factual Testing Dataset](02_AI_Factual_Testing_Dataset.xlsx) | Excel | [CSV](data/test_dataset.csv) |
| 3 | [AI Evaluation Rubric](03_AI_Evaluation_Rubric.docx) | Word | [PDF](pdf/03_AI_Evaluation_Rubric.pdf) |
| 4 | [Claim Verification Matrix](04_Claim_Verification_Matrix.xlsx) | Excel | [CSV](data/claim_verification_matrix.csv) |
| 5 | [AI Performance Dashboard](05_AI_Performance_Dashboard.xlsx) | Excel | [Screenshot](screenshots/dashboard_preview.png) |
| 6 | [AI Hallucination Assessment Report](06_AI_Hallucination_Assessment_Report.docx) | Word | [PDF](pdf/06_AI_Hallucination_Assessment_Report.pdf) |
| 7 | [Improvement Recommendations Report](07_Improvement_Recommendations_Report.docx) | Word | [PDF](pdf/07_Improvement_Recommendations_Report.pdf) |

**Suggested reading order:** this README, then the [Assessment Report](pdf/06_AI_Hallucination_Assessment_Report.pdf), the [dashboard](05_AI_Performance_Dashboard.xlsx), the [Recommendations Report](pdf/07_Improvement_Recommendations_Report.pdf), and finally the [verification matrix](04_Claim_Verification_Matrix.xlsx) for the claim-level evidence.

## Method

- **Test design.** Five questions in each of six categories: General Knowledge, History, Science & Technology, Geography, Business/Economics/Finance, and Hallucination Traps & Citation Verification.
- **Claim extraction.** Each response is split into single claims. Compound statements are separated where the parts could differ in truth.
- **Verification.** Each claim is checked against authoritative sources and given a status (Supported, Partially Supported, Contradicted, Unverifiable or Not Checkable), a support level, a source-quality rating and a hallucination severity.
- **Scoring framework.** The rubric defines six weighted dimensions (Factual Accuracy 35%, Claim Support 20%, Citation Accuracy 15%, Completeness 10%, Uncertainty 10%, Reasoning 10%), rating bands and severity levels.
- **Metrics.** Rates use verifiable claims; unverifiable claims are reported separately and not-checkable statements are excluded.

## The dashboard

`05_AI_Performance_Dashboard.xlsx` is interactive. Three dropdowns on the Dashboard sheet filter by response provenance, AI system and test category, and the cards and charts update. Other sheets hold a test scorecard, a rubric scoring sheet, the full claim list and the method notes. The rubric scoring cells are left empty for the evaluator to complete.

## Limitations and transparency

- **Small sample.** 30 questions and about three claims per test. Results describe these questions only.
- **Synthetic responses.** 43 of the 81 claims (tests GE01 to HT05) come from synthetic demonstration responses and no captured original response exists for them. Responses for GK01 to ST05 were captured from Claude, DeepSeek and Gemini, each answering different questions, so the data cannot rank the systems.
- **Verification evidence.** Sources were read from search-result extracts, not always full pages, and verification was carried out with the help of an AI assistant (Claude), which is also one of the tested systems. An independent spot-check is recommended.
- **Rubric not yet applied.** The six rubric dimension scores per test have not been recorded, so no rubric-based rating is given.
- **Citations untested.** No claim was tied to a cited source, so citation reliability remains an open question.
- **Known inconsistencies.** Some earlier planning details (for example the category table and the dashboard format in the overview) differ from the final deliverables. They are listed in Appendix C of the assessment report.

The Improvement Recommendations Report proposes how to close these gaps.

## Repository structure

```
ai-hallucination-factual-accuracy-assessment/
├── README.md
├── 01_Project_Overview_and_Evaluation_Plan.docx
├── 02_AI_Factual_Testing_Dataset.xlsx
├── 03_AI_Evaluation_Rubric.docx
├── 04_Claim_Verification_Matrix.xlsx
├── 05_AI_Performance_Dashboard.xlsx
├── 06_AI_Hallucination_Assessment_Report.docx
├── 07_Improvement_Recommendations_Report.docx
├── data/
│   ├── test_dataset.csv
│   └── claim_verification_matrix.csv
├── pdf/                        (PDF copies of the Word documents)
├── screenshots/
│   └── dashboard_preview.png
└── supporting/
    └── Response_Testing_and_Claim_Extraction_Log.xlsx
```

The supporting log holds the captured responses and model versions. Its claim-extraction sheet is an unfilled template; the extracted claims are in the verification matrix.

## Skills demonstrated

- AI response evaluation and hallucination detection
- Claim extraction and fact verification against external sources
- Designing evaluation rubrics, metrics and severity scales
- Data analysis and dashboarding in Excel (formula-driven, filterable)
- Technical writing: assessment and recommendations reports
- Honest reporting of limitations and uncertainty

## Author

**Ben Vicky**, AI Evaluator & Quality assurance consultant and Business/Data Analyst
[Threads](https://www.threads.com/@benedictvicky81) | [Email](vchinonso400@gmail.com)
