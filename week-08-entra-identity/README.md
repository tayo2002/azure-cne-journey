# Week 8 — Entra ID: users, groups, guests, licences and SSPR

## Lab: AZ-104 identity basics, hands-on (Phase 2, Week 7 of my plan)

### What I built
| Item | Detail |
|---|---|
| Users | `alex.test` (Department: IT) and `sam.test` (Department: Sales), both with Usage location: Ireland |
| Assigned group | `grp-lab-assigned` — Alex and Sam added by hand |
| Dynamic group | `grp-it-dynamic` — rule `user.department -eq "IT"` |
| Guest | External user invited with Entra B2B |
| Licence | Microsoft Entra ID P2 assigned to Alex |
| Admin account | `admin@<tenant>.onmicrosoft.com` with Global Administrator, used instead of my personal account |

### Assigned vs dynamic groups
I added both users to the assigned group by hand:

![grp-lab-assigned members](./screenshots/grp-lab-assigned.png)

For the dynamic group I only wrote a rule. **Prediction:** only Alex would join, because only his department is IT. **Result:** correct — Alex joined automatically and Sam did not.

![grp-it-dynamic members](./screenshots/grp-it-dynamic.png)

### Guest user (Entra B2B)
The invited guest shows **User type: Guest**, **Creation type: Invitation** and **Invitation state: Pending acceptance**. Their username is their email with `@` swapped for `_`, plus `#EXT#@<tenant>.onmicrosoft.com` — the quick way to spot an external account.

![Guest user properties](./screenshots/guest-user.png)

### Licence
Assigned Microsoft Entra ID P2 to Alex in the **Microsoft 365 admin center** (Entra no longer lets you add or remove licence assignments directly). A user needs a **Usage location** set before a licence can be assigned.

![Alex's licence](./screenshots/alex-licence.png)

### Self-service password reset (SSPR)
- **Password reset → Properties:** SSPR enabled for **Selected → `grp-lab-assigned`**. Prediction: Sam can use it (he's in the group); the guest can't (guests reset in their own home tenant). Admins always have SSPR, with a stricter two-method rule.
- **Methods:** the Password reset page now only lists Security questions (retiring March 2027). Every other method is set in the **Authentication methods policy**, where Email OTP was already enabled for all users.

![Password reset methods page](./screenshots/sspr-methods-page.png)
![Authentication methods policy](./screenshots/auth-methods-policy.png)

- **Test:** signed in as Alex, registered an email address, signed out, then reset Alex's password at passwordreset.microsoftonline.com with an emailed code — no admin involved.

![Password reset succeeded](./screenshots/sspr-success.png)

### Problems I hit and how I fixed them
1. **The P2 trial sent me to a new-business sign-up.** I was signed in with a personal Microsoft account. Personal accounts are added to a tenant as external accounts (they show `#EXT#` too), so the portal didn't treat me as a tenant admin. Fix: created `admin@<tenant>` with Global Administrator and used that.
2. **Checkout's Next button stayed grey.** A purchase — even a €0 trial — needs a billing account role and a billing profile first. Fix: gave the admin account a billing role and picked the existing billing profile.
3. **Recurring billing was On by default.** The trial would have become a paid subscription on 3 Jan 2027. Fix: set renewal to **Cancel on expiration**. Lesson: always check renewal settings on any trial.
4. **The guest invite email never arrived.** "Pending acceptance" is still a valid state; a guest can also accept by signing in to the tenant directly.

### What I learned
- Assigned groups are managed by hand; dynamic groups manage themselves from a rule on user attributes (needs Entra ID P1/P2).
- `#EXT#` in a username = an external account (guests, and personal Microsoft accounts).
- Only admins can create users by default, but ordinary members can invite guests.
- Licences need a Usage location, and are assigned in the Microsoft 365 admin center.
- Run the tenant from a work admin account, not a personal one.
- SSPR can be scoped to a group; MFA and SSPR methods now live in one Authentication methods policy.

### Cost
€0 — users, groups and guests are free; Entra ID P2 is a 30-day trial set to cancel on expiry.
