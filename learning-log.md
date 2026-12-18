# Learning Log — Cloud Network Engineer Path

**Goal:** Move from IT Support to Cloud Network Engineer (Azure).

## Roadmap

| Cert | Status | Target | Funded by work? |
|------|--------|--------|-----------------|
| AZ-900 Azure Fundamentals | Studying (domain 1 done) | When voucher arrives; book and pay if none by 31 Jan 2027 | Course + voucher promised; no date yet |
| AZ-104 Azure Administrator | Not started | TBC | Asked manager |
| AZ-700 Azure Network Engineer | Not started | TBC | Asked manager |

## Key dates

- AZ-900 course start: _TBC (asked manager 2026-10-15)_
- AZ-900 voucher expiry: _TBC_

## Log

Format: date — what I studied/built — time spent — what's still unclear

### 2026-10-15
- Emailed manager re: AZ-900 course date, voucher expiry, and funding for AZ-104/AZ-700.
- Created this learning log.

### 2026-10-16 — IPv4 addressing (Professor Messer N10-009 1.7)
1. An IPv4 address is 32 bits, split into 4 octets of 8 bits each.
2. An octet stops at 255 because there is no 9th bit: all 8 bits on (11111111) = 255.
3. The address has a network part and a host part. With a /24, the first 24 bits are the network and the last 8 are the host; the subnet mask decides where the split is.
- Still unclear: how the split changes with other masks (/16, /26) — Week 1.

### 2026-10-17 — Repo and Azure cleanup
- Repo: README rewritten with roadmap and Weeks 1–4 lab index; removed broken nested repo link and .DS_Store files.
- Azure: deleted rg-rbac-test and an empty ResourceMoverRG. No resources left running. Kept cloud-shell-storage-northeurope for Cloud Shell.
- Spend Jul–Sep 2026: €0.91 total, almost all from the Week 2 nginx VM.
- Created budget-labs: €10/month, email alert at 80%.

### 2026-10-19 — Binary ↔ decimal (Week 1, Mon)
1. To convert binary to decimal, line the bits up under the values 128, 64, 32, 16, 8, 4, 2, 1 and add up the values that sit over a 1.
2. To convert decimal to binary, go left to right from 128: if the value fits into what's left, write 1 and subtract it; if not, write 0.
3. An IPv4 address is 4 octets of 8 bits (32 bits in total); we show each octet in decimal because it's easier for people to read. The subnet mask, not the octets, decides which part is network and which is host.
- Practice: 8/8 conversions correct, including 10.0.0.4 → 00001010.00000000.00000000.00000100.

### 2026-10-20 — Private, public, loopback, APIPA (Week 1, Tue)
1. A public IP is unique across the whole internet; a private IP only needs to be unique inside its own network, so the same private ranges are reused everywhere. NAT swaps the private IP for the router's public IP on the way out.
2. The 3 private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Traps: only 172.16–172.31 is private, and only 192.168 (not 192.169).
3. Loopback (127.0.0.1) means "this machine" — if you can ping it, the device's network software works. APIPA (169.254.x.x) is the address a device gives itself when DHCP doesn't reply, so it points to a DHCP or connection problem.
- Quiz: 8/9 — missed 192.169.1.1 (public).
- Checked my Mac: private IP is in 192.168.x.x; public IP is different because of NAT.

### 2026-10-21 — Subnet masks and CIDR (Week 1, Wed)
1. A subnet mask is 32 bits like an IP address: 1s are network bits and 0s are host bits. /N means the first N bits are 1s.
2. Host bits = 32 − N. Addresses = 2^(host bits). Usable = addresses − 2 (network + broadcast). Azure usable = addresses − 5, because Azure reserves 5 per subnet.
3. A VNet is the container and its subnets must fit inside it, so the VNet needs a bigger range — e.g. my Week 2 VNet 10.0.0.0/16 holds two /24 subnets with room for 254 more.

| CIDR | Mask | Host bits | Addresses | Usable | Azure usable |
|---|---|---|---|---|---|
| /16 | 255.255.0.0 | 16 | 65,536 | 65,534 | 65,531 |
| /24 | 255.255.255.0 | 8 | 256 | 254 | 251 |
| /26 | 255.255.255.192 | 6 | 64 | 62 | 59 |
| /28 | 255.255.255.240 | 4 | 16 | 14 | 11 |

- Table: all numbers correct. Lesson: write every octet as exactly 8 bits.

