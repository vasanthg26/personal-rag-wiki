---
title: Low-Code / No-Code Development in PeopleSoft
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-051938_LowCode_NoDev_Upload_57.pdf
tags: [application-development, low-code, peoplesoft, blueprint4d, elire, event-mapping, drop-zones]
---

# Low-Code / No-Code Development in PeopleSoft

## Summary
Presented by Ryan Martiny of Elire at Blueprint 4D 2026, this session surveys the PeopleSoft toolkit for extending and customizing the application without writing traditional PeopleCode modifications. The core tools — Event Mapping, Drop Zones, Activity Guides, and Page & Field Configurator — allow organizations to add logic, embed content, and guide users without touching delivered objects, making upgrades and PUM application dramatically simpler.

## Key Points
- Event Mapping injects custom Application Class logic at pre/post events of delivered components without modifying delivered PeopleCode
- Drop Zones allow embedding custom Fluid SubPages into delivered pages at designated placeholder slots
- Activity Guides provide step-by-step guided workflows with template-driven instance creation and PTF regression support
- Page & Field Configurator (PFC) handles hide/show, default values, required fields, and read-only — all without code
- Migration of Event Mapping and Drop Zone configurations uses ADS Data Migration Workbench (DMW) with the RCF_SERVICES data set
- Elire's recommended decision tree: PFC first → Event Mapping → Drop Zone → traditional customization (last resort)
- Embedded AI capabilities (fluid chatbots, NL Assistant) are also part of the low-code toolkit in PeopleTools 8.63

## Details
### Event Mapping
Event Mapping intercepts component processor events (PreBuild, PostBuild, SavePreChange, etc.) and fires a custom Application Class method at that point. Setup involves:
1. Write an Application Class implementing the correct interface
2. Register a Related Content Service pointing to the class
3. Map the service to the target component event via Enterprise Components → Event Mapping → Map Event to Component
4. Activate the mapping

No changes to delivered components are made. The custom logic runs alongside the delivered code. Configurations are migrated using ADS DMW with the **RCF_SERVICES** data set.

### Drop Zones
Drop Zones embed a custom Fluid SubPage into a designated placeholder (`PT_ERCSUBPAGE_STUB`) on a delivered page. Setup:
1. Identify a page that contains a Drop Zone placeholder
2. Design a custom Fluid SubPage with the desired content
3. Navigate to Configure Drop Zones and map the SubPage to the placeholder
4. Validate in the target component

Drop Zones support multiple SubPages per zone and allow conditional display logic. Like Event Mapping, they are migrated via ADS DMW.

### Activity Guides
Activity Guides define a multi-step guided process (e.g., onboarding, open enrollment). A template defines the steps; instances are created per user or transaction. Key capabilities:
- Step sequencing with required/optional designation
- Role-based step visibility
- PTF integration for automated regression testing of guide workflows
- Progress tracking and completion status

### Page & Field Configurator (PFC)
PFC is the lowest-friction tool for UI changes. Without any code, administrators can:
- Hide/show fields or sections based on component context
- Set default values for fields
- Mark fields required or read-only
- Override prompt table labels (Financials PUM 56+)
- Track which page a field change occurred on (new in recent releases)

PFC rules are stored in configuration tables and applied at runtime, making them upgrade-safe.

### Decision Framework
Elire recommends this sequence when adding functionality:
1. **PFC** — if the need is purely a UI configuration (hide, default, required)
2. **Event Mapping** — if custom logic needs to execute at a component event
3. **Drop Zone** — if new UI elements need to appear within a delivered page
4. **Customization** — only when the above cannot satisfy the requirement

## Related Concepts
- [[PageAndFieldConfigurator]] — Deep dive into PFC capabilities and roadmap
- [[ReducingCostsComplexity]] — Complementary session covering same tools from a cost/complexity lens
- [[PeopleSoftOptimization]] — Elire's broader optimization methodology that frames low-code tool adoption
- [[IntegratingAIWithPeopleSoft]] — AI integration as an extension of the low-code toolkit

## Source Excerpts
> "The goal is to make PeopleSoft changes that survive upgrades — Event Mapping and Drop Zones let you extend the application without ever touching a delivered object."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-051938_LowCode_NoDev_Upload_57.pdf
