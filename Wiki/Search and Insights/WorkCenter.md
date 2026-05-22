---
title: PeopleSoft WorkCenter V3 — Work Management and Embedded Insights
created: 2026-05-22
updated: 2026-05-22
source: P052577_Work_Center_Final_38.pdf
tags: [search-and-insights, workcenter, fluid, embedded-insights, hcm, fscm, blueprint4d]
---

# PeopleSoft WorkCenter V3 — Work Management and Embedded Insights

## Summary
Presented by Alex Man (Oracle Group VP Applications Development) at Blueprint 4D 2026 (May 5, 2026), this session covers the WorkCenter evolution from V1 Classic (2013) through V3 Work Management and Embedded Insights. V3 introduces the ability to assign exceptions to users or groups, track ownership and follow-up, and embed live Insights dashboards directly within a WorkCenter — turning it from a navigation hub into an operational command center.

## Key Points
- V1 Classic WorkCenter (2013), V2 Fluid WorkCenter (HCM PI 28 Oct 2018 / FSCM PI 18 May 2016), V3 Work Management + Embedded Insights (2025-2026)
- Work Management: assign exceptions to users or groups, track ownership, audit history, overdue alerts
- Embedded Insights: live dashboards inside the WorkCenter — no navigation required
- HCM: Work Mgmt delivered PI 54 (Jan 2026); Embedded Insights US Payroll targeted PI 56 (Nov 2026)
- FSCM: Work Mgmt delivered PI 54 (Jul 2025); Embedded Insights Expenses + AP targeted PI 57 (Jul 2026)
- New WorkCenters added: Absence Management (HCM PI 55 May 2026), Procurement and Lease Administration (FSCM)

## Details
### WorkCenter Version History
| Version | Timeframe | Key Capability |
|---------|-----------|----------------|
| V1 Classic | 2013 | Static links, basic task grouping |
| V2 Fluid | HCM PI 28 (Oct 2018) / FSCM PI 18 (May 2016) | Fluid UI, configurable sections, My Work |
| V3 Work Management + Embedded Insights | 2025-2026 | Assignment, ownership tracking, live dashboards |

V3 represents a shift in design intent: WorkCenters are no longer just navigation shortcuts — they are where work is owned, tracked, and measured.

### Work Management (V3)
Work Management adds a structured task layer to WorkCenter exceptions:
- **Assign to user or group**: Route an exception item to a specific person or team responsible for resolution
- **Track ownership**: See who owns each item, when it was assigned, and the current status
- **Follow-up tracking**: Record follow-up actions taken against an exception
- **Audit history**: Full history of who touched an exception and what they did
- **Overdue alerts**: Configurable thresholds that flag items approaching or past resolution SLA

This makes WorkCenters the natural home for exception management workflows that previously lived in emails or spreadsheets.

### Embedded Insights
Embedded Insights places live OpenSearch-powered dashboards directly inside a WorkCenter panel:
- Dashboards update in real time as underlying data changes
- No separate navigation to the Insights application — context stays in the WorkCenter
- Dashboards can be filtered by the WorkCenter's current context (e.g., only show payroll exceptions for the current pay period)

Embedded Insights depends on the Search and Insights infrastructure (see [[SearchAndInsightsDeploymentTips]]).

### Delivery Milestones
**HCM**:
- Work Management: delivered PI 54 (January 2026)
- Embedded Insights — US Payroll: targeted PI 56 (November 2026)

**FSCM**:
- Work Management: delivered PI 54 (July 2025)
- Embedded Insights — Expenses: targeted PI 57 (July 2026)
- Embedded Insights — AP: targeted PI 57 (July 2026)

**New WorkCenters**:
- Absence Management (HCM PI 55, May 2026)
- Procurement WorkCenter (FSCM PI 53)
- Lease Administration WorkCenter (FSCM PI 54)

### Roadmap Themes
- **Configurable My Work**: Allow admins to configure which My Work items appear without code customization
- **Fluid conversion tooling**: Automate conversion of Classic WorkCenters to Fluid
- **Simplified PUM adoption**: Reduce the effort required to keep WorkCenter configurations current across PUM updates

## Related Concepts
- [[SearchAndInsightsDeploymentTips]] — Embedded Insights depends on the OpenSearch/OSD infrastructure this session covers
- [[CustomizationInsights2026]] — Customization Insights and WorkCenter V3 are both delivered via the same Search and Insights investment area
- [[PeopleSoftEnergizerBunny]] — WorkCenter V3 is part of the broader PeopleSoft roadmap investment in Embedded Insights

## Source Excerpts
> "WorkCenter V3 is not a navigation tool. It is where your team owns work, tracks exceptions, and sees the data that tells them what to do next — all without leaving the page."

> "Embedded Insights inside a WorkCenter means the dashboard is not separate from the work. It is the context for the work."

## Log
- 2026-05-22: Page created from P052577_Work_Center_Final_38.pdf
