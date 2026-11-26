---
name: seasonal-inventory-planner
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Peak-season inventory & replenishment playbook (Black Friday, Q4 Holidays, Prime Day, Back-to-School). Replaces gut-feel bulk ordering with a T-56 backward calendar, 3-method demand triangulation, staged PO releases (60% initial + 25% wave-2 + 15% flex), mid-season rebalancing, and a 14-day post-peak clearance plan. Activate when planning peak-season stock, holiday buying, or avoiding post-season dead stock.
---

# Peak-Season Inventory Planner

> Peak season is won on **cadence, not courage**. Ordering 100% of your guess in one shot traps cash in slow SKUs while hero SKUs stock out mid-peak and cost +18% for rush air freight.

## 1. Backward Peak Calendar (Anchor on Peak Day `T-0`)

- **T-56 Days:** Pull prior-year daily sales & seasonal index (or trailing 8-week avg x seasonal factor).
- **T-42 Days:** Run 3-method demand forecast (**Baseline**, **Traffic/Conversion**, **YoY Growth**); take the **median**. *(If spread > 30%, revert to baseline + manual audit.)*
- **T-35 Days (T-60 for long-lead/custom):** Lock **Wave 1 PO (60% of forecast)**.
- **T-21 Days:** Wave 1 arrives & shelves/FBA checked in (avoid scheduling arrival on staff off-days).
- **T-14 Days:** Wave 2 (**25%**) arrives.
- **T-7 Days:** Release or hold **Flex Batch (15%)** based on Wave-1 sell-through velocity.
- **T+7 Days:** Trigger post-peak clearance; complete clearance by **T+21 (14-day window)**.

## 2. Staged Release & Cash Protection

- **60 / 25 / 15 Split** caps dead-stock exposure while protecting hero-SKU availability.
- Prepare substitute-SKU merchandising before peak so any single stockout converts rather than bounces.
- Run mid-peak Wednesday re-allocations across stores/warehouses based on live sell-through %.