### 2026-10-22 — Block size method (Week 1, Thu)
1. Block size method: /N means N ones from the left, so convert the interesting octet to decimal to get the mask number. Block size = 256 − that number. List the blocks (0, block, 2×block…) and find where the IP falls: network = start of the block, broadcast = next block − 1, usable hosts = block − 2.
2. A class C has 256 addresses, and the block size is how big each piece is, so number of subnets = 256 ÷ block size (e.g. /27 → 8 subnets, /29 → 32).
3. A /30 has block 4, so 4 addresses − network − broadcast = 2 usable — exactly one for each router on a point-to-point link, with none wasted.
- Drills on subnettingpractice.com: completed all, with some help. Also learned: each router interface is its own subnet; switches don't create subnets.
- Hardest part: random question types. Tomorrow: 20 drills alone.

### 2026-10-24 — 20 drills, /24 to /30 (Week 1, Fri — done Sat)
1. For any /N from /24 to /30: take N − 24 bits and add those bit values from 128 down to get the last mask octet; block size = 256 − mask; usable hosts = block − 2; subnets in a class C = 256 ÷ block; binary = N − 24 ones followed by zeros (8 bits).
- 20 drills on Basic subnetting practice, all done with no issues.
- Saturday lab (rebuild Week 2 VNet with 3 self-sized subnets) moved to next Saturday and merged with the Week 2 DNS lab.
- Next: finding network and broadcast of a specific IP (Week 2).

### 2026-11-04 — VLSM VNet lab (Week 1 Sat lab, done late)
- Sized 3 subnets for 50 / 20 / 8 VMs as /26, /27, /28 and built them in a 10.0.0.0/16 VNet. Portal showed 59 / 27 / 11 available IPs, matching my calculations.
- Mistakes on the way: picked sizes too small (/28 for 20 VMs, /29 for 8) and started every subnet at 10.0.0.0. Fix: Azure usable must be ≥ VMs needed, and each subnet starts after the previous one ends.
- Gap of ~10 days before this lab — needed a full re-walkthrough. Lesson: keep the daily habit going.

### 2026-11-04 (cont.) — VLSM across octets + Azure's 5 reserved IPs (Week 2, Mon–Tue)
- Carved 10.0.0.0/16 into a /24, two /26s and a /28: 10.0.0.0/24, 10.0.1.0/26, 10.0.1.64/26, 10.0.1.128/28. A /24 fills a whole third octet, so the next subnet rolls over to 10.0.1.0.
- Azure reserves 5 IPs in every subnet: the first 4 (network, default gateway, 2 × Azure DNS) and the last (broadcast). The first VM always gets range start + 4.
- The block size comes from the /N (256 − mask, or 2^(32 − N)) — the question never gives it directly.
- Mistakes: wrote the CIDR with the wrong /N, wrote a range as end–start, used the next subnet's first address as this one's last, started counting reserved IPs at .1 instead of .0. All fixed by the final attempt.

| Subnet | Reserved | First VM | Azure usable |
|---|---|---|---|
| 10.0.0.0/24 | .0–.3, .255 | .4 | 251 |
| 10.0.1.0/26 | .0–.3, .63 | .4 | 59 |
| 10.0.1.64/26 | .64–.67, .127 | .68 | 59 |
| 10.0.1.128/28 | .128–.131, .143 | .132 | 11 |

### 2026-11-04 (cont.) — DNS resolution and record types (Week 2, Wed)
1. DNS is the internet's phone book: it turns names into IPs.
2. When I type google.com, the resolver (router/ISP) checks its cache first. If it's not cached, the root server says "ask .com", the .com server says "ask Google's DNS server", and Google's authoritative server gives the IP. The resolver caches it and sends it back to my Mac.
3. The record I'll use most is the A record, because every website needs one to map its name to its server's IP — including every Repumax client site.
- Record types: A (name → IPv4), AAAA (name → IPv6), CNAME (alias), MX (mail server), TXT (verification), PTR (IP → name). Quiz: 5/5.

