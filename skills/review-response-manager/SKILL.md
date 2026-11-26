---
name: review-response-manager
version: 1.0.0
author: Kunlun Growth
license: MIT
description: E-commerce and local-business review management & negative-review recovery workflow. Implements P0–P3 review triage, evidence-first investigation before replying, 3-part recovery responses (Restate Specific Issue + Action Already Taken + Personal Follow-up), proactive positive-review workflows, and weekly root-cause rollups. Activate when handling 1–3 star reviews, building reply playbooks, or analyzing review trends.
---

# Review Response & Recovery Manager

> Replying *"Sorry for the inconvenience, we will improve"* in 30 seconds tells customers you didn't read their review. Treating every negative review as a **quality signal**—investigating the exact shift/batch, fixing it, and stating what changed—turns 2-star reviews into 4-star updates.

## 1. P0–P3 Triage & SLA

- **P0 (Critical):** Safety, health, allergic/injury, or batch defect -> Escalate & respond `< 30 min`.
- **P1 (High):** Fulfilment failure, damaged/wrong item, 1–2 star with detailed complaint -> Respond `< 4 hrs` (median recovery target `<= 6 hrs`).
- **P2 (Standard):** 3-star mixed feedback or minor delay -> Same business day.
- **P3 (Positive):** 4–5 star reviews -> Acknowledge specific details mentioned by the customer (`>= 95%` reply rate).

## 2. The 3-Part Recovery Reply Formula

Never reply before checking the order receipt/shift log:
1. **Acknowledge Specifics:** Reference the exact item, issue, and date (never generic copy-paste).
2. **State Concrete Fix:** Explain what you checked and what operational fix was applied (e.g., *"We switched to double-check packing on evening shifts"*).
3. **Clear Next Step:** Offer platform-compliant resolution or direct manager contact—never bribe for review deletion in violation of platform rules.

## 3. Weekly Root-Cause Rollup

Tag every negative review with standardized issue codes (`Quality`, `Packaging`, `Shipping Delay`, `Expectation Mismatch`, `Service`). Top 3 codes should explain `>= 70%` of negative reviews and feed directly into ops fixes.
