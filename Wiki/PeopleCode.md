---
title: PeopleCode
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf
tags: [peoplecode, peoplsoft, programming-language, peopletools]
---

# PeopleCode

## Summary
PeopleCode is Oracle PeopleSoft's proprietary scripting language used to define business logic within PeopleSoft applications. It is tightly coupled with the PeopleTools platform and executes within the Component Processor framework. It resembles languages like Java and Visual Basic in syntax but has many constructs unique to the PeopleSoft environment.

## Key Points
- Proprietary language bundled with PeopleTools; runs inside PeopleSoft applications
- Object-oriented with classes, methods, and properties — similar to Java in dot-notation style
- All PeopleCode is associated with a **definition** (record, page, component, etc.) and an **event** (FieldChange, SavePreChange, etc.)
- The three main documentation sources: Developer's Guide, Language Reference, API Reference

## Details
PeopleCode is the programming backbone of every PeopleSoft application. Developers write PeopleCode programs that are stored as part of PeopleSoft metadata (not as standalone files), attached to record fields, components, pages, application classes, and other definitions.

### What Makes PeopleCode Unique
- **Definition Name References**: You refer to PeopleSoft definitions (records, pages, menus) by name — not by hard-coded string literals. This keeps the code maintainable and refactorable within Application Designer.
- **Metastrings (Meta-SQL)**: Special SQL expressions embedded in string literals that expand to platform-appropriate SQL at runtime (e.g., `%DateIn`, `%CurrentDateIn`).
- **Component Buffer Integration**: PeopleCode interacts directly with in-memory component data (the component buffer), reading and writing field values on active pages.
- **Event-Driven Execution**: Code does not run independently — it fires in response to events triggered by the Component Processor (e.g., when a user changes a field, saves a page, or inserts a row).

### Documentation Structure
PeopleSoft splits PeopleCode documentation across three guides:
1. **PeopleCode Developer's Guide** — Conceptual guide: language structure, component processor, debugging, performance.
2. **PeopleCode Language Reference** — Built-in functions, meta-SQL, system variables, meta-HTML.
3. **PeopleCode API Reference** — Application classes delivered with PeopleTools: methods, properties, and usage.

### Where PeopleCode Lives
PeopleCode programs are attached to:
- **Record Field events** — most common; fires for a specific field on a specific record
- **Component events** — fires for the component as a whole
- **Page events** — fires for page-level actions
- **Application Classes** — object-oriented class definitions with a single `OnExecute` event
- **Application Engine steps** — batch program steps

## Related Concepts
- [[ComponentProcessor]]
- [[PeopleCodeEvents]]
- [[PeopleCodeLanguageStructure]]
- [[ApplicationClasses]]
- [[BuiltInFunctions]]
- [[PeopleTools859]]

## Source Excerpts
> "PeopleCode is the proprietary language used by PeopleSoft applications... PeopleCode resembles other programming languages. However, many aspects are unique to the language and the PeopleTools environment."

> "All PeopleCode is associated with a definition as well as an event."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf (PeopleTools 8.59: PeopleCode Developer's Guide)
