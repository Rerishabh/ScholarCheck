# ScholarCheck


![Patram](https://img.shields.io/badge/Patram-1.5-blue?style=flat&labelColor=333333)
![BharatGen](https://img.shields.io/badge/BharatGen-Playground-orange?style=flat&labelColor=333333)
![Track](https://img.shields.io/badge/Track%201-Paperwork%20on%20Autopilot-008080?style=flat&labelColor=333333)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white&labelColor=333333)
![Test Cases](https://img.shields.io/badge/Test%20Cases-15%20Packets-2EA44F?style=flat&labelColor=333333)
![Documents](https://img.shields.io/badge/Documents-6%20Types-6F42C1?style=flat&labelColor=333333)
![Evaluation](https://img.shields.io/badge/Evaluation-CSV%20%26%20XLSX-F2C94C?style=flat&labelColor=333333)
![GitHub](https://img.shields.io/badge/GitHub-ScholarCheck-181717?style=flat&logo=github&logoColor=white&labelColor=333333)


### Automated Indian University Scholarship Document Verification

**Every document checked. Every discrepancy explained. No silent rejections.**

ScholarCheck is an automated document verification workflow built for the **Patram Innovision Hackathon by BharatGen**, under Track 1: Paperwork on Autopilot.

It helps university administrators review scholarship application packets by extracting information, checking document completeness, and identifying inconsistencies across submitted documents.

---

## Problem Statement

Scholarship applications typically involve multiple documents that must be manually reviewed and cross-checked. This process is time-consuming, repetitive, and vulnerable to human error.

Missing information, mismatched student details, expired certificates, and inconsistent financial records can delay scholarship processing.

## Our Solution

ScholarCheck uses **Patram 1.5** to automate document extraction and verification across six document categories.

### Supported Documents

1. Scholarship Application Form
2. Bonafide / Admission Certificate
3. Family Income Certificate
4. Previous Semester Marksheet
5. Fee Receipt
6. Bank Account Proof

### Key Capabilities

- Extracts structured information from submitted documents.
- Checks student identity and roll number consistency.
- Compares institution details across documents.
- Identifies discrepancies in family income information.
- Checks income certificate validity dates.
- Compares claimed fees with payment receipts.
- Identifies missing or unreadable information.
- Routes uncertain cases for human review.

## Review Outcomes

| Outcome | Meaning |
|---|---|
| READY | Required documents and configured checks pass. The packet is ready for administrative review. |
| REVIEW | A discrepancy, expiry, ambiguity, or uncertain field requires human attention. |
| INCOMPLETE | A required document or field is missing. |

**Important:** READY does not mean scholarship approval. Final eligibility and scholarship decisions remain with the university administration.

---

## Workflow Architecture

The workflow follows these stages:

1. **Document Input:** Accepts the six scholarship documents.
2. **Document Extraction:** Extracts relevant structured fields.
3. **Consistency Checks:** Evaluates completeness and cross-document consistency.
4. **Scholarship Officer Review:** Routes cases for review and correction where required.
5. **Final Decision:** Produces the appropriate review outcome.

---

## Evaluation Dataset

ScholarCheck includes **15 synthetic test cases**, each containing six PDF documents.

| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| TC-01 | Happy Path | READY |
| TC-02 | Name Mismatch on Fee Receipt | REVIEW |
| TC-03 | Roll Number Mismatch on Bonafide | REVIEW |
| TC-04 | Institution Mismatch | REVIEW |
| TC-05 | Family Income Mismatch | REVIEW |
| TC-06 | Expired Income Certificate | REVIEW |
| TC-07 | Claimed Fee Exceeds Receipt | REVIEW |
| TC-08 | Marksheet Result is FAIL | REVIEW |
| TC-09 | Missing IFSC Code | INCOMPLETE |
| TC-10 | Account Holder Name Mismatch | REVIEW |
| TC-11 | Roll Number Mismatch on Marksheet | REVIEW |
| TC-12 | Wrong Document Submitted as Fee Receipt | INCOMPLETE |
| TC-13 | Blank Income Certificate | INCOMPLETE |
| TC-14 | Minor Student Name Typo | REVIEW |
| TC-15 | Blurred Marksheet | REVIEW |

All test documents use synthetic data and are intended for controlled evaluation.

## Repository Structure

```text
ScholarCheck/
│
├── workflow/
│   └── ScholarCheck_v3_final.json
│
├── scripts/
│   └── generate_all_tests.py
│
├── test_cases/
│   ├── TC-01-Happy-Path/
│   ├── TC-02-Name-Mismatch-Receipt/
│   ├── TC-03-Roll-Mismatch-Bonafide/
│   ├── TC-04-Institution-Mismatch/
│   ├── TC-05-Income-Mismatch/
│   ├── TC-06-Expired-Income-Cert/
│   ├── TC-07-Fee-Exceeds-Receipt/
│   ├── TC-08-Marksheet-Fail/
│   ├── TC-09-Missing-IFSC/
│   ├── TC-10-Account-Holder-Name-Mismatch/
│   ├── TC-11-Roll-Mismatch-Marksheet/
│   ├── TC-12-Wrong-Document-Receipt/
│   ├── TC-13-Blank-Income-Cert/
│   ├── TC-14-Name-Minor-Typo/
│   └── TC-15-Blurred-Marksheet/
│
└── evaluation/
    ├── expected_outcomes.csv
    ├── tc01_results.csv
    ├── tc01_results.xlsx
    └── results/
```

## Evaluation Status

- **TC-01:** Baseline execution completed. Results exported in CSV and XLSX formats.
- **TC-02 to TC-15:** Pending execution and evaluation.

Expected outcomes are maintained separately from actual execution results to support transparent and reproducible evaluation.

## Technology

- **Workflow Platform:** BharatGen Playground
- **AI Model:** Patram 1.5
- **Workflow Design:** No-code document processing and verification
- **Evaluation:** Synthetic PDF test packets, CSV, and XLSX exports
- **Version Control:** Git and GitHub

## Responsible Use

ScholarCheck is designed as an administrative assistance tool.

It does not automatically approve or reject scholarship applications, award scholarships, or authorize financial transactions. Cases involving discrepancies or uncertainty should be reviewed by a human administrator.

---

## Hackathon

**Patram Innovision Hackathon by BharatGen**

**Track 1:** Paperwork on Autopilot

**Project:** ScholarCheck

**Repository:** https://github.com/Rerishabh/ScholarCheck

---
