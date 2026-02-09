# Midjoiners Olist JDE Final Project
Sprint 1 & Sprint 2 – Fabric-Only Seller Analytics Pipeline

---

## 1. Overview

This repository contains the Sprint 1 and Sprint 2 implementation of the Olist JDE Final Project.
The project delivers an end-to-end analytical pipeline using a **Fabric-only architecture**, following the **Bronze → Silver → Gold → Semantic Model → BI** pattern.

Sprint 1 focuses on a single analytical use case:

**Seller Daily Performance**  
Grain: seller × day

The primary objective is to produce a **trusted Gold table** that can be consumed directly by Power BI without dependency on upstream layers.

Sprint 2 extends the Sprint 1 foundation by introducing physically separated Bronze, Silver, and Gold lakehouses, shortcut-based connectivity, and a governed fact + dimension star schema in Gold. While Sprint 1 prioritised delivery speed and end-to-end clarity, Sprint 2 focuses on BI-readiness, governance, and industry-standard analytical modelling.

---

How to Read This Documentation

This project is documented across several short, purpose-specific files. Start with this README to understand the system architecture, data layers, and overall governance model. Refer to PROJECT_OVERVIEW.md for the business context and problem framing. Use GOLD_KPI_CONTRACT.md to review the authoritative KPI definitions and grain rules enforced in Gold.

Layer handover expectations and validation boundaries are documented in the respective handover files (Silver, Gold, and BI), while WAYS_OF_WORKING.md describes team governance, access rules, validation responsibilities, and promotion criteria across Sprint 1 and Sprint 2.

Each document serves a distinct purpose and is intentionally kept concise.
Readers interested in upstream-downstream contracts should refer to the Silver, Gold, and BI handover documents.

---

## 2. Architecture Summary

The diagram below represents the Sprint 1 logical architecture. 
Sprint 2 differs primarily in physical separation and governance; the logical flow remains consistent.

```
CSV / API Extract
  ↓
Bronze (br_*)
  ↓
Silver Dev (sl_dev_* / sl_stub_*)
  ↓
Silver (sl_*) – PO promoted
  ↓
Gold Dev (gold_dev_*)
  ↓
Gold (gold_*) – PO promoted
  ↓
Semantic Model
  ↓
Power BI
```

**Key rule**
- Power BI reads **Gold only**
- No BI joins to Silver or Bronze


## 3. Architecture Evolution: Sprint 1 vs Sprint 2

### Sprint 1 – Fabric-Only (Single Lakehouse)

* All medallion layers (Bronze, Silver, Gold) implemented within a single Fabric Lakehouse
* Logical separation enforced via naming conventions and read/write discipline
* Pre-aggregated Gold tables designed for direct BI consumption
* Promotion enforced via dev vs promoted tables and PO approval

*Figure: Sprint 1 Fabric-only architecture with a single lakehouse and pre-aggregated Gold*
![Sprint 1 Fabric-Only Architecture](docs/diagrams/sprint1_fabric_architecture.png)

### Sprint 2 – Fabric-Only (Separated Lakehouses + Governance)

* Separate Fabric Lakehouses for Bronze, Silver, and Gold
* Shortcuts used to connect layers while preserving isolation
* Gold redesigned as a fact + dimension star schema
* BI semantic model points only to promoted Gold tables
* Gold promotion is virtual and governance-based, not a physical table move

*Figure: Sprint 2 Fabric-only architecture with separated lakehouses, shortcuts, and governance-based Gold promotion*
![Sprint 2 Fabric-Only Architecture](docs/diagrams/sprint2_fabric_architecture.png)

### Sprint 2 – Lakehouse Setup and Data Migration

In Sprint 2, Bronze, Silver, and Gold are physically separated into distinct Fabric lakehouses to improve governance, isolation of responsibilities, and BI readiness.

**Lakehouses created (within the same workspace as the shared lakehouse):**
- `lh_olist_bronze`
- `lh_olist_silver`
- `lh_olist_gold`

All lakehouses were created in the same workspace as the original shared lakehouse to simplify lineage tracking, controlled baseline migration, and validation.

**Initial data migration approach:**
- Fabric Pipelines were used to copy existing tables from the shared lakehouse into the new Bronze, Silver, and Gold lakehouses.
- Source: OneLake
- Scope: All tables belonging to the respective layer
- Load mode: Overwrite
- This provided a clean baseline while preserving historical consistency.

The same controlled baseline migration pattern was applied independently to Bronze, Silver, and Gold.

**Post-copy validation:**
- Each new lakehouse was validated independently.
- Basic parity checks were performed using SQL:
  - `SELECT COUNT(*)`
  - `SELECT TOP 10`
- Row counts, schemas, and column structures were compared against the original shared lakehouse to confirm successful migration.
- These checks validated physical data parity, not business semantics.

**Shortcut-based connectivity (Sprint 2 design):**
- Shortcuts were created from:
  - Bronze → Silver
  - Silver → Gold
