# Lab 10 — Entra roles vs Azure roles, and management group inheritance

**Date:** 8 Dec 2026 · **Phase:** AZ-104 (Week 8, Identity & governance)

## Goal
Prove two things by signing in as test users:
1. An **Entra (directory) role** gives no access to **Azure resources**.
2. A role assigned at a **management group** inherits down to every subscription and resource group under it.

## Part 1 — Cleanup from the RBAC lab
- Switched off Global Admin **elevated access** ("Access management for Azure resources"), which had given my account User Access Administrator at root scope (`/`).
- Deleted two role assignments left on the subscription by a leftover Resource Mover managed identity (User Access Administrator + Contributor). Lesson: review IAM regularly — automation leaves access behind.

## Part 2 — Entra role ≠ Azure role
Gave Alex the **User Administrator** Entra role, then signed in as Alex.

**Prediction:** Alex can create users, but can't see any Azure resources. ✅ Both correct.

Alex created a user ("Alex Made") in Entra:

![Alex created a user](alex-created-user.png)

…but in the Azure portal Alex has no subscription at all:

![Alex sees no subscription](alex-no-subscription.png)

| | Entra roles | Azure roles (RBAC) |
|---|---|---|
| Control | Directory objects: users, groups, licences, apps | Azure resources: VMs, VNets, storage |
| Examples | Global Admin, User Administrator | Owner, Contributor, Reader |
| Scope | Tenant (or admin unit) | Management group → subscription → RG → resource |

## Part 3 — Management group inheritance
Created `mg-lab`, moved PAYG-Learning under it, and gave Sam **Reader on `mg-lab` only**.

**Prediction:** (first said no, then yes) Sam sees the subscription and its resource groups. ✅ Yes.

Sam sees the subscription, with **Parent management group = mg-lab**:

![Sam sees the subscription as Reader](sam-subscriptions.png)

…and every resource group inside it:

![Sam sees all resource groups](sam-resource-groups.png)

On the subscription's IAM, Sam's Reader shows scope **Management group (Inherited)** — nothing assigned on the subscription itself:

![Inherited scope](sam-inherited-scope.png)

## Issues hit
- **"Failed to add role assignment … does not have authorization"** right after creating `mg-lab`, even though I was Owner on it. Cause: stale sign-in token from before the new Owner assignment. Fix: sign out and back in.

## Takeaways
- Entra roles and Azure RBAC are separate systems. Global Admin is the only bridge (elevated access → UAA at root).
- Users aren't "in" management groups — **subscriptions** are. Roles assigned at a management group **scope** inherit down.
- For access across many subscriptions: assign once at the management group, to a **group**, not individuals. New subscriptions added later inherit it automatically.

## Cleanup
Removed Sam's Reader on `mg-lab`, moved PAYG-Learning back to Tenant Root Group, deleted `mg-lab`, removed Alex's User Administrator role, deleted "Alex Made".
