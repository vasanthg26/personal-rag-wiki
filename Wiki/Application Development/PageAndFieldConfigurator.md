---
title: Page & Field Configurator (PFC)
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-052585_PFC_Upload_59.pdf
tags: [application-development, pfc, peopletools, peoplesoft, blueprint4d, oracle]
---

# Page & Field Configurator (PFC)

## Summary
Presented by Joe Willever of Oracle at Blueprint 4D 2026, this session provides a deep dive into Page & Field Configurator — Oracle's primary tool for making UI and field-behavior changes in PeopleSoft without code. The session covers current capabilities, recent enhancements, and the 2026 roadmap, including prompt table overrides, dropdown control, and administrative simplifications introduced in recent PUM images and PeopleTools 8.62/8.63.

## Key Points
- PFC allows hide/show, default values, required, read-only, change tracking, and data masking — all without App Designer
- Prompt table overrides are now available: Financials PUM 56 delivered them; HCM PUM 55 is planned
- PeopleTools 8.63 adds dropdown value control — restrict which values appear in a prompt lookup
- Event Mapping for PFC rules is now auto-created on Save — no more manual Map to Portal Registry step
- The `%CREF` system variable provides the component reference context within PFC rules
- Change Tracking now records which page a change occurred on, not just the field and value
- Roadmap: clickable links on read-only pages, hidden field whitespace reclamation

## Details
### Core Capabilities
PFC rules are configured through the PFC administration component and stored in delivered database tables. No App Designer, no PeopleCode. Rules are applied at component runtime.

| Capability | What It Does |
|-----------|--------------|
| Hide/Show | Remove or expose fields, sections, or grid columns based on criteria |
| Default Value | Pre-populate a field on page load |
| Required | Add a save-time validation for a field |
| Read-Only | Prevent editing of a field |
| Change Tracking | Log every change to a field with user, timestamp, and page |
| Data Masking | Obscure field display for specified roles (e.g., SSN → XXX-XX-1234) |
| Prompt Override | Change the prompt table for a field (PUM 56 Financials; HCM PUM 55 planned) |

### Recent Enhancements
**Prompt Table Overrides (Financials PUM 56)**
Administrators can now redirect a field's prompt (lookup) to a different prompt table or view without code. This replaces a common customization pattern where organizations needed to restrict or expand the available values for a lookup field.

**Auto-Created Event Mapping**
Previously, after configuring a PFC rule, administrators had to manually navigate to Portal Registry and map the related content service to the component. As of a recent release, PFC auto-creates the Event Mapping on Save. The manual step is eliminated.

**`%CREF` System Variable**
PFC rules can now reference `%CREF` to get the component reference (content reference name) at runtime, enabling rules that apply only when a component is accessed via a specific navigation path.

**Change Tracking Page Attribution**
The change tracking log now records which page within a component the change occurred on. For complex components with multiple pages, this makes the audit trail significantly more useful.

### PeopleTools 8.63 Additions
**Dropdown Value Control**
Administrators can restrict which values appear in a prompt lookup dropdown — without modifying the underlying prompt table or view. Useful for organizations that want to limit choices to a subset of valid values for a specific business context.

### 2026 Roadmap
- **Clickable links on read-only pages**: Fields configured as read-only will still support clickable hyperlinks (currently suppressed when a field is made read-only via PFC)
- **Hidden field whitespace reclamation**: When a field is hidden via PFC, the whitespace it occupied will be collapsed, improving page layout aesthetics

## Related Concepts
- [[LowCodeNoDevelopment]] — PFC's place in the broader low-code toolkit and decision framework
- [[ReducingCostsComplexity]] — Workstream Tech's practical guide to PFC and peer tools
- [[PeopleSoftOptimization]] — Elire's methodology for replacing customizations with PFC
- [[PeopleToolsRoadmap2026]] — PeopleTools platform roadmap that PFC enhancements ship with

## Source Excerpts
> "The goal with PFC is to give administrators — not developers — the power to configure field behavior. Every capability we add to PFC is one fewer customization your team needs to write and maintain."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-052585_PFC_Upload_59.pdf
