# Gold KPI Contract
Sprint 1 & Sprint 2 – Seller Performance Analytics

---

## 1. Canonical Gold Outputs

### Sprint 1
**Table name:** gold_seller_daily_perf

This table is the authoritative analytical output for Sprint 1 and is designed for direct BI consumption.

### Sprint 2
Sprint 2 redesigns Gold into a fact + dimension model. The canonical analytical outputs are:

- **fact_seller_daily_sales** (primary fact)
- Supporting dimensions (e.g. seller, date)

### Sprint 2 (Optional / Advanced Analysis)
- **fact_order_items** (line-item grain)

This table supports deeper analysis such as product mix, item-level revenue, and order composition.  
It is not the primary KPI contract and must not be used to redefine seller-level daily KPIs.

Sprint 1 and Sprint 2 outputs are intentionally separated to preserve contract stability.

**Note on Order-Level Data**
Order-level entities such as payments and reviews are explicitly excluded from seller × day KPI computation due to grain mismatch. These entities must not be used to redefine or override seller-level KPIs unless modeled as separate order-level fact tables.

---

## 2. Grain (Non-Negotiable)

### Sprint 1
One row per:
- seller_id
- order_date

Any violation of this grain is considered a defect.

### Sprint 2
**fact_seller_daily_sales** must contain exactly one row per:
- seller_id
- date_key (calendar day)

Dimension tables must contain one row per business key (e.g. seller_id, date_key).

### Optional (Sprint 2)
**fact_order_items** grain:
- one row per order_id × order_item_id

Validation expectations:
- Grain is strictly one row per order_id × order_item_id
- No fan-out when joined to dimensions
- Aggregations reconcile with seller × day facts

This grain must remain isolated from seller × day KPIs unless explicitly aggregated.

---

## 3. KPIs Included

### Sprint 1 (Pre-Aggregated Gold)

Mandatory KPIs:
- total_orders
- delivered_orders
- late_delivered_orders
- on_time_delivered_orders
- has_late_delivery
- avg_delivery_duration_days
- avg_early_delivery_days

Optional (if data is available and validated):
- total_revenue
- avg_review_score

### Sprint 2 (Fact-Based Gold)

KPIs are computed at the same seller × day grain but exposed via:
- measures derived from fact tables
- dimension joins (not re-aggregation)

Measures are defined in the Power BI semantic model (measure table), using Gold fact and dimension tables as governed inputs.

KPI definitions remain consistent with Sprint 1 unless explicitly versioned.

---

## 4. Contract Rules

### Gold must:
- Apply business logic and KPI computation only
- Enforce grain correctness at write time
- Produce BI-safe outputs (no fan-out on joins)
- Read only promoted Silver tables in Sprint 2

### Gold must not:
- Clean raw data
- Reinterpret order or delivery statuses
- Fix join or duplication issues originating in Silver
- Compensate for upstream defects
- Rely on BI to correct grain or KPI logic
- Use order-item level data to redefine or override seller × day KPIs

---

## 5. Stability and Governance Expectations

### Sprint 1
- KPI definitions are Sprint-1 versioned
- Changes require agreement and re-validation
- BI assumes Gold KPIs are stable and trusted
- Gold KPIs are validated against historical versions using Delta time travel before promotion
- BI logic must not re-derive delivery or KPI definitions already owned by Gold

### Sprint 2
- Gold promotion is governance-based (virtual promotion)
- Promotion occurs only after:
  - Gold build completion
  - BI validation (key uniqueness, join safety)
  - PO confirmation (six-eyes check)
- Semantic models must point only to promoted Gold tables
- Any KPI or grain change requires explicit contract update

---

## 6. Sprint 2 Learning (Context)

Sprint 2 surfaced issues (e.g. duplicate dimensions, join explosions) that were not visible in Sprint 1 due to pre-aggregated Gold outputs. This reinforced the importance of overwrite semantics, strict grain enforcement, and BI-led validation before Gold promotion.

These checks are now mandatory parts of the Sprint 2 Gold contract.

---

End of document.
