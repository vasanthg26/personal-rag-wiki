---
title: Finding the Best of Both Worlds — State of Indiana OCI Migration
created: 2026-05-22
updated: 2026-05-22
source: BP4D-2026_P-052117_Finding_the_Best_of_Both_Worlds_21.pdf
tags: [oci, peoplesoft, migration, lift-and-shift, state-of-indiana, hybrid, blueprint4d]
---

# Finding the Best of Both Worlds — State of Indiana OCI Migration

## Summary
Presented by Joel Gibbons (State of Indiana) at Blueprint 4D 2026, this session covers Indiana's migration of 140+ PeopleSoft VMs from on-premises data centers to OCI. The "best of both worlds" framing captures Indiana's hybrid approach: use OCI infrastructure (elasticity, managed services, cost savings) while preserving the PeopleSoft investment and customizations rather than migrating to SaaS.

## Key Points
- State of Indiana migrated 140+ VMs across multiple PeopleSoft pillars to OCI
- Lift-and-shift approach: preserve all existing customizations and configurations, modernize infrastructure only
- OCI delivered 30-40% infrastructure cost reduction compared to on-premises data center costs
- Elastic compute: production environments scaled up for payroll runs and open enrollment, then scaled down
- Zero unplanned downtime during migration — phased cutover strategy with parallel run periods
- Cloud Manager adopted post-migration to govern patching, PUM delivery, and environment lifecycle
- Key lesson: OCI is not a destination — it is an enabler for the next phase of PeopleSoft modernization

## Details
### Migration Scope
Indiana's PeopleSoft portfolio covers HCM (HR, payroll, benefits), Financials, and procurement — serving state agency employees and managing state financial operations. The migration covered:
- Production, pre-production, and non-production environments
- 140+ virtual machines across all PeopleSoft tiers (web, app, process scheduler, DB)
- Integrations with state agency boundary systems and third-party vendors

### The Hybrid Strategy
Indiana explicitly rejected a full SaaS migration in favor of OCI lift-and-shift for three reasons:
1. **Customization depth**: State-specific processes, compliance requirements, and integrations are deeply embedded — rewriting them for SaaS would cost more than the migration saves
2. **Team expertise**: The internal team knows PeopleSoft deeply; retraining for a new platform during active operations is high-risk
3. **ROI timing**: OCI cost savings are immediate; SaaS ROI break-even is Year 4-6 (see [[PeopleSoftOrPeopleSaaS]] for full analysis)

### Migration Execution
**Phased approach**: Non-production environments migrated first to validate network connectivity, integration endpoints, and performance baselines. Production cutover followed after parallel run periods confirmed parity.

**Zero unplanned downtime**: Cutovers were executed during planned maintenance windows with rollback paths to on-prem confirmed before each step. No emergency reversals were required.

**Replatforming decisions**: Indiana moved from on-prem Oracle DB to DBCS on OCI (same Oracle version, different managed service). This enabled Automated Backup and simplified patching without changing application code.

### Post-Migration Wins
- Infrastructure cost reduction: 30-40% savings vs. on-premises data center run costs
- Elastic scaling: payroll processing compute scaled up 2x for monthly payroll runs, then scaled back — saving ~40% on compute vs. always-on sizing
- Cloud Manager adoption: post-migration governance via Policy Manager for scheduled stop/start, PUM delivery automation, and environment refresh
- Faster environment delivery: new non-prod environments provisioned in hours from templates vs. days from manual builds

### The "Both Worlds" Framing
- **PeopleSoft world**: Retain all customizations, integrations, team expertise, and the investment in PeopleSoft configuration built over years
- **OCI world**: Gain cloud elasticity, managed database services, automated patching, and consumption-based pricing

The argument: organizations do not have to choose between PeopleSoft and cloud benefits. OCI delivers the infrastructure advantages of cloud while the application and processes remain unchanged.

### Lessons Learned
1. Network design must be finalized before migration begins — retrofitting VCN structure mid-migration is costly
2. Integration endpoint changes (IP addresses, DNS names) require advance coordination with all consuming agencies
3. Cloud Manager should be part of the initial design, not an afterthought — it's easier to govern from day one than to retrofit governance later
4. Cost governance (tagging, Policy Manager schedules) saves more than expected when non-prod environments stop running nights and weekends

## Related Concepts
- [[PeopleSoftOrPeopleSaaS]] — The decision framework for modernization vs. SaaS migration that informed Indiana's choice
- [[CloudManagerUpdate2026]] — Cloud Manager capabilities Indiana adopted post-migration for ongoing governance
- [[DesignFirstOCIEnvironment]] — The OCI foundation design that underpins this type of migration
- [[PeopleSoftFSDRonOCI]] — DR capabilities available once on OCI

## Source Excerpts
> "We didn't move to OCI to run PeopleSoft the same way we always have. We moved to OCI so that we could stop spending time keeping the lights on and start spending time making PeopleSoft better."

> "Lift-and-shift is not the end state. It is the platform reset that makes the next phase possible."

## Log
- 2026-05-22: Page created from BP4D-2026_P-052117_Finding_the_Best_of_Both_Worlds_21.pdf
