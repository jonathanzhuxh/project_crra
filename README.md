# China Regulatory Reporting Automation (CRRA)

**End-to-end data pipeline architecture for financial regulatory compliance — rebuilt in 3 months, designed to outlive both its builder and its software platform.**

> **[▶ Launch Interactive Visual Case Study (EN / 中文)](https://jonathanzhuxh.github.io/project_crra/)**  
> *Best for recruiters, hiring managers, and business leaders: includes interactive Before/After scenarios, a clickable system architecture map, and a 3+6 data model explorer with anonymised sample records.*

> *Disclaimer: This repository contains no proprietary code or data. The institution is anonymised, and all diagrams and sample records are redrawn/synthetic.*

---

## 30-Second Executive Summary

| Dimension | Before (Legacy 1.0) | After (CRRA 2.0) |
|---|---|---|
| **Data Structure** | Business facts & regulatory rules tangled in the same tables | **3+6 Data Model**: 3 immutable core tables + 6 business-owned amend tables |
| **Monthly Close** | 6+ FTE, 12+ manual Excel workarounds, 11pm reconciliation panic | **48 hours faster**, **3+ net FTE saved**, 100% automated GL & cross-report checks |
| **Regulatory Change** | Formal IT ticket + weeks of lead time + high risk of breaking other tables | **Same-day self-service** via configuration/mirror tables — zero IT wait |
| **Handover & Longevity** | Black-box logic; when the key person leaves, the system stops | **0 disruption on handover**; even survived bank-wide retirement of Dataiku |

---

## Choose Your Reading Path

- **Non-technical recruiters & executives (2 min):** Open the **[Interactive Visual Case Study (EN / 中文)](https://jonathanzhuxh.github.io/project_crra/)** for visual Before/After comparisons and plain-English explanations of every module.
- **Data architects, engineers & finance specialists (10 min):** Read **[ARCHITECTURE.md](ARCHITECTURE.md)** for the full 3+6 schema rationale, 50+ pipeline design, manual containment loop, and 6 architectural Q&As.
- **Engineering leadership & methodology (15 min):** Read **[PHILOSOPHY.md](PHILOSOPHY.md)** — Musk's 5-Step Process in banking, Sustainable Digitalisation, Day-2 Operations, and Low-Code in the Age of AI.

---

## My Role

**2023–2024.** I owned this project end to end, from diagnosis to delivery. I diagnosed the structural flaws in the legacy system, mapped the upstream data, designed the **3+6 data model** and overall architecture, defined regulatory and adjustment rules, built **50+ Dataiku pipelines** (ingestion, data quality, GL reconciliation, report generation, movement analysis, cross-validation), wrote the handover documentation, and trained the Finance business users who took over ownership. The one exception was the physical database creation of my data model in the bank's data warehouse, which the bank's technology team built.

---

## System Overview

![CRRA System Overview](assets/crra_overview_light.svg)

The core architectural insight is strict **separation of concerns**:
- **Layer 1 — 3 Core Tables (`Corp_Cust`, `Corp_Loan`, `Indiv_Loan`)**: Objective business truth. Never modified when regulatory policies change.
- **Layer 2 — 6 Amend Tables (3 Mirror Tables + `SP_Industry`, `SP_CustID`, `SP_Deal`)**: All overrides, policy tags, and legacy exceptions live here — maintained directly by Finance users without IT tickets.
- **Control & Reporting Suite (50+ Dataiku Pipelines)**: Automated ingestion (`Auto Query`), mandatory `Data Quality & GL Reconciliation` gate, a single auditable human safety valve (`Manual Amend`), and parallel reporting engines for **NFRA**, **PBOC** (including `Auto Rounding` feedback loop), and **20+ Regional Branches**.

**Built with:** `Dataiku` `SQL` `Confluence`

*Alteryx was the originally planned platform; the build was migrated to Dataiku in one month following a group policy shift. Python was considered and deliberately not used for maintainability reasons (see [Q&A](ARCHITECTURE.md#6-qa)).*

→ **[Read Full Architecture & Design Decisions](ARCHITECTURE.md)**  
→ **[Read Philosophy: Sustainable Digitalisation](PHILOSOPHY.md)**

---

## Outcomes

**Scope:** 900+ reports[^1] across NFRA and PBOC, covering 20+ branch entities.

| Metric | Result |
|---|---|
| Delivery timeline | **3 months** |
| Monthly FTE saved | **3+ (net)**[^2] |
| Reporting production time | **48 hours shorter**[^3] |
| System complexity reduction | **~50% (estimate)**[^4] |
| Validation | **100% pass rate** on automated cross-report checks and GL reconciliation rules[^5] |
| Organisational impact | **Adopted as bank-wide standard architecture** |

[^1]: Report count = report templates × reporting entities (branches).
[^2]: Baseline: at least 6 full-time staff on the process. Net of my own ongoing maintenance time after go-live.
[^3]: Reporting production time per submission cycle, shortened by 48 hours.
[^4]: Estimate: a dozen-plus manually maintained spreadsheets replaced by 6 standardised configuration tables.
[^5]: Every production run must pass all automated cross-report consistency checks and GL reconciliation rules before submission.

Beyond the numbers:
- **Outlived its builder:** Business users owned and maintained the system independently — zero operational disruption after my departure.
- **Outlived its platform:** When Dataiku was later retired following a group-level platform decision, the team didn't revert to spreadsheets — they migrated the transparent logic to a new tool.
- **Solved a years-old cross-framework gap:** A long-standing reconciliation failure between NFRA 1104 and EAST reports was resolved as a byproduct of shared data lineage.

---

## Part of a Three-Project Trilogy

1. **[Project ODEL (2021 — Prequel)](https://github.com/jonathanzhuxh/project_odel)** — Real-world case study: rebuilding undocumented OD/EL reporting with a 5-layer data model and Daily Hygiene (6 days → 30 min).
2. **Project CRRA (2023–2024 — This Repo)** — Real-world case study: scaling Sustainable Digitalisation to 900+ reports across 20+ branches.
3. **[Project Applepie (Cross-Industry Blueprint)](https://github.com/jonathanzhuxh/project_apple_pie)** — De-banked, cross-industry enterprise data operations blueprint distilling 10 methodologies into an AI + Python/SQL + White-Box Web Dashboard architecture.
