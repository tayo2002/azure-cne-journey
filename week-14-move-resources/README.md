# Lab 14 — Moving resources between resource groups

**Date:** 16 Dec 2026 · **Phase:** AZ-104 (Week 9, Governance)

## Goal
Move a VNet to another resource group and see what changes and what doesn't: resource ID, tags, region, and access.

## Concepts
- Resources can move to another **resource group** or **subscription**. The **region never changes** — that needs **Azure Resource Mover** (the *(move)* link next to Location) or a redeploy.
- Both resource groups are **locked for writes** during the move.
- The **resource ID changes** (it contains the resource group name).
- **Dependencies move together** (e.g. VM + NIC + disk), and not every resource type supports moving.
- A resource group's location is only where its metadata lives.

## Setup
`rg-move-src` and `rg-move-dst` (UK South). Extra tag `Team = Network` on `rg-move-dst` only. `vnet-move` in `rg-move-src`. Sam given Reader on `rg-move-src`.

## Predictions and results (4/4, all with reasons)
**1. Resource ID the same?** No — the resource group segment changes. ✅ (First copy still showed `rg-move-src`: the blade hadn't refreshed. Reopened from the new RG.)

![Resource ID before and after](resource-id-before-after.png)

**2. Picks up `Team = Network`?** No — tags belong to the resource, not its container. ✅

![Tags after move](tags-after-move.png)

**3. Still UK South?** Yes — no move changes the region. ✅

**4. Sam still sees it?** No — his Reader is on `rg-move-src`, and the VNet left that scope. ✅ (He still sees the subscription, so the role itself works.)

![Sam sees no VNets](sam-no-vnets.png)

## Before moving anything, check
- **IAM** on the source RG — people lose access; roles assigned directly on the resource are left orphaned.
- **References to the resource ID** — scripts, alerts and dashboards break.
- **Dependencies** — they must move together.
- **Move support** for the resource type.

## Cleanup
Removed Sam's Reader, deleted both resource groups.
