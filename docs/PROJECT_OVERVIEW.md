# Project Overview
Olist JDE Final Project – Sprint 1 & Sprint 2

---

## 1. Project Objective

The objective of this project is to design and implement a governed, end-to-end analytics pipeline using the Olist e-commerce dataset.  
The pipeline transforms raw operational data into trusted, business-ready insights using a Fabric-only implementation.

The project is delivered iteratively across sprints, progressively increasing architectural rigor, governance, and BI readiness.

---

## 2. Business Context

Olist operates a marketplace connecting sellers and customers. Seller performance directly affects customer satisfaction, logistics efficiency, and marketplace reputation.

Raw transactional data alone does not provide a unified view of seller behavior, making it difficult to identify performance drivers or operational issues across sales, delivery, reviews, and geography.

---

## 3. Master Problem Statement

Olist lacks a unified, data-driven view of seller performance that connects sales outcomes, delivery performance, customer reviews, product categories, and geographic demand.

This project aims to integrate multiple operational datasets to evaluate seller performance holistically, enabling informed decisions related to:
- Seller segmentation
- Operational support prioritization
- Logistics improvement
- Incentive and policy strategies

---

## 4. Sprint 1 Scope and Sub-Problem

Sprint 1 focuses on a narrowly scoped analytical use case:

**Seller Daily Performance**

Grain:
- One row per seller per calendar day

This scope was intentionally selected to demonstrate:
- Correct medallion layering
- Explicit grain control and deduplication
- Business-aligned KPI computation
- Clear BI consumption boundaries

Sprint 1 prioritizes end-to-end clarity, correctness, and explainability over architectural complexity.

---

## 5. Sprint 2 Scope and Evolution

Sprint 2 builds on the Sprint 1 foundation by evolving the architecture toward industry-standard analytical modelling and governance.

Key Sprint 2 objectives include:
- Introducing physically separated Bronze, Silver, and Gold lakehouses
- Redesigning Gold into a proper fact + dimension star schema
- Enforcing stricter promotion and validation gates before BI consumption
- Supporting more flexible BI analysis through dimensional modelling

While Sprint 1 uses pre-aggregated Gold tables to simplify BI consumption, Sprint 2 emphasizes data model correctness, join safety, and long-term extensibility.

**5A. Sprint 2 Infrastructure (Finalised)**

- Separate lakehouses were created for Bronze, Silver, and Gold
- Initial Sprint 1 Bronze and Silver tables were copied forward
- Shortcuts are used to preserve lineage and isolation
- This setup enables separation of duties and governed promotion
- The infrastructure was finalised after incorporating Silver handover feedback

---

## 6. Architectural Approach

The project follows a Fabric-only medallion architecture:

- **Bronze** captures raw data faithfully with no interpretation
- **Silver** prepares, standardizes, and enforces data quality and grain
- **Gold** applies business logic and exposes analytical contracts
- **BI** consumes Gold only

Governance is enforced through:
- Dev vs promoted table separation
- Validation handovers between layers
- PO-controlled promotion and virtual promotion gates (Sprint 2)

---

## 7. Success Criteria

### Sprint 1
Sprint 1 is considered successful when:
- Gold tables exist at seller × day grain
- Power BI reads only Gold tables
- KPI definitions are stable and documented
- The pipeline is explainable end-to-end

### Sprint 2
Sprint 2 is considered successful when:
- Gold fact and dimension tables conform to defined grains
- Dimension keys are unique and safe for BI joins
- BI validation confirms no fan-out or metric inflation
- Gold promotion occurs only after multi-role validation (six-eyes check)

---

End of document.
