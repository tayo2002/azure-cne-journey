# Lab 13 — Resource locks: Delete vs ReadOnly

**Date:** 15 Dec 2026 · **Phase:** AZ-104 (Week 9, Governance)

## Goal
Put a lock on a resource group, test what it allows on a VNet inside it, then switch the lock type and test again.

## Concepts
| Lock | Read | Change | Delete |
|---|---|---|---|
| **Delete** (CanNotDelete) | ✅ | ✅ | ❌ |
| **ReadOnly** | ✅ | ❌ | ❌ |

- Locks **inherit downward** (resource group → resources).
- They apply to **everyone, including Owner**. Owner can *remove* the lock (`Microsoft.Authorization/locks/*`), then act — a deliberate two-step.
- Locks are **control plane** only: they don't stop data-plane access (e.g. reading blobs with a key you already have).
- Tags don't inherit from the resource group (use Policy with the Modify effect for that).

## Setup
`rg-week9-locks` (UK South) with `vnet-lock` (`10.50.0.0/16`). Lock on the **resource group**, not the VNet.

## Predictions and results (5/5, all with reasons)

**Delete lock**

1. Add subnet `10.50.1.0/24` → **allowed** (a change, not a delete). ✅

![Subnet added under Delete lock](delete-lock-subnet-added.png)

2. Delete `vnet-lock` → **blocked**, inherited from the RG. ✅

![Cannot delete VNet](delete-lock-cannot-delete-vnet.png)

**ReadOnly lock**

3. Add subnet `10.50.2.0/24` → **blocked** — a subnet is a child resource, so it's a write on the VNet. ✅

![Subnet blocked under ReadOnly](readonly-subnet-blocked.png)

4. Add tag `Owner = Emmanuel` → **blocked** (`ScopeLocked`) — tags are metadata, but changing them is still a write. ✅

![Tags blocked](readonly-tags-scopelocked.png)

5. Delete the resource group → **blocked** until the lock is removed. ✅

![RG delete blocked](readonly-rg-delete-blocked.png)

## Takeaways
- Same action, different lock type, different result: the subnet was allowed under Delete and blocked under ReadOnly.
- Production default: **Delete** lock. ReadOnly breaks more than expected — e.g. listing storage account keys is a **POST**, so it's blocked and apps fail.
- Error code to recognise: **ScopeLocked**.

## Cleanup
Removed the lock, then deleted `rg-week9-locks` (VNet went with it).
