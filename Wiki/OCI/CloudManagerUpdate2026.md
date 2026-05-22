---
title: PeopleSoft Cloud Manager Update 2026
created: 2026-05-22
updated: 2026-05-22
source: Cloud_Manager_Update_-_2026_10.pdf
tags: [oci, cloud-manager, peoplesoft, pum, automation, blueprint4d, oracle]
---

# PeopleSoft Cloud Manager Update 2026

## Summary
Presented by Dan Iverson (Oracle) at Blueprint 4D 2026, this session covers PeopleSoft Cloud Manager's evolution from CM 16 through the current CM 21 release. Cloud Manager is Oracle's free orchestration tool (included for OCI customers) for provisioning, patching, upgrading, and governing PeopleSoft environments on OCI. The session details new capabilities across environment lifecycle, database options, and search infrastructure.

## Key Points
- Cloud Manager is free for OCI customers — no additional Oracle license required
- Current release: CM 21; active development continues with frequent updates
- Database Templates: new in recent releases — reusable database configurations that standardize provisioning across environments
- Exadata Sparse Clone: provision PeopleSoft environments from a production-accurate Exadata clone in minutes
- OpenSearch Clustering and Sharing: deploy multi-node OpenSearch clusters and share a single cluster across multiple PeopleSoft environments
- FSDR Integration: Cloud Manager contributes PeopleSoft-aware steps (domain stop/start, cache clear) to Full Stack DR plans
- Policy Manager: scheduled stop/start, scale, patch, and refresh policies reduce non-prod compute costs by 40%+ (see [[NBCCCaseStudy]])

## Details
### Cloud Manager Release History (CM 16 → CM 21)
Cloud Manager has evolved from a basic provisioning tool to a full lifecycle orchestration platform:

| Release | Notable Additions |
|---------|------------------|
| CM 16 | PUM automation, DPK-based provisioning |
| CM 17 | Policy Manager (scheduled actions), DBCS integration |
| CM 18 | Database Templates, topology enhancements |
| CM 19 | Exadata Sparse Clone support, FSDR integration |
| CM 20 | OpenSearch Clustering, advanced tagging |
| CM 21 | OpenSearch Sharing, performance improvements, UI refresh |

### Database Templates
Database Templates are reusable configuration objects that define database shape, version, and parameters. When a new PeopleSoft environment is provisioned, selecting a template ensures consistent database configuration without manual specification. Templates can be shared across teams and updated centrally — all environments provisioned from a template inherit the latest configuration on next provision.

### Exadata Sparse Clone
The Exadata Sparse Clone feature enables Cloud Manager to provision a PeopleSoft environment backed by a space-efficient clone of the Exadata production database. Key properties:
- Clone created in minutes regardless of database size (sparse storage — only changed blocks consume new space)
- Development and testing environments get production-accurate data without full copy time and cost
- Clones are refreshable on a schedule — dev environments stay current with production data automatically

### OpenSearch Clustering and Sharing
Cloud Manager now manages the full OpenSearch lifecycle for PeopleSoft:

**Clustering**: Deploy multi-node OpenSearch clusters (master, data, coordinating nodes) through Cloud Manager topology definitions. Eliminates manual OpenSearch installation and configuration.

**Sharing**: A single OpenSearch cluster can serve multiple PeopleSoft environments. The PeopleSoft Landing Page, Search Framework, and Insights features all consume OpenSearch — sharing a cluster across dev/test/prod-like environments reduces infrastructure cost while maintaining index isolation.

### FSDR Integration
Cloud Manager integrates with OCI Full Stack DR (see [[PeopleSoftFSDRonOCI]]) by contributing pre-built PeopleSoft-aware plan steps:
- PeopleSoft domain stop (in correct tier order before DB failover)
- Cache clear post-failover
- Process scheduler re-activation
- Domain start in the DR region

These steps are registered as custom script steps in the FSDR DR Plan, coordinated automatically during failover or drill execution.

### Policy Manager
Policy Manager is the TCO lever for non-production environments:
- **Start/Stop policies**: Define schedules (weeknights, weekends, holidays) to stop non-prod compute automatically
- **Scale policies**: Add/remove compute nodes around known peak windows (registration, batch processing)
- **Patch policies**: Apply PUM images, PRPs, and PeopleTools updates during defined maintenance windows
- **Refresh policies**: Automate backup, clone, and restore sequences with pre/post hook scripts

NBCC case study measured 40% compute cost reduction from stop/start policies alone ($92.1K annualized savings across 6 environments).

## Related Concepts
- [[DesignFirstOCIEnvironment]] — The OCI tenancy and IAM foundation Cloud Manager runs within
- [[PeopleSoftFSDRonOCI]] — FSDR integration that Cloud Manager enables for disaster recovery
- [[NBCCCaseStudy]] — Campus Solutions case study demonstrating Cloud Manager Policy Manager savings
- [[AIPoweredCloudOCI]] — OCI AI capabilities that extend Cloud Manager's intelligent operations

## Source Excerpts
> "Cloud Manager is not a migration tool — it is a lifecycle platform. The organizations getting the most value are the ones that adopted it for day-2 operations, not just the initial move."

> "Exadata Sparse Clone changed the economics of dev/test refresh. What used to take a weekend now takes minutes."

## Log
- 2026-05-22: Page created from Cloud_Manager_Update_-_2026_10.pdf
