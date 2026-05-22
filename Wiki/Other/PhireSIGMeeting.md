---
title: Phire SIG Meeting — Blueprint 4D 2026
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_PhireSIGMeetingpptx_23.pdf
tags: [other, phire, change-management, sig, peoplesoft, blueprint4d]
---

# Phire SIG Meeting — Blueprint 4D 2026

## Summary
Presented by Bernie Quiggle and Arul TT (North Dakota University System / NDUS) at Blueprint 4D 2026, this Special Interest Group (SIG) meeting covers Phire — a third-party PeopleSoft change management and workflow tool. The session covers the current Phire 20 release, community feedback comparing Phire to STAT, and the 2026 roadmap including PeopleTools 8.63 support and ServiceNow/JIRA integration.

## Key Points
- Phire is a third-party tool for PeopleSoft change management, project tracking, and environment-to-environment migration workflow
- Current release: Phire 20
- Community feedback: positive comparison to STAT — most organizations prefer Phire for ease of configuration
- 2-18 workflows per domain: the range of workflow configurations across Phire customer implementations
- 2026 roadmap: PeopleTools 8.63 support, multi-environment migration, ServiceNow/JIRA integration, new audit reports
- SIG meets quarterly; NDUS is a long-term Phire user and community champion

## Details
### What Phire Does
Phire is a change management platform purpose-built for PeopleSoft environments. Core capabilities:
- **Project tracking**: Organize PeopleSoft development work into projects with change request workflows
- **Approval workflows**: Configurable approval chains before code migrates between environments (DEV → TEST → UAT → PROD)
- **Environment-to-environment migration**: Move PeopleSoft objects (records, pages, PeopleCode, etc.) through an automated, auditable migration pipeline
- **Audit trail**: Full history of what was migrated, when, by whom, and which approvals were obtained

### Current Release: Phire 20
Phire 20 is the current production release as of Blueprint 4D 2026. NDUS has been running Phire across their university system and presents their experience as representative of the mature-use case.

### Community Feedback vs. STAT
STAT (formerly Stat by Software Pursuits, now part of Quest Software) is the primary competitor to Phire for PeopleSoft change management. Community feedback at the SIG:
- Organizations that have used both generally prefer Phire for configuration flexibility
- Phire's workflow editor is cited as more accessible to PeopleSoft administrators without deep STAT expertise
- STAT has a longer track record in some customer segments; Phire is gaining adoption among mid-market and higher education PeopleSoft customers

### Workflow Range: 2-18 per Domain
Phire implementations vary significantly in workflow complexity:
- **Simple (2-3 workflows)**: Small shop, single approval gate, minimal environment count
- **Complex (10-18 workflows)**: Large multi-pillar implementations with separate workflows per object type, environment, or change category (emergency vs. standard vs. project)

NDUS sits in the middle range, using workflows that balance governance with developer throughput.

### 2026 Roadmap
Key Phire development priorities for 2026:
- **PeopleTools 8.63 support**: Certify Phire against PT 8.63 runtime and tools changes
- **Multi-environment migration**: Enhanced support for migrating across more than two environments in a single workflow step
- **ServiceNow integration**: Link Phire change requests to ServiceNow change tickets — bidirectional status sync
- **JIRA integration**: Link Phire projects to JIRA issues for development teams that use JIRA for sprint tracking
- **New audit reports**: Expanded out-of-the-box reporting for compliance teams (SOC 2, change advisory board documentation)

## Related Concepts
- [[CloudManagerUpdate2026]] — Cloud Manager handles environment lifecycle (provisioning, patching) while Phire handles change management workflow — complementary tools
- [[PeopleSoftEnergizerBunny]] — Lifecycle Management is a PeopleSoft investment area; Phire addresses the change management layer within that space

## Source Excerpts
> "Every Phire customer has a different workflow configuration. Two organizations in the same industry with similar sizes can have very different numbers of workflows depending on their governance model."

> "The roadmap is focused on integration — ServiceNow, JIRA, and making Phire part of the broader toolchain rather than a standalone island."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_PhireSIGMeetingpptx_23.pdf
