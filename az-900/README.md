# AZ-900 notes

## Shared responsibility model
Filled in from memory on 6 Dec 2026 — all 24 cells correct.

![Shared responsibility model](./shared-responsibility.svg)

- **Microsoft always** owns the physical layer: datacenters, physical network, hosts.
- **I always** own my data and my accounts/identities (and my devices).
- **The operating system** is mine on IaaS (I patch it), Microsoft's on PaaS and SaaS.
- **Applications** are mine on IaaS, **shared** on PaaS (Microsoft runs the platform, I own my code and settings), Microsoft's on SaaS.
