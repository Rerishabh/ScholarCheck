# ScholarCheck

![Patram](https://img.shields.io/badge/Patram-1.5-blue?style=flat&labelColor=333333)
![BharatGen](https://img.shields.io/badge/BharatGen-Playground-orange?style=flat&labelColor=333333)
![Track](https://img.shields.io/badge/Track%201-Paperwork%20on%20Autopilot-008080?style=flat&labelColor=333333)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white&labelColor=333333)
![Test Cases](https://img.shields.io/badge/Test%20Cases-15%20Packets-2EA44F?style=flat&labelColor=333333)
![Documents](https://img.shields.io/badge/Documents-6%20Types-6F42C1?style=flat&labelColor=333333)
![Evaluation](https://img.shields.io/badge/Evaluation-CSV%20%26%20XLSX-F2C94C?style=flat&labelColor=333333)
![GitHub](https://img.shields.io/badge/GitHub-ScholarCheck-181717?style=flat&logo=github&logoColor=white&labelColor=333333)

### Demo Video
[![ScholarCheck Demo Video](https://img.youtube.com/vi/7W6iQKrg8b0/maxresdefault.jpg)](https://youtu.be/7W6iQKrg8b0)

Watch the 2:54 walkthrough: https://youtu.be/7W6iQKrg8b0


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
- Detects incorrect document types through document validation.

## Review Outcomes

| Outcome | Meaning |
|---|---|
| READY | Required documents and configured checks pass. The packet is ready for administrative review. |
| REVIEW | A discrepancy, expiry, ambiguity, or uncertain field requires human attention. |
| INCOMPLETE | A required document or field is missing. |

**Important:** READY does not mean scholarship approval. Final eligibility and scholarship decisions remain with the university administration.

---

## Workflow Architecture

![ScholarCheck Patram 1.5 Workflow Architecture](assets/workflow-architecture.png)

The workflow follows these stages:

1. **Document Input:** Accepts the six scholarship documents.
2. **Document Extraction:** Extracts relevant structured fields from each document.
3. **Consistency Checks:** Evaluates completeness and cross-document consistency.
4. **Scholarship Officer Review:** Routes cases for review and correction where required.
5. **Final Decision:** Produces the appropriate review outcome.

---

## Evaluation Dataset

ScholarCheck includes **15 synthetic test cases**, each containing six PDF documents, for a total of **90 synthetic documents**.

### Test Case Matrix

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

### Observed Evaluation Results

| Test ID | Observed Decision | Checks (Passed / Flagged / Failed) | Key Finding |
|---|---|---|---|
| TC-01 | Baseline completed | 14 / 0 / 0 | Happy-path baseline passed all 14 checks. |
| TC-02 | See exported results | See CSV | Name mismatch scenario evaluated. |
| TC-03 | See exported results | See CSV | Bonafide roll number mismatch scenario evaluated. |
| TC-04 | See exported results | See CSV | Institution mismatch scenario evaluated. |
| TC-05 | See exported results | See CSV | Family income mismatch scenario evaluated. |
| TC-06 | See exported results | See CSV | Expired income certificate scenario evaluated. |
| TC-07 | See exported results | See CSV | Fee discrepancy scenario evaluated. |
| TC-08 | Passed verification | Not available | Failed marksheet result passed verification, exposing a false negative. |
| TC-09 | Marked for human review | 13 / 1 / 0 | Missing IFSC code was detected and flagged. |
| TC-10 | Marked for human review | 13 / 1 / 0 | Account holder mismatch: Rohan Sharma vs. Aarav Sharma. |
| TC-11 | Marked for human review | 13 / 1 / 0 | Roll number mismatch: 2026EC042 vs. 2026CS042. |
| TC-12 | Marked for human review | 13 / 1 / 0 | Incorrect document resulted in unreadable fee amount and payment date. |
| TC-13 | Marked for human review | 13 / 1 / 0 | Missing/unreadable family annual income was flagged. |
| TC-14 | Passed every check | 14 / 0 / 0 | Minor name variation, Arav Sharma vs. Aarav Sharma, was accepted. |
| TC-15 | Rejected at extraction | N/A | Document-type guard detected an incorrect document in the marksheet input and stopped processing. |

**Note:** Exact check counts and timings for TC-02 through TC-08 are not reproduced here because the corresponding detailed exports are required to verify them. TC-15 stopped before the Review and Decision stages, so its check count is not applicable.

---

## Key Evaluation Findings

### 1. Mismatch and Missing-Field Detection

TC-09 through TC-13 demonstrated that the workflow could identify missing information, identity discrepancies, and extraction problems and route these cases for human review.

### 2. False Negative: Failed Marksheet

TC-08 exposed an important limitation: a marksheet containing a failed result passed verification.

This indicates that document extraction and consistency checks alone are insufficient unless academic result status is explicitly enforced as a review condition.

### 3. Name Variation Handling

TC-14 tested the difference between `Arav Sharma` and `Aarav Sharma`.

The workflow accepted the variation and passed all 14 checks. Although this demonstrates tolerance for minor spelling differences, identity-sensitive cases should receive careful human review rather than relying exclusively on automatic normalization.

### 4. Document-Type Validation

TC-12 and TC-15 demonstrated two different failure-handling behaviors:

- **TC-12:** An incorrect document in the Fee Receipt input resulted in unreadable extracted fields and human review.
- **TC-15:** An incorrect document in the Marksheet input was detected by the document-type guard, stopping execution before the Review and Decision stages.

This demonstrates the importance of validating document types before relying on extracted information.

---

## Performance Observations

Parallel extraction measurements were recorded for TC-09 through TC-14.

| Test Case | Parallel Extraction Time | Approximate Time Saved |
|---|---:|---:|
| TC-09 | 5.2 seconds | 5.5 seconds |
| TC-10 | 4.8 seconds | 6.0 seconds |
| TC-11 | 3.4 seconds | 3.6 seconds |
| TC-12 | 3.3 seconds | 3.8 seconds |
| TC-13 | 3.1 seconds | 3.4 seconds |
| TC-14 | 4.8 seconds | 5.8 seconds |
| TC-15 | 2.4 seconds | 1.2 seconds |

For TC-09 through TC-14, parallel extraction completed in approximately **3.1 to 5.2 seconds**.

These measurements indicate the potential efficiency benefits of parallel document extraction compared with sequential processing.

*Note: These are observed execution measurements from the test runs, not guaranteed production performance benchmarks.*

---

## Repository Structure

```text
ScholarCheck/
│
├── workflow/
│   └── ScholarCheck_v3_tc15_updated.json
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
        ├── tc01_results.csv
        ├── tc02_results.csv
        ├── ...
        └── tc15_results.csv
```

*The repository structure above describes the intended organization. Individual result filenames and workflow versions should match the files actually committed to GitHub.*

---

## Technology

- **Workflow Platform:** BharatGen Playground
- **AI Model:** Patram 1.5
- **Workflow Design:** No-code document processing and verification
- **Evaluation:** Synthetic PDF test packets, CSV, and XLSX exports
- **Test Generation:** Python
- **Version Control:** Git and GitHub

---

## Limitations and Future Improvements

The evaluation revealed several areas for improvement:

- Add explicit validation rules for academic result status.
- Strengthen identity verification for minor name variations.
- Standardize document-type validation across all six document inputs.
- Improve handling of unreadable and incomplete documents.
- Expand the evaluation suite with additional document layouts and edge cases.
- Continue testing with more diverse synthetic scholarship application packets.

---

## Responsible Use

ScholarCheck is designed as an administrative assistance tool.

It does not automatically approve or reject scholarship applications, award scholarships, or authorize financial transactions.

Cases involving discrepancies, uncertain information, or extraction failures should be reviewed by a human administrator.

The system is intended to support administrative efficiency while preserving human oversight in scholarship document verification.

---

## Hackathon

**Patram Innovision Hackathon by BharatGen**

**Track 1:** Paperwork on Autopilot

**Project:** ScholarCheck

**Repository:** https://github.com/Rerishabh/ScholarCheck

---
