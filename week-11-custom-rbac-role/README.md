# Lab 11 — Custom RBAC role ("Help Desk Support")

**Date:** 11 Dec 2026 · **Phase:** AZ-104 (Week 8, RBAC) · Covers Microsoft [Lab 02a](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_02a_Manage_Subscriptions_and_RBAC_Entra.html) custom role task

## Goal
Build a custom role that **adds** a permission to Reader and **excludes** another, then prove what it allows by signing in as a test user. In [Lab 03](../week-03-management-governance/README.md) I only cloned Reader; this time the role changes what the user can do.

## The role
Cloned **Reader**, added all of `Microsoft.Support/*`, excluded `Microsoft.Support/register/action`, assignable at the subscription.

![Custom role JSON](custom-role-json.png)

| Part | What it does | In this role |
|---|---|---|
| `actions` | Operations allowed | `*/read` + `Microsoft.Support/*` (expanded by the portal) |
| `notActions` | Subtracted from **this role's** actions — **not a deny** | `Microsoft.Support/register/action` |
| `dataActions` | Data inside resources (e.g. blobs) | none |
| `assignableScopes` | Where the role can be assigned | the subscription |

Permission format: `{Provider}/{resourceType}/{read | write | delete | action}`.

## Tests (signed in as Sam, role assigned Active at the subscription)

**1. Create a support request?** Predicted **yes** — `Microsoft.Support/supportTickets/write`. ✅ Reached Review + create (not submitted).

![Support request review screen](sam-support-request-review.png)

**2. Create a resource group?** Predicted **no** — needs `Microsoft.Resources/subscriptions/resourceGroups/write`; `*/read` never includes write, and anything not granted is denied by default. ✅ Blocked before submitting.

![Cannot create resource group](sam-cannot-create-rg.png)

**3. If Sam also had Contributor, would `register/action` still be blocked?** Predicted yes — ❌ **wrong**. Effective permissions are the **sum of all role assignments**. Contributor (`*`) grants it back. Only **deny assignments** (created by Azure, e.g. managed apps) truly block.

## Issues hit
- Opened Help + support in the **Entra admin center** first — wrong place for a subscription role. Used portal.azure.com.
- The new support flow asks for a description first; issue type and subscription come later.

## Takeaways
- Custom role when no built-in role fits **least privilege** — e.g. restart VMs but not delete: `Microsoft.Compute/virtualMachines/restart/action` + `.../read` (Virtual Machine Contributor includes delete).
- To use a role across many subscriptions, add the **management group** to `assignableScopes` (`/providers/Microsoft.Management/managementGroups/<id>`).
- A custom role can't be deleted while it's still assigned.

## Part 2 — Who changed access? (Activity log)
Lab 02a's last task. **PAYG-Learning → Activity log**, last week. Read bottom-up, the whole week's RBAC work is there:

![Activity log](activity-log.png)

- **Today:** create custom role definition → create role assignment → Sam's *List Classify Problems* (the support form — no ticket created, because I didn't submit) → delete role assignment → delete custom role definition.
- **Dec 8:** two *Delete role assignment* — the leftover managed identity cleanup.
- **Dec 7:** Sam's *Validate Deployment* failed twice (Reader), then succeeded (Contributor).

**Prediction:** Sam's Reader on `mg-lab` (Dec 8) would **not** appear in the subscription's log, because it was created at the management group scope. ✅ No create event for it.

Opening *Create role assignment* → **JSON**:
- `caller` = who did it (my account), plus the sign-in claims (auth method, IP address).
- `requestbody` holds **IDs, not names**: `PrincipalId` (Sam's object ID), `RoleDefinitionId` (the custom role), `Scope`. To find who an ID is, search it in Entra → Users.

**Takeaways:** activity log = control-plane "who did what, when", kept **90 days**, at the scope where it happened. Export to a Log Analytics workspace to keep it longer or query across scopes. Deleting `mg-lab` also removed the easy way to see its log.

## Cleanup
Removed Sam's assignment, deleted the Help Desk Support role.
