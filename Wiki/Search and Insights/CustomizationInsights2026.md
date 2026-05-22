---
title: Customization Insights 2026
created: 2026-05-22
updated: 2026-05-22
source: Customization_Insights_-_2026_63.pdf
tags: [search-and-insights, customization, peopletools, pum, usage-monitor, blueprint4d]
---

# Customization Insights 2026

## Summary
Presented by Dan Iverson (Oracle) at Blueprint 4D 2026 (May 7, 2026), this session covers three converging capabilities: Customization Insights (PT 8.62), Customization Groups (PT 8.63), and supporting tooling improvements in Data Archive Manager, PTF, and Usage Monitor. Together these give PeopleSoft teams a data-driven view of which customizations to keep, retire, or merge during PUM adoption.

## Key Points
- Customization Insights (8.62): object-level analysis combining PeopleTools metadata, PUM metadata, and Usage Monitor data
- Customization Groups (8.63): functional grouping with Owner, Category, Complexity, and Priority attributes
- Setup path: Change Assistant > Tools > Populate Customization Insights; requires 8.62-based PUM images
- Usage Monitor: buffer default is 50,000; new PROCESSID and HOSTNAME fields; configurable commit frequency
- Data Archive Manager: parallel archiving via PSARCHIVE_DP and partition numbers
- PTF improvements: AllowEitherConditionOkay flag, PDF comparison (exit codes 0/1/2), UniqueFieldName

## Details
### Customization Insights (PT 8.62)
Customization Insights aggregates three data sources into a single object-level view:
- **PeopleTools metadata**: what has been customized (objects, types, modification history)
- **PUM metadata**: which PUM deliverables touch each customized object, and at what conflict level
- **Usage Monitor data**: whether the customized object is actually being used in production

The output is a prioritized list of customizations with conflict risk and usage data side by side. An admin can see that a customized BI Publisher report has two PUM conflicts but zero usage in 90 days — making it a clear retirement candidate.

**Setup**: Change Assistant > Tools > Populate Customization Insights. The tool requires PUM images based on PT 8.62 or later. Older images do not contain the PUM metadata structure the tool reads.

### Customization Groups (PT 8.63)
Customization Groups adds a functional analysis layer on top of Customization Insights:
- **Owner**: Who owns this customization (team, vendor, individual)
- **Category**: Functional area (Payroll, Benefits, Financials, etc.)
- **Complexity**: Effort estimate for remediation
- **Priority**: Business priority for retention vs. retirement

This allows a CFO or functional lead to review customizations by business domain rather than by technical object type. The goal is to bring functional stakeholders into PUM adoption decisions.

### Usage Monitor Improvements
Usage Monitor tracks which PeopleSoft components, pages, and objects users actually access:
- **Default buffer**: 50,000 records before flush to database
- **New fields**: PROCESSID and HOSTNAME added — enables distinguishing batch vs. online usage and tracking which app server recorded each entry
- **Commit frequency**: Now configurable separately from the buffer size — high-volume environments can tune for performance

### Data Archive Manager Enhancements
Parallel archiving allows large archive jobs to run in multiple concurrent streams:
- Configure `PSARCHIVE_DP` run control with partition numbers
- Each partition runs as an independent process
- Reduces archive window for large tables (Audit, Usage Monitor, Process Scheduler history)

### PTF (PeopleSoft Test Framework) Improvements
- **AllowEitherConditionOkay**: A new comparison flag that treats a test step as passing if either of two expected conditions is met — handles non-deterministic UI states
- **PDF comparison**: Test steps can now compare PDF output files with exit codes: 0 = identical, 1 = content differences, 2 = structural differences
- **UniqueFieldName**: Ensures field name references in test scripts are resolved unambiguously when the same field name appears on multiple components

## Related Concepts
- [[SearchAndInsightsDeploymentTips]] — Prerequisites and setup for the OpenSearch + Insights stack that Customization Insights feeds into
- [[PeopleToolsRoadmap2026]] — PT 8.62 and 8.63 context for these features; Customization Groups is an 8.63 deliverable
- [[ConfiguringAIPluginsOpenSearch]] — OpenSearch configuration that underpins the Insights dashboard layer

## Source Excerpts
> "Customization Insights gives you the three things you need to make a PUM decision: what did we change, does the PUM touch it, and is anyone actually using it."

> "Customization Groups is for the conversation you have with your CFO. They don't want to see object types — they want to see business priorities."

## Log
- 2026-05-22: Page created from Customization_Insights_-_2026_63.pdf