### 2026-11-04 (cont.) — Recursive vs authoritative, TTL, dig (Week 2, Thu)
1. A recursive resolver finds the records by asking other servers and caches them; an authoritative server owns the records for a domain.
2. TTL is the number of seconds a resolver may cache a DNS answer. It matters when moving a client's website, because the old IP stays cached until the TTL runs out.
- dig findings: TTL counted down live (294 → 210) as the cached answer aged. My router (192.168.1.1, port 53) answered every query — it's my recursive resolver. Gmail's primary MX is gmail-smtp-in.l.google.com (lower priority number = tried first). www.microsoft.com is a CNAME to an Akamai CDN host (edgekey.net). dig -x 8.8.8.8 → dns.google (PTR).
- Learned to read a dig answer line: name · TTL · class · type · (priority) · value.

### 2026-11-05 — 20 timed drills (Week 2, Fri)
- Subnet Sprint, including /16–/23: 16/20 fully correct, 18/20 under 60 seconds.
- All /24–/30 questions correct (one typo). Every real mistake was a 3rd-octet question:
  - /17: didn't apply block 128 in the 3rd octet (kept .220 instead of .128).
  - /19: used block 16 instead of 32 (picked .240 instead of .224).
  - /19 broadcast: swapped octets (.255.223 instead of .223.255).
- Rule to remember: for /17–/23, do the 4 steps in the 3rd octet, then the 4th octet is .0 for network and .255 for broadcast.

### 2026-11-05 (cont.) — Private DNS lab (Week 2, Sat)
- Built 2 VMs in snet-web /26 and snet-app /27 with a Private DNS zone (cne.internal) linked with auto-registration. vm-web pinged vm-app by IP and by name.
- Predicted both VM IPs (10.0.0.4 and 10.0.0.68) from the reserved-IP rule — both exactly right. (First predicted the network address; corrected to range start + 4.)
- Hit 3 real-world problems: no VM capacity in North Europe (moved to UK South), tag policy vs the DNS link form (used Azure CLI with --tags), and a VNet created in the wrong resource group (fixed with az resource move).

### 2026-11-09 — OSI and TCP/IP models (Week 3, Mon)
1. The OSI model is a map that splits networking into 7 layers, so you can say where something happens or where a problem is (the protocols — HTTP, TCP, IP — are the actual rules).
2. Layer 2 handles MAC addresses (the postman walking your street); layer 3 handles IP addresses (the street address, routed between towns by the post office); layer 4 handles ports (which flat in the building); layer 7 handles the HTTP request or DNS query (the question being asked).
3. "Transport" doesn't mean routing — it means which app on the device gets the data. Routing is layer 3, Network.
- TCP/IP model: Application (OSI 5–7), Transport (4), Internet (3), Network Access (1–2).
- Quiz: 3/6 first try (put MAC at 3, routing at 4, HTTP at 6), then 3/3 after the letter analogy.

### 2026-11-09 (cont.) — TCP vs UDP and key ports (Week 3, Tue)
1. TCP sets up a connection first with a 3-way handshake (SYN, SYN-ACK, ACK) and checks every piece arrives, so it's reliable but slower — used for web pages and SSH. UDP has no connection and just sends; it's faster, but lost pieces stay lost — used for video calls and DNS lookups.
2. Ports: 22 SSH/TCP (Linux terminal), 53 DNS/UDP (name lookups), 80 HTTP/TCP (web page), 443 HTTPS/TCP (secure web page), 3389 RDP/TCP (Windows remote desktop).
3. "Any" means anyone on the internet can reach the login and try passwords all day, which isn't safe. Fix: restrict the source to my IP, or use Azure Bastion / no public IP.
- Quiz: swapped 22 and 3389 at first; mixed up "protocol" (TCP/UDP) with a service name. Memory hook: SSH double S = 22 double 2; RDP = Remote Desktop = Windows.

### 2026-11-09 (cont.) — Routing (Week 3, Wed)
1. If the destination is outside its subnet, a device sends the packet to its default gateway. In Azure the default gateway is the subnet's first address + 1 (10.0.0.1 for 10.0.0.0/26, 10.0.0.65 for 10.0.0.64/27).
2. A routing table is a list of destination → next hop. 0.0.0.0/0 is the default route: it means "everything else" and is used when nothing more specific matches.
3. Longest prefix match: first check each route's range to see which ones match, then if more than one matches, the most specific route (biggest /N) wins.
- Azure creates system routes automatically (VNet range → stays in the VNet), which is why my two subnets could ping each other. UDRs override them later (AZ-700).
- Quiz: 4/6 first try — stopped at a /24 when a /25 also matched; thought 10.5.0.1 matched 10.0.0.0/16. Then 2/2 on the hard follow-ups.

