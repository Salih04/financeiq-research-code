# FinanceIQ research code

FinanceIQ began as my bachelor thesis at Bahçeşehir University (grade A), a study of Borsa Istanbul stocks. It asked one question: does a score built from one year's company fundamentals rank companies by the next year's return? A publication-lag audit on 4 October 2026 withdrew the capstone's original evidence, and it was replaced by a point-in-time evaluation. The project now continues as a research program aimed at papers. This repository holds the code, synthetic test fixtures and paper design documents. It holds no data and no results.

```mermaid
flowchart TD
    A["Capstone v1<br/>(private archive)"] -->|"publication-lag<br/>audit, 4 Oct 2026"| B["Original<br/>evidence<br/>withdrawn"]
    B --> C["Point-in-time<br/>evaluation<br/>(private archive)"]
    C --> D["Research<br/>program"]
    D --> E["This repository<br/>code, synthetic<br/>fixtures,<br/>79 synthetic<br/>tests"]
```

Public code repository: [https://github.com/Salih04/financeiq-research-code](https://github.com/Salih04/financeiq-research-code). Research support only; not investment advice.

This repository starts with a fresh Git root. It contains research and backend source,
the approved synthetic-only Kernel snapshot consumer, synthetic fixtures and paper
design documents. It contains no empirical dataset, result artifact or source-data
manifest. No investment edge is established by the software or synthetic tests.

The complete frozen Capstone v1 record, original manuscripts, all data, the app and
machine-of-record verification remain in the restricted private archive. The old
headline interpretation was withdrawn; empirical evidence and limitations remain
in that original record. This export grants no source-data redistribution rights.

The legacy frontend contains embedded empirical evaluation constants and unverified
fallback samples, so it is retained only in the archive. Root/backend test sources
and data-dependent pipelines are also retained there. This is a code reference and
synthetic boundary test package, not a deployable public Capstone demonstration.
No Docker build configuration or image is published.

## Verification

Run `python -B scripts/public_safe_tests.py` after installing
`requirements-public.txt`. It executes 79 synthetic tests across six suites.
The suites cover 16 PIT consumer checks, 21 research-core checks, 18 FIQ-07
membership-evidence checks, 8 development-window wire-shape checks, 4 pinned
native 2022 fixture interoperability checks, and 12 FIQ-07 F1/F2 contract
checks. The runner fails on missing tests, skips, or file-list drift.
It does not execute legacy pipelines, acquire data, query SQL or touch holdouts.
See [test accounting](docs/TEST_ACCOUNTING.md) for the private suite boundaries.

## How to read this repository

1. Read the opening of this file for what is and is not published. There is no data, no result file and no deployable app here.
2. Read the [research charter](docs/process/RESEARCH_CHARTER.md). It explains what the capstone was, what was withdrawn, and the rules the research program follows.
3. Read the [owner decision addendum](docs/research/OWNER_DECISION_ADDENDUM.md) to see which design decisions are adopted and which are still open or blocked.
4. Read the [test accounting](docs/TEST_ACCOUNTING.md) to see which tests run in public and which exist only in the private archive.
5. Run the synthetic tests (see Verification above) to check the public code.
6. Read the paper designs listed below.

## Research boundaries and papers

- [Governing Research Charter](docs/process/RESEARCH_CHARTER.md) and its
  [owner addendum](docs/research/OWNER_DECISION_ADDENDUM.md).
- [Paper 1 public methods edition](docs/paper1/draft.md). Empirical sections remain restricted.
- [Paper 2 design](docs/paper2/DESIGN.md) and [unregistered OSF draft](docs/paper2/OSF_PREREGISTRATION_DRAFT.md).
- [Paper 3 candidate design](docs/paper3/DESIGN_CARD.md).

The 2026-11-09 owner decision authorizes only contract design and invented
synthetic-only development of the read-only, one-way membership-evidence 1.0.0
consumer. Real delivery remains owner-private/local and depends on a merged
Kernel adapter, current rights and loaded development-window bundles. No
protected row access, study registration or experiments are authorized here.

The development-window wire-shape tests remain invented in-memory checks.
After Kernel PR #31 merged, public tests additionally read its byte-exact
invented 2022Q2-Q3 ROWS fixture from the native producer. This proves fixture
interoperability, not a live producer run or real source round-trip. Other
unprofiled years and actual custody remain gated. Generic protected-period
COUNTS_ONLY is not OD-1 clearance.

No registration, holdout access or experiment permission is created by
this export. Historical membership must not be reconstructed from current lists;
the capstone cohort is not the research universe. Missing stored values stay null.
All trials, including failures and abandonment, must be recorded. Outcomes never
flow back into PIT Kernel. Approved synthetic fixtures are unchanged; no new derived
public fixture was created. Future derived fixtures still require FO-4 review.
