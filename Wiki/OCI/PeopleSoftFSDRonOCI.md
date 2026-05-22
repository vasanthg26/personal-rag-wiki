---
title: PeopleSoft Full Stack Disaster Recovery on OCI
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_psadminio_FSDR_22.pdf
tags: [oci, peoplesoft, disaster-recovery, fsdr, data-guard, blueprint4d, psadminio]
---

# PeopleSoft Full Stack Disaster Recovery on OCI

## Summary
Presented by Kyle Benson (psadmin.io) at Blueprint 4D 2026, this session covers Oracle's Full Stack Disaster Recovery (FSDR) service — a native OCI service that orchestrates cross-region DR for PeopleSoft without custom scripting. FSDR coordinates the database (via Data Guard), compute, and load balancer failover through a single DR plan, enabling organizations to achieve and test RTO/RPO targets against a defined DR topology.

## Key Points
- FSDR is a native OCI service — no custom scripts or manual runbooks required for failover
- Three DR topologies: Pilot Light (hours RTO, lowest cost), Warm Standby (minutes RTO, moderate cost), Active-Active (near-zero RTO, highest cost)
- FSDR orchestrates failover; Oracle Data Guard performs the actual database replication between regions
- DR Plan = ordered list of built-in steps + custom scripts, all version-controlled in FSDR
- One-click DR drill: run a failover test without impacting production (switchover vs. failover distinction)
- Cloud Manager FSDR integration automates the PeopleSoft-specific compute and domain steps

## Details
### What FSDR Does
FSDR is an OCI platform service that coordinates all components of a PeopleSoft failover in a defined sequence:
1. Trigger Data Guard role transition (primary → standby)
2. Stop/start compute instances in the correct tier order (DB → App → Web)
3. Update load balancer backend sets to point at the DR region
4. Execute pre/post custom scripts (e.g., domain cache clear, process scheduler activation)

Without FSDR, each of these steps requires manual coordination across teams. FSDR replaces the runbook with a repeatable, auditable plan.

### Three DR Topologies
| Topology | RTO | Cost | Use Case |
|----------|-----|------|----------|
| Pilot Light | Hours | $ | Dev/test, non-critical prod |
| Warm Standby | Minutes | $$ | Production with moderate RTO |
| Active-Active | Near-zero | $$$ | Mission-critical, zero-downtime requirement |

**Pilot Light**: DR region resources are minimal (Data Guard standby DB + no running compute). On failover, FSDR provisions compute from snapshots — takes hours.

**Warm Standby**: DR compute is running but idle; Data Guard is in sync. On failover, FSDR activates the standby environment — takes minutes.

**Active-Active**: Both regions serve production traffic simultaneously; load balancer routes to both. Failover is near-instant but requires active-active application design.

### Data Guard Integration
FSDR does not replicate data itself — it delegates to Oracle Data Guard for database replication. Data Guard runs continuously between regions, keeping the standby database in sync. FSDR's role is to trigger the Data Guard role transition (switchover for planned, failover for unplanned) at the right point in the DR plan sequence.

For PeopleSoft on DBCS or ADB, Data Guard is typically included. For VM-based Oracle DB, Data Guard must be configured separately before FSDR can manage it.

### DR Plan Structure
A DR Plan in FSDR is an ordered list of plan groups, each containing steps that can run in parallel or sequence. Built-in step types include:
- Compute instance stop/start
- Load balancer backend set update
- Volume group switchover
- Data Guard role transition
- Custom script execution (OCI Functions or shell)

Cloud Manager contributes PeopleSoft-aware custom steps: domain stop/start, cache clear, and process scheduler activation are pre-built for CM-managed environments.

### DR Drills
FSDR supports non-destructive DR drills: the plan runs in "drill" mode, which validates each step against the actual environment without executing the failover. This enables quarterly DR tests without downtime risk. After a successful drill, the audit log satisfies compliance requirements.

## Related Concepts
- [[DesignFirstOCIEnvironment]] — The OCI foundation (VCN, IAM, compartments) that FSDR operates within
- [[CloudManagerUpdate2026]] — Cloud Manager's FSDR integration automates PeopleSoft-specific failover steps
- [[AIPoweredCloudOCI]] — OCI platform capabilities that complement FSDR for intelligent infrastructure management

## Source Excerpts
> "FSDR replaces the DR runbook. The runbook was your DR plan written in a document. FSDR is your DR plan enforced by the platform."

> "If you are testing your DR plan annually with a full failover weekend, you are not testing DR — you are gambling. FSDR drills let you test monthly without production risk."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_psadminio_FSDR_22.pdf