- This allows downstream layers to read upstream data directly without physical duplication.
- Gold engineers read only promoted Silver tables (`sl_*`) via shortcuts.
- BI never reads Bronze or Silver directly.

This setup enables physical separation of duties while preserving traceability, minimizing data duplication, and enforcing clean medallion boundaries.

---

## 4. Sprint 1 Scope and Role Workload Considerations

In a medallion architecture, the Silver layer typically interacts with multiple source tables to perform data cleaning, type standardisation, join stabilisation, and grain control. As a result, Silver work can appear broader in scope compared to Gold and BI layers, which intentionally operate on a smaller number of curated outputs.

For Sprint 1, Silver responsibilities were intentionally limited to only the tables required to support the seller daily performance use case. Broader data enrichment and additional source tables are deferred to future sprints.

Gold and BI scopes are narrower by design, focusing on business KPI definition, aggregation correctness, semantic modelling, and analytical clarity rather than volume of tables. This workload distribution reflects real-world medallion patterns and ensures each role delivers distinct, assessable outcomes.

To ensure consistency and reduce integration risk in Sprint 1, the Silver layer was owned by a single engineer (lead). This was an intentional design choice to stabilise schema decisions, grain enforcement, and transformation logic. Risks associated with single-owner development were mitigated through dev vs promoted table separation, PO-controlled promotion, and downstream validation via Gold and BI consumption.

For Sprint 1, all medallion layers were implemented within a single Fabric Lakehouse for simplicity and clarity. Separation between Bronze, Silver, and Gold is enforced logically through naming conventions, read/write discipline, and semantic model boundaries rather than physical Lakehouse separation. This approach keeps the architecture lightweight while remaining extensible; physical separation is introduced in Phase 2 through Azure-native Bronze ingestion and Fabric shortcuts.

These scope and ownership decisions are specific to Sprint 1. Sprint 2 revisits these choices to introduce separation of duties, independent validation, and BI-oriented governance.

---

## 5. Sprint 2 Governance Update

- In Sprint 2, Gold promotion is virtual and declared only after Gold build, BI validation, and PO confirmation (six-eyes check)

- **Governance outcome** – Sprint 2 surfaced issues (duplicate dimensions, join explosions) that were hidden in Sprint 1 due to pre-aggregated Gold and single-lakehouse design.

---

## 6. Medallion Layer Responsibilities

### Bronze
- Raw data ingestion
- All columns ingested as STRING
- Tables overwritten intentionally
- No cleaning or interpretation

### Silver
- Data preparation and standardization
- Data type ownership
- Grain enforcement and deduplication
- Safe foundation for aggregation

### Gold
- Business logic and KPI computation
- Fact and dimension modelling with seller × day as the primary analytical grain
- Treated as BI-facing analytical contract. 
- Business measures are defined in the BI semantic model using Gold facts and dimensions as governed inputs.
- Sprint 2 Gold intentionally excludes order-level entities such as payments and reviews from seller-level facts to preserve grain correctness and aggregation safety.

---

## 7. Governance Model

- Development tables (`*_dev`, `*_stub`) are used for iteration
- In Sprint 2 Gold, development iteration occurs in notebooks and tables are rebuilt in-place; dev table prefixes are not exposed for BI consumption.
- Promotion to shared Silver (`sl_*`) and Gold (`gold_*`) requires PO approval
- Gold tables are considered authoritative for analytics and reporting
- In Sprint 2, Silver promotion involves physical table promotion after validation, while Gold promotion is governance-based (virtual promotion) and gated by BI readiness

---

## 8. Related Documentation

- **PROJECT_OVERVIEW.md** – Business context and problem framing
- **GOLD_KPI_CONTRACT.md** – Canonical KPI definitions and rules
- **WAYS_OF_WORKING.md** – Team governance and access rules

---

## 9. Future Improvements / Production Considerations

Sprint 2 introduces physical separation of Bronze, Silver, and Gold. In a full production setting, this pattern can be extended further with Azure-native ingestion, stricter access control, and automated promotion pipelines.

## 10. Project Scope & Effort Context

This project was executed as part of a bootcamp running from **06 Jan 2026 to 06 Feb 2026** (approximately one month).

Key context:
- The project was developed within a **compressed timeline** alongside full-day classes, assessments, and other bootcamp commitments.
- Active development time was therefore not continuous, but carried out in focused sprint windows.
- Sprint 1 prioritised end-to-end correctness, validation, and a stable analytical baseline.
- Sprint 2 expanded the scope to include dimensional modeling, star schema design, BI-safe aggregation, and governance.
- Significant effort was spent on grain alignment, join safety, KPI validation, and handover documentation.

Excluding documentation and presentation preparation, the project represents approximately **20–30 calendar days of focused engineering and analytics effort**, which is consistent with small-scale, real-world analytics projects delivered under similar constraints.

End of README.