### 2026-11-09 (cont.) — NAT and PAT (Week 3, Thu)
1. NAT is when a router swaps a private IP for a public IP, because there aren't enough IPv4 addresses for every device. Static NAT maps one private to one public; PAT maps many private addresses to one public address.
2. PAT tells devices apart by the outside port it gives each one (e.g. Mac → 40001, phone → 40002); the public IP is shared, so it can't.
3. Table entries are only created when a device inside starts a connection outward, so a connection started from outside has no entry and the router drops it (unless there's port forwarding).
- PAT changes Layer 3 (IP) and Layer 4 (port). Azure: a VM's public IP is static NAT (the VM only sees its 10.x address); Azure NAT Gateway is PAT for a whole subnet (AZ-700).
- Quiz: 2/5 first try — thought PAT touched Layer 2, and that an outside connection "depends". Fixed with the outside-port explanation.

### 2026-11-09 (cont.) — Stateful vs stateless firewalls (Week 3, Fri)
1. A stateful firewall remembers connections in a state table (like the NAT translation table); a stateless firewall checks every packet with no memory.
2. An NSG doesn't need outbound rules for replies because it's stateful — it remembers the inbound connection and lets the replies out.
3. NSG vs Azure Firewall (didn't know this one — learned it): NSG is free, sits on each subnet or NIC and filters by IP + port (L3–4); Azure Firewall is paid, central for the whole network, and can filter by domain name (L7). NSG = the lock on every door, Azure Firewall = the security desk at the entrance. Real designs use both.
- NSG default rules: AllowVnetInBound (65000) — why vm-web could ping vm-app; DenyAllInBound (65500) blocks the rest from outside.
- Quiz: 2.5/5 — 5th topic of the night. Missed that a stateless firewall blocks the replies, so the website never loads.

### 2026-11-10 — NSG lab (Week 3, Sat)
- Built vm-web with nginx and two NSG rules (SSH from my IP, HTTP from anywhere). Predicted 5 outcomes first: 3/5 right — missed that 3389 from my IP is denied (rule 100 only matches port 22) and that replies are allowed by stateful filtering.
- Tested from my Mac (browser, SSH, nc on 3389) and with Network Watcher IP flow verify — every result matched the corrected predictions.
- Predicted the VM IP as 10.0.0.0 again (network address) — it's 10.0.0.4. Same slip as last week; needs a card.
- Fixed 3 problems: SSH key generation glitch, running SSH in Cloud Shell instead of my Mac, and the tag policy blocking Network Watcher.

### 2026-11-11 — AZ-900 Study Cram, full video (Week 4, Mon–Tue)
1. IaaS, PaaS and SaaS differ in how much control I keep versus how much the cloud provider manages. IaaS = Azure Virtual Machines, PaaS = Google App Engine / Azure App Service, SaaS = Gmail.
2. In the shared responsibility model, Microsoft always handles the physical layer (datacenters, hardware, physical network); I always handle my data, my accounts/identities and my devices.
3. Already done in a lab: creating a VM and choosing its region (and seeing North Europe run out of capacity).
4. A region is a geographic area with datacenters; an availability zone is a separate datacenter within one region (protects against one datacenter failing); a region pair is two regions paired for disaster recovery (protects against a whole region failing).
5. Hierarchy: management group → subscription → resource group → resource.
6. New to me: Azure Marketplace — a catalogue of ready-made images and solutions (the Ubuntu image I used came from it).
- First answers to 2 and 4 described the topic instead of answering the question. Lesson for the exam: answer *which* or *how they differ*, not what the topic is.

### 2026-11-11 (cont.) — MS Learn: Describe cloud computing (Week 4, Wed)
- Knowledge check: 3/3.
1. Public cloud: the provider delivers infrastructure, storage and apps over the internet, shared by many customers. Private cloud: all hardware and software dedicated to one organisation. Hybrid: a mix of both, with apps and data able to move between them.
2. Consumption-based model: pay only for what you use, with no upfront cost — unlike buying servers, where you pay a large amount up front and keep paying even when they sit idle.
3. On an IaaS VM, **I** manage the operating system (patching, updates) — first answered "both". Microsoft handles the physical host and hypervisor. Moving IaaS → PaaS → SaaS, Microsoft takes on more (PaaS: Microsoft manages the OS).

### 2026-11-12 — MS Learn: Benefits of cloud services (Week 4, Thu)
- Knowledge check: 2/3 — missed "adding or removing VMs/containers to meet demand" (answered vertical; it's horizontal). Hook: horizontal = side by side (more machines), vertical = up (bigger machine).
1. High availability measures uptime and accessibility; reliability is the ability to recover from failures and keep working (e.g. availability zones, region pairs).
2. Scalability is the ability to expand capacity for long-term growth; elasticity is scaling up and down automatically based on immediate demand.
3. Vertical scaling adds power to the same machine (e.g. D2s_v4 → D4s_v4); horizontal scaling adds more machines (e.g. 3 copies of a VM behind a load balancer, or a VM Scale Set).
4. An SLA is a service level agreement between provider and customer. 99.9% means the service is up 99.9% of the time — about 43 minutes of downtime a month, ~8.7 hours a year.
- All four answers described how things differ — last time's lesson applied.

### 2026-11-16 — MS Learn: Cloud service types (Week 4, Fri)
- Knowledge check: 2/2.
1. CapEx is an upfront, one-time investment in physical or long-term assets; OpEx is a recurring day-to-day cost for services. Cloud is OpEx.
2. Windows Server VM with my own software = IaaS; web app code on Azure App Service = PaaS; Microsoft 365 email = SaaS.
3. Serverless: the servers still exist, but the provider manages them completely — I write only the code and pay per run (e.g. Azure Functions).
4. IaaS vs PaaS: IaaS gives more control and flexibility, but more management responsibility and operational complexity.
- 5/5 first try.

### 2026-11-19 — Decision: AZ-900 waits for the work voucher
- Work voucher still has no date. Decided not to pay for AZ-900 now: finish AZ-900 domains 2–3 (they're AZ-104 foundations), start AZ-104 in early December, and sit AZ-900 when the voucher arrives (one week of practice tests).
- Deadline: if no voucher by 31 Jan 2027, book AZ-900 and pay.

### 2026-11-19 (cont.) — MS Learn: Core architectural components (Week 5, Mon)
- Knowledge check: 3/3.
1. A resource can only be in one resource group at a time, and resource groups can't be nested — they sit under a subscription.
2. A subscription is a billing boundary and an access control boundary.
3. Management groups manage access, policies and compliance across many subscriptions through inheritance — e.g. one "only UK South / North Europe" policy on a production management group applies to every subscription under it.
4. A sovereign region is a dedicated, isolated set of datacenters that keeps data within a country's legal boundaries. It exists because some laws require data to stay in-country and be run by vetted staff — e.g. Azure Government (US government), Azure China (run by 21Vianet).

### 2026-11-19 (cont.) — MS Learn: Azure compute (Week 5, Tue)
- Knowledge check: 4/4.
1. VM Scale Sets manage and automatically scale a group of identical VMs with demand (scalability); availability sets spread VMs across fault and update domains to survive hardware failures and planned maintenance (high availability).
2. VMs when I need full control of the OS; containers for lightweight, portable apps that run the same everywhere; Azure Functions for small pieces of code that run on events, with no servers to manage (serverless).
3. Azure Virtual Desktop is a cloud desktop service giving users a full Windows desktop and apps from almost any device. Unlike a single VM, it's centrally managed and supports multi-session Windows 10/11 (several users on one VM).
4. PaaS for hosting websites: Azure App Service.

### 2026-11-19 (cont.) — MS Learn: Azure networking (Week 5, Wed)
- Knowledge check: 4/4.
1. VPN Gateway goes over the internet, encrypted; ExpressRoute is a private line that skips the internet — faster, steadier and private, so it costs more.
2. Site-to-site joins a whole office to Azure; point-to-site joins one laptop.
3. VNet peering joins two VNets privately over Microsoft's network. Rule: their address ranges must not overlap.
4. A public endpoint is reachable from the internet; a private endpoint gives a service a private IP inside my VNet, so it's never exposed to the internet.
- Missed the peering rule and the "why private" part at first — simplified and re-learned.

### 2026-11-19 (cont.) — MS Learn: Azure storage (Week 5, Thu)
- Knowledge check: 100%.
1. LRS keeps 3 copies in one datacenter; ZRS spreads copies across availability zones; GRS also replicates to another region for disaster recovery.
2. Archive is the cheapest tier to store data, but retrieving it is slow (hours — it must be "rehydrated") and costs more.
3. A blob stores unstructured data — images, videos, documents, backups.
4. AzCopy is a command-line tool to copy data to, from and between storage accounts.

### 2026-11-23 — MS Learn: Identity, access and security (Week 5, Fri)
- Knowledge check: 4/4.
1. Authentication verifies who the user is; authorisation decides what they're allowed to access and do.
2. MFA requires two or more independent factors: something you know (password), something you have (phone), something you are (fingerprint/face).
3. Conditional Access is an if → then rule: if the sign-in signals (user, location, device, app, risk) look a certain way, then allow, require MFA, or block — e.g. sign-in from outside Ireland → require MFA. (First answer was cut off.)
4. Zero Trust: never trust, always verify.

### 2026-12-02 — Phase 2 starts: AZ-104 Study Cram, identity (Week 7, Mon)
- Started AZ-104 five days ahead of plan. AZ-900 governance module and practice assessment deferred to AZ-900 exam week.
1. On-prem AD runs on local company servers for office networks; Entra ID is cloud identity for cloud apps and remote access. They can be joined with Entra Connect (hybrid identity).
2. Assigned group membership is managed by hand; dynamic membership adds and removes members automatically from rules on attributes.
3. A guest is an external person invited in with limited access to shared resources (Entra B2B) — used for partners, contractors or clients without creating them a full account.
4. Only admins (User Administrator / Global Administrator) can create users by default — but ordinary members can invite guests by default.

### 2026-12-03 — Set up Entra ID P2 trial (Week 7 prep)
- Signing in with a personal Microsoft account sent me to Microsoft's new-business sign-up instead of activating in my tenant. Fix: created a tenant admin user (admin@…onmicrosoft.com) with Global Administrator and used that.
- The trial checkout needed a billing account role and a billing profile before "Next" worked.
- P2 trial now active: 25 licences, expires 2 Jan 2027. Recurring billing was **On** by default (would have become paid on 3 Jan) — switched to "Cancel on expiration". Lesson: always check renewal settings on trials.
- Licence assignment now happens in the Microsoft 365 admin center, not in Entra.

### 2026-12-03 (cont.) — Entra ID hands-on (Week 7, Tue–Wed)
- Created alex.test (IT) and sam.test (Sales), an assigned group with both, and a dynamic group (department = IT). Predicted only Alex would join the dynamic group — correct.
- Invited a guest: User type Guest, Invitation state Pending acceptance, #EXT# in the username. Invite email never arrived.
- Assigned an Entra ID P2 licence to Alex in the Microsoft 365 admin center.
- Noticed my own personal account also shows #EXT# — the same reason the P2 trial wouldn't activate from it.
- Write-up: week-08-entra-identity/README.md

### 2026-12-03 (cont.) — SSPR (Week 7, Thu)
- Enabled SSPR for grp-lab-assigned. Predicted Sam can use it and the guest can't — correct.
- Password reset's method list now only shows Security questions; Email, Authenticator, SMS etc. live in the Authentication methods policy (Email OTP was already on for all users; SMS and Voice off by default).
- Signed in as Alex, registered an email, then reset Alex's own password at passwordreset.microsoftonline.com. Worked.

### 2026-12-04 — Review + subnetting drills (Week 7, Fri)
- 10/10 subnetting drills including /16–/23, worked out on paper: six 3rd-octet questions (/16, /17, /19 ×3, /22) all correct — the type I got wrong in November.
- Identity review: #EXT# = any external account (guests *and* personal Microsoft accounts). SSPR on one selected group: users outside the group and guests can't use it; group members can; admins always can.
- Skipping Microsoft's Lab 01 (already covered in my own Entra lab). Next: Week 8, RBAC and subscriptions.

### 2026-12-06 — AZ-900 practice assessment (baseline)
- Shared responsibility table filled in from memory: 24/24 correct (diagram in az-900/).
- Practice assessment baseline: **50%**, done in 16 minutes (~19 s/question — too fast).
- Rough split: cloud concepts ~8/14, architecture & services ~11/19, management & governance ~6/17 (module not studied yet).
- Missed things I already knew when rushing: customer manages OS in IaaS; subscription = separate invoices; approved client apps = Conditional Access.
- Main gaps: ARM / ARM templates, Azure Monitor, tags, Service Health, resource locks, Cloud Shell, Azure Arc; agility, geo-distribution, defence in depth, SLA ↔ high availability, AKS, SMB/NFS.
- Plan: do the governance module, drill the missed-question cards, retake slowly in AZ-900 exam week (target 80%+ twice).

### 2026-12-07 — AZ-900 management and governance (recall check)
1. Pricing calculator estimates the cost of specific services I plan to use; the TCO calculator compares running my on-premises setup (incl. power, cooling, space, labour) against moving to the cloud.
2. Azure Policy controls what configurations resources may have, whoever deploys them; a resource lock blocks deletion or changes for everyone; RBAC controls who can do what, on which resources.
3. ARM is Azure's deployment and management layer that every create/update/delete goes through; an ARM template is a declarative JSON file describing what to deploy (infrastructure as code).
4. Azure Monitor collects metrics/logs and alerts on what's happening in my environment; Service Health shows Azure outages, maintenance and advisories affecting my subscriptions and regions; Advisor gives best-practice recommendations (cost, security, reliability, performance, operational excellence).
5. Azure Arc extends Azure management, governance and security to resources outside Azure.
- 5/5 — skipped rereading the module.

### 2026-12-07 (cont.) — AZ-900 practice assessment #2
- **54%** in 11 minutes (~13 s/question) — faster than the 50% attempt, not slower.
- Missed things I'd answered correctly in writing the same day: four "SaaS" answers in a row (most control, OS, dev platform, VNets), ARM → Azure Sphere, availability zones vs region pairs. Repeated two of yesterday's exact wrong answers (subscriptions, Azure Monitor).
- Conclusion: the gap is reading speed, not knowledge. Pausing practice tests until AZ-900 exam week; next time say the answer and why before clicking.

### 2026-12-07 (cont.) — RBAC lab (Week 8)
- Gave Sam Reader on rg-week8-rbac. Predicted he couldn't create a storage account — correct (AuthorizationFailed on deployments/validate).
- Sam first saw nothing at all: the assignment was PIM "Eligible", not Active, because Entra ID P2 is on. Re-created it as Active.
- Switched Sam to Contributor (delete + re-add; it's under Privileged administrator roles). Predicted he could create resources but not grant access — both correct ("Add role assignment" disabled).
- Owner = Contributor + User Access Administrator. Resource group deleted.
- Write-up: week-09-rbac/README.md
- Recall: Owner manages resources and access; Contributor manages resources but can't assign roles; Reader views only. Owner (and User Access Administrator) can give access. Global Administrator is an Entra role with no Azure access by default — but it can switch on "Access management for Azure resources" to get User Access Administrator at root scope (the "elevated access" banner).

### 2026-12-08 — Entra roles vs Azure roles + management groups (Week 8)
- Cleanup: switched off Global Admin elevated access (UAA at root gone) and deleted the leftover Resource Mover managed identity's UAA + Contributor on the subscription.
- Alex with Entra **User Administrator**: predicted he could create users but see no Azure resources — both correct ("Don't have a subscription?").
- Created `mg-lab`, moved PAYG-Learning under it, gave Sam Reader on `mg-lab` only. First predicted no, then switched to yes without a reason — yes was right: Sam saw the subscription and all RGs, scope "Management group (Inherited)".
- Hit "does not have authorization" adding the role right after creating `mg-lab` despite being Owner — stale token; sign out/in fixed it.
- Recall (2/3): Entra roles ≠ Azure RBAC ✅; I said Sam was "in" the management group — wrong: subscriptions sit under MGs, Sam's role was assigned at MG **scope** and inherited down ⚠️; 40 subscriptions → assign at the MG ✅ (missed the why: one assignment, inherits, new subs covered; assign to a group).
- Lesson: don't flip a prediction without a reason.
- Write-up: week-10-entra-vs-azure-roles-mg/README.md

### 2026-12-11 — Custom RBAC role (Week 8, Fri)
- (Wed–Thu Week 8 tasks were covered in the Dec 8 lab; Wed spent catching up on Anki.)
- Built "Help Desk Support": cloned Reader + `Microsoft.Support/*`, excluded `register/action`, assignable at the subscription. Covers Lab 02a's custom role task.
- Predictions as Sam: support request yes ✅ (`supportTickets/write`); create RG no ✅ (no `resourceGroups/write`, deny by default); "Contributor + this role still blocks register" yes ❌ — NotActions isn't a deny, roles add up.
- Gave answers without reasons until pushed — again.
- Recall (~2/3): NotActions not a deny ⚠️ (missed the why: another role can grant it); AssignableScopes = where it can be assigned ✅ but skipped "add the MG scope" ⚠️; restart-not-delete → custom role with `virtualMachines/restart/action` ✅ (missed provider + why: VM Contributor includes delete).
- Activity log (Lab 02a's last task): found the whole week's RBAC changes. Predicted with a reason that the mg-lab Reader assignment wouldn't be in the subscription's log (management group scope) ✅. JSON: `caller` = who; `requestbody` has IDs (PrincipalId, RoleDefinitionId), not names. Logs kept 90 days unless exported. Lab 02a done.
- Write-up: week-11-custom-rbac-role/README.md

### 2026-12-14 — Azure Policy: Allowed locations (Week 9, Mon)
- Assigned built-in Allowed locations (UK South only) to rg-week9-policy. All three predictions right **with reasons**: blocked inside the RG, allowed in NetworkWatcherRG, Owner can't bypass (but can edit/delete the assignment or add an exemption).
- Trap: West Europe failed with `RequestDisallowedByAzure` (region not accepting new customers) — Microsoft's restriction, not my policy. Retested in North Europe: 'deny' Policy action showed Allowed locations, effect Deny, scope rg-week9-policy, no exemptions.
- Recall (2.5/3, Dec 15): definition/initiative/assignment ✅; Audit to report without breaking ✅; ByPolicy vs ByAzure ⚠️ — ByPolicy isn't only custom rules (built-ins assigned by your org); ByAzure = platform restriction, fix by region/size or support request.
- Write-up: week-12-azure-policy/README.md

### 2026-12-15 — Resource locks (Week 9, Tue)
- Lock on rg-week9-locks, tested on vnet-lock. 5/5 predictions right, all with reasons: Delete lock → subnet added ✅, VNet delete blocked ✅; ReadOnly → subnet blocked ✅, tag blocked (ScopeLocked) ✅, RG delete blocked ✅.
- Recall 3/3 (first clean sweep): Delete lock for production; ReadOnly blocks listKeys because it's a POST; Owner removes the lock first (locks sit on top of RBAC, Owner can delete locks).
- Write-up: week-13-resource-locks/README.md

### 2026-12-16 — Moving resources (Week 9, Wed)
- Moved vnet-move from rg-move-src to rg-move-dst. 4/4 predictions with reasons: ID changes ✅, doesn't pick up the new RG's tags ✅, stays UK South ✅, Sam (Reader on the source RG) loses sight of it ✅.
- Stale portal trap: first ID copy still showed rg-move-src; reopening from the new RG showed rg-move-dst.
- Recall 1.5/3: VM without disk/NIC fails ✅ (dependencies move together); region change needs Resource Mover, not an RG move ✅ (didn't say what to use); "what to check before a move" — didn't know ❌ → IAM, resource ID references, dependencies, move support.
- Write-up: week-14-move-resources/README.md

### 2026-12-17 — Budgets, cost alerts, Advisor (Week 9, Thu)
- Created budget-learning: €5/month, Actual 50% / 100%, Forecasted 100%, email. Kept as a permanent safety net.
- Predictions: budget doesn't stop resources ✅; forecasted fires first ✅ (guessed — reason: day-2 actual ≈ 0.70 vs month forecast ≈ 20); Advisor Cost empty ✅, Security has items ❌ (empty — nothing deployed).
- Surprise: Reliability "Use NAT gateway for outbound connectivity" — default outbound access retired, subnets private by default. VNet already deleted: Advisor lags 48–72 h.
- Recall 3/3: forecasted for early warning; action group → automation to stop VMs; Advisor isn't real-time.
- Write-up: week-15-budgets-advisor/README.md

### 2026-12-18 — Identity & governance review (Week 9, Fri)
- 10 scenario questions across Labs 08–15, no portal: 8/10 first pass.
- Missed: Q2 (Sam sees nothing) — first said portal/directory view; real cause from my own lab: PIM assignment Eligible, not Active. Also RBAC changes aren't instant (stale token, Dec 8).
- Q10: auto-shutdown is schedule-based, not spend-based. Correct answer: forecasted budget alert for early warning + action group → automation (runbook) to stop VMs.
- Q9 (what to check before a move) now right: move support + dependencies (also IAM and resource ID references).
- Week 9 done. Lab 02b covered by Lab 12. Christmas break Dec 21 – Jan 3: Anki only.

## Open questions

- 
