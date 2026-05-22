---
title: Avoiding Hidden Oracle Licensing Pitfalls
created: 2026-05-22
updated: 2026-05-22
source: Avoiding_Hidden_Licensing_Pitfalls__-__Final_11.pdf
tags: [other, oracle-licensing, compliance, audit, risk-management]
---

# Avoiding Hidden Oracle Licensing Pitfalls

## Summary
Presented by Dr. Michael Corey and Dean Bolton (LicenseFortress), this session covers the most common Oracle licensing compliance risks that PeopleSoft customers face. The central finding: zero percent of audited companies are fully compliant. Risk comes not from intentional misuse but from contracts that are misunderstood, environments that are built without license awareness, and configuration drift that accumulates silently over time.

## Key Points
- 0% of audited Oracle customers are found to be fully compliant — compliance gaps are the norm, not the exception
- Risk triangle: three sources of exposure — contracts (misunderstood terms), environment build (unlicensed options activated), and configuration drift (licenses that widen scope over time)
- Oracle Options and Packs (e.g., Partitioning, Diagnostics Pack, Tuning Pack) must match the Database Enterprise Edition (DBEE) license count exactly
- Support level matching rule: all databases in a cluster must be at the same Oracle support level (Premier, Extended, etc.)
- Indirect access and multiplexing: users who access Oracle data through middleware, APIs, or third-party tools may require Oracle licenses
- Oracle Processor Core Factor Table: not all processors count the same — AMD and Intel chips have multipliers below 1.0, while some legacy chips exceed 1.0

## Details
### The Risk Triangle
LicenseFortress frames Oracle licensing exposure as a triangle of three compounding risks:

**1. Contracts**: Oracle licensing agreements are complex. Terms like "Named User Plus," "Processor," and "Application Specific Full Use" have precise definitions that differ from common understanding. Organizations that negotiated their contracts years ago often do not know what they actually licensed.

**2. Environment Build**: When DBAs provision new Oracle database instances, they may activate Options or Packs without realizing these are separately licensed features. Oracle Database Enterprise Edition includes a base feature set; capabilities like Partitioning, Diagnostics Pack, Real Application Clusters (RAC), and Tuning Pack each require separate licensing.

**3. Configuration Drift**: A compliant environment at initial deployment becomes non-compliant over time as features are enabled, servers are added, or processor types change. Oracle audit tools (LMS scripts) capture the state at audit time — not the state at deployment.

### Options and Packs Must Match DBEE Count
Oracle's licensing rule: the count of Options and Packs licenses must equal the count of Oracle Database Enterprise Edition licenses. Common gap:
- An organization licenses 10 DBEE processor licenses
- Partitioning (an Option) is active on 12 processor-equivalent cores
- Result: 2 processor-equivalents of unlicensed Partitioning exposure

The Partitioning Policy specifically states that if the Partitioning feature is enabled on a database, a Partitioning license is required for every processor on that server — not just the partitions that are actively used.

### Support Level Matching
All Oracle databases within a cluster must be at the same Oracle support level:
- Cannot mix Premier Support and Extended Support databases in the same cluster
- Cannot mix databases under active support with databases on unsupported versions
- Failure to match support levels can invalidate support agreements for the entire cluster

### Indirect Access and Multiplexing
Oracle's definition of a licensed user includes anyone who accesses Oracle data, regardless of how:
- Users who query Oracle data through a reporting tool (e.g., Tableau, Power BI) may require Oracle licenses
- Middleware that aggregates requests from many users and sends them to Oracle (multiplexing) does not reduce the license count — Oracle counts the humans behind the middleware, not the middleware connections
- PeopleSoft customers integrating with third-party systems should audit whether those integration paths create indirect Oracle license obligations

### Processor Core Factor Table
Oracle does not count all processor cores equally. The Processor Core Factor Table (published by Oracle) assigns multipliers:
- Intel and AMD modern processors: typically 0.5 (one Oracle processor license per 2 physical cores)
- Older or SPARC processors: may be 1.0 or higher
- Organizations migrating from on-premises to OCI should recalculate processor license counts based on OCI shape core types

### Annual Support Cost
Oracle software support is typically 22% of the net license fees per year. This makes under-licensing compounding — not only is there a license gap, but there is a corresponding 22% annual support shortfall on the unlicensed quantity.

## Related Concepts
- [[BestOfBothWorlds]] — OCI migrations can change the processor count and core factor calculations; license review should accompany any infrastructure change
- [[PeopleSoftEnergizerBunny]] — Long-term PeopleSoft investment decisions should account for the ongoing Oracle license and support cost structure

## Source Excerpts
> "Zero percent. In twenty years of auditing Oracle customers, we have never found one that was fully compliant. Not one."

> "The Partitioning Policy is the most common trap. You enable partitioning on one table for performance, and suddenly every processor on that server needs a Partitioning license."

## Log
- 2026-05-22: Page created from Avoiding_Hidden_Licensing_Pitfalls__-__Final_11.pdf
