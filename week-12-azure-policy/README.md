# Lab 12 — Azure Policy: Allowed locations and assignment scope

**Date:** 14 Dec 2026 · **Phase:** AZ-104 (Week 9, Governance)

## Goal
Assign a built-in policy at a resource group and prove that **scope** decides where it applies — and that being Owner doesn't get you past it.

## Concepts
- **Definition** — one rule: *if* condition, *then* effect.
- **Initiative** — a bundle of definitions for one goal (e.g. a security baseline).
- **Assignment** — definition/initiative + **scope** + **parameters** + optional **exclusions**.
- **Effects** — Deny, Audit, Modify/Append, AuditIfNotExists, DeployIfNotExists, Disabled.
- **RBAC vs Policy** — RBAC = *who* can act; Policy = *what's allowed*, whoever acts.

## Setup
Built-in **Allowed locations** assigned to `rg-week9-policy` only, parameter **UK South**, non-compliance message *"Only UK South allowed"*.

## Predictions (all with reasons)
1. VNet outside UK South **in** `rg-week9-policy` → **fails** (inside the assignment scope). ✅
2. Same VNet in **NetworkWatcherRG** → **succeeds** (outside the scope). ✅
3. Owner can't bypass it ✅ — but Owner *can* delete or change the assignment, or add an exclusion/exemption (`policyAssignments/write`), which shows in the Activity log.

## The trap: West Europe
First attempt in West Europe failed — but not because of my policy:

![West Europe failed](test-a-west-europe-failed.png)

![RequestDisallowedByAzure](request-disallowed-by-azure.png)

`RequestDisallowedByAzure` = **Microsoft's** restriction (West Europe isn't accepting new customers for this subscription). Fix: another region, or a support request. `RequestDisallowedByPolicy` = **your organisation's** policy. Read the code before blaming the wrong thing.

## Retest in North Europe
**A** — blocked by my policy. The *'deny' Policy action* event (inside the failed *Validate Deployment*) names the definition, effect, scope and shows no exemption:

![Policy deny JSON](policy-deny-json.png)

**B** — same region in NetworkWatcherRG got past validation and deployed:

![Test B allowed](test-b-allowed.png)

## Takeaways
- Scope decides everything: same request, different resource group, different result.
- Deny happens at **validation**, before anything is created.
- Policy events are their own Activity log category (**Policy**), separate from Administrative.
- To find which policy blocked you: Activity log → failed Validate Deployment → *'deny' Policy action* → JSON.
- Audit vs Deny: Audit flags non-compliant resources (including existing ones) without blocking; Deny blocks new/updated ones and does nothing about what already exists.

## Cleanup
Deleted `vnet-test-b`, the Allowed locations assignment, and `rg-week9-policy`.
