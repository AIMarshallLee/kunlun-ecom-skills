---
name: conversion-funnel-diagnostics
version: 1.0.0
author: Kunlun Growth
license: MIT
description: End-to-end e-commerce and DTC conversion funnel diagnostics. Locks strict per-stage metric definitions (preventing UV/session mixing and post-refund inflation), builds 8–12 week median baselines, isolates drop-offs by channel/device/step, and sizes single-variable A/B tests with profit-impact ranking. Activate when diagnosing traffic drop-offs, checkout abandonment, or planning CRO experiments.
---

# Conversion Funnel Diagnostics

> A campaign with 3% CTR and 58% checkout abandonment doesn't have an ad-creative problem—it has a surprise-shipping-fee problem on the checkout page. **Measure every step with locked definitions before touching ad spend.**

## 1. Five-Stage CRO Workflow

1. **Lock Funnel Definitions (Zero Ambiguity):** Map the real 8-step path (`Impression -> Click -> Landing View -> Product View -> Add-to-Cart -> Checkout Initiated -> Paid Order -> Fulfilled`).
   - For every stage, lock: Numerator/Denominator (users vs. sessions), Data Source, Deduplication Rule, and Attribution Window.
   - **Never mix organic and paid traffic** in one blended funnel, and never count refunded orders as converted. *(Target: two analysts pulling independently vary by `<= 2%`.)*
2. **Establish 8–12 Week Baselines & Rank Gaps:**
   - Use rolling 8–12 week medians (excluding promo spikes/outages) per channel, device, and price tier.
   - Rank leaks by **Opportunity Gap:** `Stage Entries * (Target Rate - Actual Rate)`.
3. **Drill Down Drop-Offs:** Triangulate with `(Exit Step + Dwell Time + Prior Action)` across channel, persona, device, and page; manually inspect `>= 30` session samples per major leak.
4. **Run Single-Variable Experiments:** Test one change per stage per window, pre-calculate minimum sample size, run a full business cycle, and score impact by `(Lift * Monthly Entries * Gross Margin/Order) - Implementation Cost`.
5. **Automated Anomaly Alerts:** Flag `> 15%` WoW drop, zero-event days, checkout `> 20 pts` below baseline, or tracking lag `> 24h`—**always verify tracking tags before blaming business performance**.
