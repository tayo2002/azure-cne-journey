# Azure Cloud Network Engineer Journey

IT Engineer → Cloud Network Engineer, documented as I go.

**Background:** TU716 (Networking Technologies), TU819 (Networking Applications & Services).
**Currently:** IT Support at Accenture Ireland.

## Certification roadmap

| Certification | Target | Status |
|---|---|---|
| AZ-900 Azure Fundamentals | When work voucher arrives (by 31 Jan 2027) | Studying |
| AZ-104 Azure Administrator | Apr 2027 | Starts Dec 2026 |
| AZ-700 Azure Network Engineer | Jul 2027 | Not started |
| HashiCorp Terraform Associate | After AZ-700 | Not started |

## Lab index

| Week | Topic | What I built | Key skills |
|---|---|---|---|
| [01](./week-01-cloud-concepts/README.md) | Cloud concepts | Windows Server VM, default VNet, public IP, NSG | Resource groups, regions, VM deallocation, NSG basics |
| [02](./week-02-azure-architecture/README.md) | Azure architecture | VNet `10.0.0.0/16` with web + app subnets, NSG rules, Ubuntu VM running nginx | Subnetting, NSG priority and statefulness, SSH lockdown to /32 |
| [03](./week-03-management-governance/README.md) | Management & governance | Hub-and-spoke cost estimate, tag-enforcement policy, custom RBAC role | Pricing Calculator, Azure Policy, RBAC scoping |
| [04](./week-04-security-identity/README.md) | Security & identity | Defender for Cloud (Foundational CSPM) | Security posture, Secure Score |
| [05](./week-05-vnet-vlsm/README.md) | VNet design with VLSM | `10.0.0.0/16` VNet with /26, /27, /28 subnets sized to workload | VLSM, Azure's 5 reserved IPs, non-overlapping subnets |
| [06](./week-06-private-dns/README.md) | Private DNS | 2 VMs in 2 subnets, Private DNS zone with auto-registration, ping by name | Private DNS, A records, Run command, region capacity, Azure CLI |
| [07](./week-07-nsg-rules/README.md) | NSG rules | Ubuntu + nginx VM with SSH-from-my-IP and HTTP-from-anywhere rules, verified 3 ways | NSG priority, stateful filtering, SSH keys, Network Watcher IP flow verify |
| [08](./week-08-entra-identity/README.md) | Entra ID identity | Users, assigned + dynamic groups, a B2B guest, an Entra ID P2 licence | Dynamic membership rules, guest users (#EXT#), licensing, tenant admin accounts |
| [09](./week-09-rbac/README.md) | RBAC | Reader then Contributor for a test user on a resource group, tested by signing in as that user | Built-in roles, scope, AuthorizationFailed errors, PIM eligible vs active |
| [10](./week-10-entra-vs-azure-roles-mg/README.md) | Entra roles vs Azure roles + management groups | User Administrator test user; management group with an inherited Reader assignment | Entra vs Azure RBAC, elevated access, management group inheritance, IAM hygiene |
| [11](./week-11-custom-rbac-role/README.md) | Custom RBAC role | "Help Desk Support" role: Reader + support tickets, one permission excluded, tested as a user | Actions vs NotActions, assignable scopes, deny by default, least privilege |
| [12](./week-12-azure-policy/README.md) | Azure Policy | Built-in Allowed locations assigned to one resource group, tested inside and outside its scope | Definitions vs initiatives vs assignments, Deny effect, policy scope, RequestDisallowedByPolicy vs ByAzure |
| [13](./week-13-resource-locks/README.md) | Resource locks | Delete then ReadOnly lock on a resource group, tested against a VNet inside it | Lock types, inheritance, ScopeLocked, control vs data plane, locks vs RBAC |
| [14](./week-14-move-resources/README.md) | Moving resources | VNet moved between resource groups, checked ID, tags, region and a test user's access | Resource IDs, tags vs containers, region vs RG moves, RBAC scope after a move |
| [15](./week-15-budgets-advisor/README.md) | Budgets and Advisor | €5 monthly budget with actual + forecasted alerts; Advisor review | Budgets vs spending limits, forecasted alerts, action groups, Advisor categories, default outbound retirement |

## Exam notes

- [AZ-900 notes](./az-900/README.md): shared responsibility model and other summaries.

## Daily learning log

[learning-log.md](./learning-log.md): what I study each day, in my own words.

## Tech stack

Azure | Terraform | Python | PowerShell | Git

## Lab rules

- Every lab gets a README: what I built, what I learned, what I'd do differently, cost.
- Delete the resource group after every lab.
