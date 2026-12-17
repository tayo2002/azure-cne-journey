# Lab 15 — Budgets, cost alerts and Azure Advisor

**Date:** 17 Dec 2026 · **Phase:** AZ-104 (Week 9, Governance)

## Goal
Put a permanent spending safety net on my learning subscription, and see what Advisor says about it.

## Concepts
- **Budget** — a threshold for a scope (subscription or RG) per month/quarter/year. It **alerts; it never stops resources**.
- **Actual** alert = real spend crossed a %. **Forecasted** alert = Azure predicts you'll cross it by period end — the early warning.
- Cost data lags **8–24 h**; Advisor recommendations can take **48–72 h** to update.
- **Action group** — email/SMS, or automation (runbook, Logic App, Function) that can stop or deallocate VMs: a "soft cap". Real spending limits only exist on free/credit subscriptions.
- **Advisor** — free recommendations in 5 categories: Cost, Security, Reliability, Performance, Operational excellence.

## Budget
`budget-learning`: €5/month on PAYG-Learning, alerts at Actual 50%, Actual 100%, Forecasted 100%, email only.

![Alert conditions](budget-alert-conditions.png)

![Budget summary](budget-summary.png)

Noticed: the budget starts at the **beginning of the period** (1 Dec), not the day it was created, and it **expires** (about 2 years) — extend it or alerts stop.

## Predictions
1. Budget stops resources at 100%? **No** — alerting only. ✅
2. VM costing 20/month deployed on day 2 — which fires first? **Forecasted** ✅ (guessed; reason: by day 2 actual ≈ 0.70, under the 2.50 threshold, but the month forecast ≈ 20, over 5).
3. Advisor Cost empty ✅; Security has recommendations ❌ — also empty. Most Defender recommendations are about resources, and almost nothing is deployed.

![Advisor overview](advisor-overview.png)

## Surprise: Reliability — "Use NAT gateway for outbound connectivity"

![Reliability recommendation](advisor-reliability-nat.png)

Azure retired **default outbound access**: new subnets are private by default, so Microsoft recommends explicit outbound via a **NAT gateway** (relevant for AZ-700). The VNet it refers to was already deleted — Advisor lags 48–72 h. Not implementing it: a NAT gateway costs more than this whole budget. Dismiss/postpone is a valid response to a recommendation.

## Kept
The budget stays as a permanent safety net.
