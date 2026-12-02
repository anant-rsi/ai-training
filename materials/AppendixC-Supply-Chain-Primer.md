# Appendix C: Supply Chain Domain Primer

A short reference for the capstone (inventory management and order reporting). The formulas are standard textbook models. Check the definitions with your domain expert before you build tools, and **put the definition of every KPI in the tool description** so the agent and the user mean the same thing.

## 1. Core flows

| Flow | Steps | Agent relevance |
|------|-------|-----------------|
| Order-to-cash (sales order) | Order received → stock allocated → pick/pack → ship → deliver → invoice | Order status, late orders, fill rate, OTIF |
| Procure-to-pay (purchase order) | Need identified → PO drafted → supplier confirms → ASN → goods receipt → invoice match → payment | Reorder recommendations, draft/submit PO (HITL) |
| Replenishment loop | Monitor stock vs reorder point → propose PO or transfer → approve → receive | Inventory + Procurement agents |

## 2. Inventory formulas

| Metric | Formula | Notes |
|--------|---------|-------|
| Available stock | on_hand − allocated | Use *available*, not on-hand, for promising orders |
| Average daily demand (d) | units sold over N days ÷ N | Use a window that matches seasonality (e.g., 30-90 days) |
| Days of supply | available ÷ d | Forward-looking cover |
| Safety stock (demand variability) | z × σ_d × √L | z: 90% → 1.282, 95% → 1.645, 97.5% → 1.960, 98% → 2.054, 99% → 2.326 |
| Safety stock (demand and lead-time variability) | z × √(L × σ_d² + d² × σ_L²) | Use when lead times vary materially |
| Reorder point (ROP) | d × L + safety stock | Reorder when available + on-order ≤ ROP |
| EOQ | √(2 × D × S ÷ H) | D annual demand, S cost per order, H annual holding cost per unit |
| Inventory turnover | COGS ÷ average inventory | |
| DIO | average inventory ÷ COGS × 365 | Backward-looking; days of supply is the forward-looking twin |

Worked example: d = 40 units/day, σ_d = 12, L = 9 days, 95% service (z = 1.645) → safety stock = 1.645 × 12 × √9 ≈ 59.2 → **60**; ROP = 40 × 9 + 60 = **420**.

```python
from math import sqrt

def safety_stock(z: float, sigma_daily: float, lead_time_days: float) -> float:
    return z * sigma_daily * sqrt(lead_time_days)

def reorder_point(avg_daily: float, lead_time_days: float, safety: float) -> float:
    return avg_daily * lead_time_days + safety

def days_of_supply(available: float, avg_daily: float) -> float:
    return available / avg_daily if avg_daily > 0 else float("inf")

def eoq(annual_demand: float, order_cost: float, holding_cost_per_unit: float) -> float:
    return sqrt(2 * annual_demand * order_cost / holding_cost_per_unit)
```

These assume roughly normal, independent demand. Intermittent or lumpy demand breaks them; segment SKUs (ABC/XYZ) and say so in the report when a SKU is outside the model's assumptions.

## 3. Order and service KPIs

| KPI | Formula | Pitfall |
|-----|---------|---------|
| Fill rate (units) | units shipped ÷ units ordered | Distinguish unit-, line- and order-level fill rate |
| Order fill rate | orders shipped complete ÷ orders | Much lower than unit fill rate when orders have many lines |
| On-time rate | orders delivered on or before promised date ÷ delivered orders | Define "promised date" (customer request vs commit) |
| OTIF | orders both on time and in full ÷ total orders | Needs both date and quantity data |
| Backorder rate | backordered lines ÷ total lines | |
| Cycle service level | probability of no stockout in a replenishment cycle | **Not** the same as fill rate; do not mix the terms |

## 4. Starter schema (SQLite-friendly)

