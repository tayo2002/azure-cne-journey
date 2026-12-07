# Week 9 — RBAC: Reader vs Contributor, tested as a real user

## Lab: Give Sam a role on a resource group, then sign in as Sam and see what he can do

### What I built
- Resource group `rg-week8-rbac` (UK South, tagged `Environment = test`)
- Role assignments for **Sam Test** at the resource-group scope: first **Reader**, then **Contributor**
- Tested everything by signing in to the portal **as Sam** in a private window

### Test 1 — Reader
**Prediction:** Sam can see the resource group but can't create a storage account. **Result:** correct.

As Sam, creating a storage account failed at validation:

![AuthorizationFailed](./screenshots/reader-authorizationfailed.png)

> The client `sam.test@<tenant>` does not have authorization to perform action `Microsoft.Resources/deployments/validate/action` over scope `/subscriptions/<id>/resourceGroups/rg-week8-rbac/...`

How to read it: **who** (the client), **what** (the action — every Azure action has a `Provider/resource/action` name), **where** (the scope). Every portal "Create" is an ARM deployment, and Reader has no write actions, so it failed at the very first step.

### Test 2 — Contributor
**Prediction:** Sam can now create the storage account. **Result:** correct — the deployment ran.

![Contributor deployment](./screenshots/contributor-deployment.png)

**Prediction:** Sam still can't give Alex access. **Result:** correct — **Add role assignment** is disabled for him. Check access confirms he has exactly one active assignment: Contributor, at this resource group.

![Contributor cannot assign roles](./screenshots/contributor-cannot-assign.png)

Contributor can manage every resource in its scope but **not access** — its definition excludes `Microsoft.Authorization/*/Write`.

| Role | Manage resources | Give access to others |
|---|---|---|
| Owner | ✅ | ✅ |
| Contributor | ✅ | ❌ |
| Reader | ❌ (view only) | ❌ |
| User Access Administrator | ❌ | ✅ |

### Problems I hit and how I fixed them
1. **Sam could see no subscription at all.** The Reader assignment existed, but its state was **"Eligible time-bound"**. With Entra ID P2 switched on, the role-assignment wizard defaulted to a **PIM eligible** assignment — Sam would have to *activate* it before it applied. Fix: re-created it with **Assignment type: Active, Permanent**.

   ![PIM eligible assignment](./screenshots/pim-eligible.png)

2. **No way to "change" Sam's role.** A role assignment can't be edited — remove it and add a new one.
3. **Contributor wasn't in the role list.** Owner, Contributor and User Access Administrator are under the **Privileged administrator roles** tab, not Job function roles.
4. **New access didn't show up straight away.** Sign the user out and back in; assignments can take a few minutes to reach their sign-in token.

### What I learned
- Azure access is **deny by default** — with no role, a user can sign in but sees nothing.
- **Scope** limits a role: Sam only ever saw `rg-week8-rbac`.
- **PIM** gives just-in-time access: eligible roles must be activated before use.
- Reading an `AuthorizationFailed` error: client → action → scope.

### Cost
A few cents — one storage account for a few minutes. Resource group deleted after the lab.
