---
title: NBCC Case Study — OCI Advantage with PeopleSoft Cloud Manager
created: 2026-05-22
updated: 2026-05-22
source: NBCC_Case_Study_OCI_Advantage_PeopleSoft_Cloud_Manager_42.pdf
tags: [oci, cloud-manager, campus-solutions, case-study, peoplesoft, smact-works, blueprint4d]
---

# NBCC Case Study — OCI Advantage with PeopleSoft Cloud Manager

## Summary
Presented by SMACT Works at Blueprint 4D 2026 (April 2026), this session covers New Brunswick Community College's (NBCC) journey modernizing PeopleSoft Campus Solutions on OCI using Cloud Manager. The case study provides a replicable framework — phased implementation roadmap, cross-functional resource model, and Policy Manager cost model — for institutions considering a similar move.

## Key Points
- NBCC serves 10,000+ students across 6 campus communities in New Brunswick, with 100,000+ alumni
- Goal: make environment delivery, patching, refresh, and cost control repeatable — not just move servers
- Six-phase implementation: Readiness → OCI Foundation → Cloud Manager → First Wave → Automation → Operate
- 16-week pragmatic timeline from discovery to operational handoff
- Policy Manager cost model: 40% runtime reduction → $7,600/month avoided → $92,100 annualized savings
- Resource model is cross-functional: PeopleSoft admin, Oracle DBA, OCI architect, campus functional leads, security/FinOps, executive sponsor

## Details
### Institutional Context
NBCC's academic calendar creates sharp usage peaks (registration, census, tuition deadlines, grading). Distributed campus model requires reliable integrations across 6 locations. The modernization goal was not simply server migration but making operations elastic and repeatable while protecting continuity for students and staff.

### The Modernization Thesis
The session frames Cloud Manager as the "operating system for PeopleSoft lifecycle work." The before/after contrast:

| Before | With Cloud Manager |
|--------|-------------------|
| Manual build steps | Templates and topologies |
| Long-lived non-prod capacity | Policy-driven lifecycle actions |
| Patch windows driven by effort | Automated PUM/PRP/PeopleTools flow |
| Limited self-service | Single view of managed environments |

### Six-Phase Implementation
0. **Readiness**: Inventory Campus Solutions, integrations, DB, COBOL, nVision, batch, monitoring, and data residency constraints
1. **OCI Foundation**: Tenancy, compartments, IAM, VCN, vault, keys, Object Storage, FSS, Resource Manager
2. **Cloud Manager**: Marketplace stack, CLADM setup, MOS credentials, PUM channels, repository, images
3. **First Wave**: Migrate or import Campus Solutions, prove templates, backup/restore, refresh, and validation
4. **Automation**: Policy Manager schedules, patch policies, scale actions, tagging, monitoring, runbooks
5. **Operate**: FinOps review, DR tests, cutover playbooks, release cadence, service ownership

### 16-Week Timeline
| Weeks | Activity |
|-------|----------|
| 1-2 | Discovery and business case |
| 3-5 | OCI foundation and Cloud Manager install |
| 6-9 | First managed Campus Solutions environment |
| 10-12 | Policy Manager, backup/refresh, performance validation |
| 13-16 | Operational handoff, FinOps review, next-wave roadmap |

### Policy Manager Cost Model
NBCC runs 6 non-production environments. Without Policy Manager, all 6 run always-on at approximately $1,600/month each. Policy Manager scheduled stop/start achieves a 40% runtime reduction:
- 6 environments × $1,600 = $9,600/month baseline
- 40% reduction = $3,840 saved/month
- Net: **$7,600/month avoided**, **$92,100 annualized savings**

Savings scale with environment count, shape size, schedule aggressiveness, and academic calendar alignment.

### Cross-Functional Resource Model
Implementation requires more than infrastructure skills:
- **Executive sponsor**: Scope, funding, policy decisions, and outcome ownership
- **Project lead/PM**: Plan, RAID log, cutover gates, communications
- **PeopleSoft admin**: Cloud Manager setup, PIA/domains, templates, PUM/PRP lifecycle
- **Oracle DBA**: DBCS/ADB path, backup strategy, ZDM, refresh, TDE, performance
- **OCI architect**: Tenancy, network, IAM, compartments, vault, Object/FSS, Resource Manager
- **Campus functional leads**: Registration, admissions, financials, batch windows, UAT, go/no-go
- **Security + FinOps**: Policies, secrets, tagging, monitoring, cost controls, audit evidence

### Operating Playbook (Steady State)
Post-implementation, the operating model covers four areas:
1. **Environment catalog**: Owner, purpose, shape, calendar, cost center, expiry, data classification
2. **Release cadence**: PUM image lifecycle, PRP flow, PeopleTools patching, CPU policy windows
3. **Reliability**: Backup/restore tests, monitoring, alerting, DR assumptions, rollback scripts
4. **FinOps**: Monthly savings report, policy exceptions, idle resources, right-sizing actions

## Related Concepts
- [[CloudManagerUpdate2026]] — Cloud Manager capabilities (Policy Manager, templates, FSDR) used in this implementation
- [[DesignFirstOCIEnvironment]] — The OCI foundation phases 0-1 of this implementation depend on
- [[PeopleSoftFSDRonOCI]] — DR capabilities available after this implementation is complete

## Source Excerpts
> "The goal is not simply to move servers. The goal is to make environment delivery, patching, refresh, and cost control repeatable."

> "Cloud Manager does not create savings by itself; savings come from changing how environments are built, used, patched, and retired."

## Log
- 2026-05-22: Page created from NBCC_Case_Study_OCI_Advantage_PeopleSoft_Cloud_Manager_42.pdf
