---
title: Reducing Costs and Complexity in PeopleSoft
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-052042_ReducingCost_Upload_55.pdf
tags: [application-development, cost-reduction, peoplesoft, blueprint4d, workstream-tech, pfc, event-mapping]
---

# Reducing Costs and Complexity in PeopleSoft

## Summary
Presented by Samta Sharma of Workstream Tech at Blueprint 4D 2026, this session provides a practitioner's guide to the five key PeopleSoft tools that reduce implementation costs and customization complexity: Page & Field Configurator (PFC), Event Mapping, Page Composer, Drop Zones, and Application Engine (AE) Plug-ins. Each tool is explained with concrete setup steps and a real-world use case, emphasizing that all five allow configuration changes that survive PUM updates without developer intervention.

## Key Points
- Page & Field Configurator handles field-level UI changes (hide, default, required, read-only, change tracking, masking) entirely in configuration
- Event Mapping fires custom Application Class logic at component events without modifying delivered PeopleCode
- Page Composer provides drag-and-drop layout editing for Fluid approval pages
- Drop Zones embed custom Fluid SubPages into delivered pages at designated placeholder locations
- AE Plug-ins allow attaching or replacing steps in delivered Application Engine programs, including an On-Exit feature for cleanup logic
- All five tools are upgrade-safe — changes survive PUM image application
- Change Tracking in PFC now records which specific page a field change occurred on (recent enhancement)

## Details
### Page & Field Configurator (PFC)
PFC rules are applied at runtime to modify field behavior without code. Capabilities:
- **Hide/Show**: Remove fields from view based on component context, user role, or field values
- **Default Values**: Pre-populate fields on page load
- **Required/Read-Only**: Enforce validation or prevent edits
- **Change Tracking**: Log field-value changes with timestamp and user; now tracks which page the change came from
- **Data Masking**: Obscure sensitive field values (e.g., SSN) for specified roles
- **Prompt Overrides**: Change the prompt table for a field (Financials PUM 56+)

PFC rules are configured through the PFC administration component and stored in delivered tables — no App Designer work required.

### Event Mapping
Event Mapping intercepts component processor events and executes custom Application Class logic. Setup steps:
1. Create an Application Class implementing the required interface
2. Create a Related Content Service definition pointing to the class
3. In Enterprise Components → Event Mapping → Map Event to Component, map the service to the target event (PreBuild, PostBuild, SavePreChange, etc.)
4. Activate the mapping

Changes to the delivered component are never made. Mappings are migrated using ADS Data Migration Workbench with the **RCF_SERVICES** dataset.

### Page Composer
Page Composer provides a visual, drag-and-drop interface for rearranging elements on Fluid approval pages. Administrators can:
- Reorder sections and fields within a page layout
- Add or remove delivered sections
- Preview changes before activating

No App Designer access is required. Particularly useful for Approval Framework pages in HCM and FSCM.

### Drop Zones
Drop Zones insert custom Fluid SubPages into designated placeholder slots (`PT_ERCSUBPAGE_STUB`) on delivered pages. Steps:
1. Identify the target page and its Drop Zone slot
2. Build a custom Fluid SubPage with the required content
3. Configure the mapping via Configure Drop Zones
4. Test in the target component

Drop Zones support multiple custom SubPages per slot and conditional display. Migrated via ADS DMW.

### Application Engine Plug-ins
AE Plug-ins attach additional steps to delivered AE programs without modifying the delivered program itself. Features:
- **Attach**: Add a new step before or after a delivered section
- **Replace**: Substitute a delivered step with a custom step
- **On-Exit**: Define logic that runs when the AE program ends (success or failure), useful for notifications or cleanup

Like the other tools, plug-ins are stored in configuration tables and survive PUM updates.

## Related Concepts
- [[LowCodeNoDevelopment]] — Elire's session covering the same tools with a decision-framework angle
- [[PageAndFieldConfigurator]] — Oracle's own deep dive into PFC capabilities and roadmap
- [[PeopleSoftOptimization]] — Elire's methodology for systematically replacing customizations with these tools
- [[PeopleSoftLandingPage]] — Landing Page uses some of these same configuration patterns

## Source Excerpts
> "These five tools represent Oracle's investment in giving PeopleSoft customers a way to extend the application without creating upgrade barriers. The goal is zero-modification extensibility."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-052042_ReducingCost_Upload_55.pdf
