---
title: Designing Your First OCI Environment for PeopleSoft
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_DesignYourFirstOCIEnvironment_12.pdf
tags: [oci, peoplesoft, cloud, iam, vcn, security, blueprint4d]
---

# Designing Your First OCI Environment for PeopleSoft

## Summary
Presented by Khushboo Nigam (Oracle) at Blueprint 4D 2026, this session provides a foundational guide to building a production-ready OCI tenancy for PeopleSoft. It covers OCI's structural hierarchy (tenancy → compartments → resources), IAM policies, VCN network design, and a two-phase setup approach that separates foundation infrastructure from PeopleSoft workloads.

## Key Points
- OCI hierarchy: Tenancy (root) → Compartments (logical containers) → Resources (VMs, DBs, networks)
- IAM is policy-driven: Groups + Dynamic Groups → Policies written with least-privilege statements
- VCN design for PeopleSoft: public subnet (load balancer), private subnet (web/app/PS tiers), isolated DB subnet
- Two-phase setup: Phase 1 = OCI foundation (tenancy, IAM, VCN, vault); Phase 2 = PeopleSoft workloads via Cloud Manager
- Security layers: IAM policies, Security Lists, Network Security Groups (NSGs), Web Application Firewall (WAF), OCI Vault for secrets
- Object Storage and File Storage Service (FSS) are required for Cloud Manager repository and shared config

## Details
### OCI Structural Hierarchy
The OCI tenancy is the root container representing the organization's Oracle Cloud account. All resources live inside compartments, which are logical groupings that enforce IAM boundaries. Best practice: create separate compartments for network, security, and each PeopleSoft environment (prod, non-prod).

Resources inherit policies from their compartment. Compartments can be nested but Oracle recommends a flat structure for PeopleSoft: one compartment per major environment type.

### IAM Design
**Groups**: Collections of human users. Assign admins, operators, and read-only roles using Oracle-managed or custom policies.

**Dynamic Groups**: Rule-based groups for OCI resources (compute instances, functions). Used to grant Cloud Manager instances permission to manage other resources without storing credentials.

**Policies**: Written as natural-language statements: `Allow group PeopleSoftAdmins to manage instance-family in compartment PeopleSoft-Prod`. Least-privilege: grant only what the role actually needs.

### VCN Network Architecture
A single VCN with three subnet tiers:
1. **Public subnet** — Internet-facing load balancer only; ingress limited to HTTPS (443)
2. **Private subnet** — PeopleSoft web, app, and process scheduler tiers; no direct internet access
3. **DB subnet** — Isolated; only accepts connections from the private subnet on DB port

Security Lists control subnet-level ingress/egress. NSGs allow per-instance rules and are preferred for granular control (e.g., only the app tier can reach the DB tier).

### Security Layers
- **OCI Vault**: Manages secrets (DB passwords, API keys, wallet files) — Cloud Manager integrates natively
- **WAF**: Sits in front of the public load balancer; blocks common web attacks before they reach PeopleSoft PIA
- **Bastion Service**: Provides time-limited SSH access to private subnet without a jump host

### Two-Phase Setup
**Phase 1 — Foundation:**
- Create tenancy and compartment structure
- Set up IAM groups, dynamic groups, and least-privilege policies
- Build VCN with subnets, route tables, security lists, and internet/NAT gateways
- Configure OCI Vault, Object Storage buckets, and FSS mount targets

**Phase 2 — PeopleSoft Workloads:**
- Install PeopleSoft Cloud Manager from OCI Marketplace
- Configure Cloud Manager with MOS credentials, PUM channels, and repository
- Provision first PeopleSoft environment using a validated topology template
- Establish backup/restore and Policy Manager schedules

## Related Concepts
- [[CloudManagerUpdate2026]] — Cloud Manager features and release history that sit on this OCI foundation
- [[PeopleSoftFSDRonOCI]] — Full Stack DR architecture that extends this VCN and IAM design
- [[NBCCCaseStudy]] — Practical case study of this exact setup process at a campus solutions institution
- [[AIPoweredCloudOCI]] — OCI AI capabilities available once the foundation is in place

## Source Excerpts
> "OCI is not a data center in the cloud — it is a policy-driven platform. If you design IAM and network correctly from day one, every environment you add later inherits the right controls automatically."

> "Phase 1 is foundation. Phase 2 is workloads. Do not skip Phase 1 to go faster — skipping it means rebuilding it later under pressure."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_DesignYourFirstOCIEnvironment_12.pdf
