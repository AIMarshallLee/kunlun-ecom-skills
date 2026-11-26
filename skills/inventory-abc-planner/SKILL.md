---
name: inventory-abc-planner
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Inventory turnover, ABC x Velocity segmentation, slow-mover root-cause diagnosis, and SKU-level replenishment calibration (safety stock, reorder point, order quantity) for e-commerce, wholesale, and retail operators. Prevents simultaneous overstocking of dead SKUs and stockouts of hero products. Activate when analyzing inventory health, slow-moving stock, stockouts, or reorder points.
---

# Inventory Turnover & ABC Planner

> "Too much inventory" and "constant stockouts" happen in the same warehouse when cash is trapped in dead C-items while hero A-items run out. Align every SKU's replenishment parameters to its **ABC value tier and real velocity**.

## 1. Core Inventory Formulas (Unify Basis First)

Lock 4 basis rules before computing: rolling 90-day window, moving-weighted cost (never mix retail price with cost), on-hand vs. in-transit separated, and calendar days.
```text
Avg Inventory Value = (Beginning Inventory + Ending Inventory) / 2
Inventory Turnover = Period COGS / Avg Inventory Value
Days on Hand (DOH) = Period Days / Inventory Turnover
SKU DOH = Current On-Hand Units / Avg Daily Units Sold (30d steady / 90d volatile)
Sell-Through Rate = Units Sold / Units Received
```
*(Cross-check store, category, and SKU-level DOH—variance must be `<= 5%`.)*

## 2. ABC x Velocity Matrix

- **ABC Tiers (Annualized Sales Value):** Class A (`<= 20%` of SKUs, `70–80%` of revenue), Class B (`15–25%` revenue), Class C (`5–10%` revenue).
- **Target Health Signals:** Overall sell-active rate `>= 85%`; >90-day zero-sales inventory `<= 15%` of value; Class A stockout rate `<= 1%` (overall `<= 3%`).

## 3. Slow-Mover Diagnosis & Replenishment Calibration

- **Diagnose Before Discounting (5 Root Causes):** Demand fade, mispricing, low visibility/traffic, oversized initial buy, or seasonal/lifecycle end.
- **SKU Replenishment Parameters:**
  ```text
  Safety Stock = Z_service_level * StdDev(Daily Demand) * sqrt(Lead Time Days)
  Reorder Point (ROP) = (Avg Daily Demand * Lead Time Days) + Safety Stock
  ```
  Review cadence: Class A weekly, Class B biweekly, Class C monthly/on-demand.
