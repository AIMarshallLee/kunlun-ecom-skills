---
name: sales-pipeline-forecaster
version: 1.0.0
author: Kunlun Growth
license: MIT
description: B2B multi-stakeholder sales pipeline modeling, stage exit-criteria design, ICP lead tiering, win-rate calibration, and revenue-gap back-calculation. Designed for B2B sales leaders and RevOps teams with >30-day deal cycles to find mid-funnel bottlenecks and forecast quota attainment accurately. Activate when auditing a B2B sales funnel, defining CRM stages, or closing a quarterly revenue gap.
---

# B2B Sales Pipeline Forecaster

> More top-of-funnel leads won't fix a broken mid-funnel. When 60 qualified opportunities die silently between Discovery and Proposal, **stage exit-criteria and ICP tiering** can triple end-to-end conversion with 20% fewer leads.

## 1. Four-Pillar Pipeline System

1. **Customer-Verified Stage Definitions (6–8 Stages Max):** Define every CRM stage by **what the buyer has committed/verified**—never by rep activity (*"Sent email"* is not a stage).
   - Each stage requires: Entry Criteria, Verifiable Exit Evidence (e.g., *technical champion confirmed spec fit*), Target Days-in-Stage, and Stagnation Alert Threshold (e.g., `14 days` no movement).
2. **ICP Lead Tiering (Focus Top 20%):** Score inbound/outbound opportunities on 4 dimensions—ICP Fit, Pain/Need Signal, Budget Visibility, and Buying Committee Coverage—into Tiers A/B/C to allocate senior AE time.
3. **Stage-by-Stage Conversion & Hygiene:** Lock numerator/denominator rules (including resurrected deals and cross-quarter carryovers) so Sales Ops and VP Sales read identical conversion rates.
4. **Loss-Reason Attribution & Gap Back-Calculation:**
   - Tag closed-lost deals by standardized reason (`Budget`, `Authority/Champion`, `Competitor`, `Timing`, `Product Gap`, `Ghosting`) and **prioritize by lost dollar value, not deal count**.
   - **Quota Gap Back-Calculation:**
     ```text
     Required New Pipeline ($) = Revenue Gap ($) / Historical Stage-1-to-Win Rate
     ```
     Compare required pipeline against team capacity to decide whether to source net-new ICP leads or run a stalled-deal revival sprint.
