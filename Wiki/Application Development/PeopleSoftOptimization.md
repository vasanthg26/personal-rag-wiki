---
title: PeopleSoft Optimization — Elire's Methodology
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-052359_PS_Optimization_Upload_58.pdf
tags: [application-development, optimization, customization, peoplesoft, blueprint4d, elire]
---

# PeopleSoft Optimization — Elire's Methodology

## Summary
Presented by Ryan Martiny and Josh Shapiro of Elire at Blueprint 4D 2026, this session introduces Elire's structured methodology for assessing and reducing PeopleSoft customizations. The approach uses proprietary accelerator tools to bucket every customization by component, applies the "7 Rs" classification framework to decide what to do with each one, and executes the work in three phases: Phase Zero (inventory), Phase One (assessment), and Phase Two (de-customization).

## Key Points
- "Phase Zero" uses Elire accelerator tools to catalog all customizations by component and type without manual review
- The 7 Rs framework classifies each customization: Retain, Remove, Replace, Reengineer, Redesign, Request, Reject
- Phase One is a full assessment — every customization is reviewed, classified, and prioritized
- Phase Two is execution — actually removing or replacing customizations using low-code tools
- Low-code alternatives (PFC, Event Mapping, Drop Zones) are the primary replacement strategy
- Reducing customizations lowers PUM application time, testing scope, and upgrade risk
- Elire's tooling can generate a customization heat map showing which modules carry the most modification debt

## Details
### The 7 Rs Classification Framework
Every PeopleSoft customization is assigned one of seven dispositions:

| R | Meaning | Action |
|---|---------|--------|
| **Retain** | Business-critical, no low-code alternative | Keep as-is; document and monitor |
| **Remove** | No longer needed | Delete from the system |
| **Replace** | Functionality now delivered by Oracle | Switch to delivered feature |
| **Reengineer** | Can be rebuilt using low-code tools | Re-implement via PFC/Event Mapping/Drop Zone |
| **Redesign** | Business process change eliminates the need | Process redesign instead of technical fix |
| **Request** | Enhancement request to Oracle | Submit to Oracle development |
| **Reject** | Was never a valid requirement | Remove without replacement |

### Three-Phase Approach
**Phase Zero — Inventory (Accelerator-Driven)**
Elire's proprietary tools scan the PeopleSoft database and generate a complete inventory of customized objects, grouped by component. Output is a heat map showing modification density by module. This replaces weeks of manual audit work.

**Phase One — Assessment**
A consultant-led review of each customization in the inventory. Every item is classified using the 7 Rs and assigned a priority and estimated effort. The output is a remediation roadmap sorted by business impact and implementation complexity.

**Phase Two — De-Customization**
Execution of the Phase One roadmap:
- "Remove" items are deleted
- "Replace" items are switched to delivered functionality after regression testing
- "Reengineer" items are rebuilt using PFC, Event Mapping, or Drop Zones
- "Retain" items are documented and added to a monitoring list for future review

### Why This Matters
Each customization that survives a PUM image update requires:
- A developer to review and potentially re-apply the change
- Testing to verify the customization still works with the new delivered code
- Documentation to track the modification over time

Reducing the customization footprint directly reduces PUM cycle time and the cost of staying current on Oracle's quarterly update cadence.

## Related Concepts
- [[LowCodeNoDevelopment]] — The specific tools (PFC, Event Mapping, Drop Zones) used in Phase Two de-customization
- [[ReducingCostsComplexity]] — Parallel session on same tools with cost/ROI framing
- [[PageAndFieldConfigurator]] — Primary low-code replacement for UI customizations
- [[PeopleToolsRoadmap2026]] — Oracle's platform direction that makes low-code tools increasingly capable

## Source Excerpts
> "Every customization you carry is a tax you pay every time you apply a PUM image. Phase Zero shows you exactly how large your tax bill is."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-052359_PS_Optimization_Upload_58.pdf
