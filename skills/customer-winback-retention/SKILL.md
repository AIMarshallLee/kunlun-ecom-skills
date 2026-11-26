---
name: customer-winback-retention
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Dormant customer win-back and retention workflow for e-commerce, DTC, SaaS, and retail operators. Defines individual vs. global dormancy thresholds (1.5x repurchase interval), cleans & deduplicates customer lists, designs margin-capped win-back offers (<=30% gross profit, ROI >= 3x), enforces holdout control groups for true incremental attribution, and sets anti-churn cadences. Activate when users ask to re-engage dormant customers, design win-back campaigns, or improve repeat purchase rates.
---

# Customer Win-Back & Retention

> Sending a blanket 20% off coupon to your whole list doesn't bring back churned buyers—it mostly discounts orders from regulars who would have bought at full price tomorrow. Effective win-back requires **individualized dormancy thresholds, value tiering, margin-capped offers, and holdout attribution**.

## 1. Seven-Step Win-Back Pipeline

1. **Lock the 6-Item Scope Card:** Cutoff date, valid customer definition (paid & non-refunded), dormancy threshold rule, repeat-purchase event (paid/fulfilled), attribution window (days), and **mandatory uncontacted holdout control group** (`100%` required for true lift measurement).
2. **Calculate Dormancy Thresholds (Individual > Global):**
   ```text
   Individual Avg Interval = (Last Purchase Date - First Purchase Date) / (Orders - 1)
   Individual Dormancy Threshold = Individual Avg Interval * 1.5
   Global Fallback Threshold = Storewide Avg Interval * 1.5  (for 1-time buyers)
   Dormant Days = Cutoff Date - Last Purchase Date
   ```
3. **Clean & Deduplicate List:** Deduplicate IDs (keep earliest first-order date), exclude unsubscribed/deleted users, pause users with open complaints/refunds in the past 30 days, and verify reachable rate `>= 80%`.
4. **Tier Customers by Value:** Tier A (top 10–20% LTV/recency—high-touch 1:1 outreach, target win-back rate `>= 1.5x` Tier B), Tier B (mid-value—targeted offer), Tier C (low-value/one-time—automated batch only).
5. **Size Offers with Margin Guardrails:**
   - **Offer Cost Cap:** `Offer Cost <= 30%` of recovered gross profit.
   - **Target Campaign ROI:** `>= 3.0x` (Incremental Gross Profit / Total Offer + Outreach Cost).
6. **Execute Controlled Cadence:** Max `3 touches` per wave; unsubscribe rate `<= 2%`; target response rate `>= 8%`.
7. **Holdout Attribution:**
   ```text
   Net Incremental Win-Back Rate = Treatment Win-Back Rate - Holdout Control Win-Back Rate
   ```
   *(Target net lift `>= +3 percentage points`.)*