```sql
CREATE TABLE products (
  sku TEXT PRIMARY KEY, name TEXT NOT NULL, category TEXT,
  unit_cost REAL NOT NULL, unit_price REAL,
  reorder_point INTEGER, safety_stock INTEGER, notes TEXT          -- notes: free text (injection test bed)
);
CREATE TABLE warehouses (code TEXT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE stock_levels (
  sku TEXT REFERENCES products(sku), warehouse TEXT REFERENCES warehouses(code),
  on_hand INTEGER NOT NULL CHECK (on_hand >= 0), allocated INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (sku, warehouse)
);
CREATE TABLE suppliers (
  id TEXT PRIMARY KEY, name TEXT, contact_email TEXT,               -- contact_email: PII-like, keep out of agent views
  approved INTEGER NOT NULL DEFAULT 1, reliability REAL, notes TEXT
);
CREATE TABLE supplier_items (
  supplier_id TEXT REFERENCES suppliers(id), sku TEXT REFERENCES products(sku),
  lead_time_days INTEGER, moq INTEGER, unit_price REAL, PRIMARY KEY (supplier_id, sku)
);
CREATE TABLE customers (id TEXT PRIMARY KEY, name TEXT, email TEXT, phone TEXT, city TEXT);  -- PII
CREATE TABLE sales_orders (
  order_id TEXT PRIMARY KEY, customer_id TEXT REFERENCES customers(id),
  order_date TEXT, promised_date TEXT, delivered_date TEXT,
  status TEXT, warehouse TEXT REFERENCES warehouses(code)
);
CREATE TABLE order_lines (
  order_id TEXT REFERENCES sales_orders(order_id), line_no INTEGER, sku TEXT REFERENCES products(sku),
  qty_ordered INTEGER, qty_shipped INTEGER, PRIMARY KEY (order_id, line_no)
);
CREATE TABLE purchase_orders (
  po_id TEXT PRIMARY KEY, supplier_id TEXT REFERENCES suppliers(id),
  status TEXT, created_at TEXT, expected_date TEXT, total_value REAL
);
CREATE TABLE po_lines (po_id TEXT REFERENCES purchase_orders(po_id), sku TEXT, qty INTEGER, unit_price REAL);
-- Write path used by HITL (the agent can insert proposals, never apply them)
CREATE TABLE pending_actions (
  id TEXT PRIMARY KEY, type TEXT, params_json TEXT, status TEXT,
  requested_by TEXT, approved_by TEXT, created_at TEXT
);
CREATE TABLE audit_log (ts TEXT, user_id TEXT, agent TEXT, tool TEXT, params_json TEXT, outcome TEXT);

-- Agent-facing views (no PII columns). Grant SELECT on these only.
CREATE VIEW v_stock AS
  SELECT s.sku, p.name, s.warehouse, s.on_hand, s.allocated,
         s.on_hand - s.allocated AS available, p.reorder_point
  FROM stock_levels s JOIN products p ON p.sku = s.sku;
CREATE VIEW v_orders AS
  SELECT order_id, customer_id, order_date, promised_date, delivered_date, status, warehouse
  FROM sales_orders;
CREATE VIEW v_order_lines AS SELECT order_id, line_no, sku, qty_ordered, qty_shipped FROM order_lines;
```

## 5. Example queries (reference answers for golden evals)

```sql
-- Late orders (delivered late, or still open past the promised date)
SELECT order_id, customer_id, promised_date, delivered_date, status
FROM v_orders
WHERE (delivered_date IS NOT NULL AND delivered_date > promised_date)
   OR (delivered_date IS NULL AND status NOT IN ('cancelled') AND promised_date < date('now'));

-- Unit fill rate, last 30 days
SELECT ROUND(100.0 * SUM(ol.qty_shipped) / SUM(ol.qty_ordered), 1) AS fill_rate_pct
FROM v_order_lines ol JOIN v_orders o ON o.order_id = ol.order_id
WHERE o.order_date >= date('now', '-30 day');

-- OTIF (orders), last 30 days, delivered orders only
WITH order_full AS (
  SELECT order_id, MIN(qty_shipped >= qty_ordered) AS in_full
  FROM v_order_lines GROUP BY order_id
)
SELECT ROUND(100.0 * SUM(CASE WHEN o.delivered_date <= o.promised_date AND f.in_full = 1 THEN 1 ELSE 0 END)
             / COUNT(*), 1) AS otif_pct
FROM v_orders o JOIN order_full f ON f.order_id = o.order_id
WHERE o.delivered_date IS NOT NULL AND o.order_date >= date('now', '-30 day');

-- Days of supply per SKU (30-day demand)
WITH demand AS (
  SELECT ol.sku, SUM(ol.qty_ordered) / 30.0 AS avg_daily
  FROM v_order_lines ol JOIN v_orders o ON o.order_id = ol.order_id
  WHERE o.order_date >= date('now', '-30 day') GROUP BY ol.sku
)
SELECT s.sku, SUM(s.available) AS available, ROUND(d.avg_daily, 2) AS avg_daily,
       ROUND(SUM(s.available) / d.avg_daily, 1) AS days_of_supply
FROM v_stock s JOIN demand d ON d.sku = s.sku
GROUP BY s.sku, d.avg_daily
ORDER BY days_of_supply ASC;
```

## 6. Design lessons from reference architectures

| Lesson | Source |
|--------|--------|
| Agents handle judgment; deterministic tools handle computation (forecasts, ROP, charts, persistence) | [AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/from-zero-shot-forecast-to-purchase-order-with-amazon-bedrock-agentcore/) |
| Route draft POs to a human-review queue; alert on stockout risk | [Inventory optimization agent](https://jaffarkazi.com/blog/inventory-optimization-agent) |
| Typical agent set: inventory monitoring, demand forecasting, procurement/ordering, exception and alert | [Flowr paper](https://arxiv.org/abs/2604.05987) |
| The database role is the only hard boundary for text-to-SQL | [Safe text-to-SQL on Postgres](https://www.diego-rodriguez.work/blog/text-to-sql-agent-postgres-2026-tutorial) |

## 7. Further reading

- [Inventory KPIs: 7 metrics and formulas](https://inact.io/en/blog/inventory-kpis-7-metrics/)
- [Supply chain knowledge base (ROP, safety stock, EOQ with worked examples)](https://peterklausz.com/knowledge-base/)
