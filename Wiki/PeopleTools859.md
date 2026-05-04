---
title: PeopleTools 8.59
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf, pt859tpcl-b062021_lang.pdf, pt859tpcr-b062021.pdf
tags: [peopletools, platform, peoplsoft, oracle, version]
---

# PeopleTools 8.59

## Summary
PeopleTools 8.59 is an Oracle PeopleSoft platform release from July 2021. It provides the development and runtime infrastructure for all PeopleSoft applications — including Application Designer, the PeopleCode language, the Component Processor, the PeopleSoft Pure Internet Architecture (PIA), Application Engine, integration broker, and more.

## Key Points
- Released July 2021 by Oracle Corporation
- The development IDE is **Application Designer** (Windows-only thick client)
- The runtime web UI is **PeopleSoft Pure Internet Architecture (PIA)** — browser-based, no client install needed
- PeopleCode documentation for 8.59 spans three books: Developer's Guide, Language Reference, API Reference
- The **PeopleTools Elasticsearch Home Page** is the search platform integration point

## Details

### Platform Components
PeopleTools provides the following layers:

**Development Tools:**
- **Application Designer** — IDE for creating/modifying records, pages, components, PeopleCode, Application Engine programs, integration definitions, and more
- **PeopleCode Editor** — embedded in Application Designer; supports syntax highlighting, auto-complete, drag-and-drop code generation, and validation
- **PeopleCode Debugger** — integrated debugger within Application Designer

**Runtime Architecture:**
- **PeopleSoft Pure Internet Architecture (PIA)** — the browser-based front end; components render as web pages on a web server that communicates with the application server
- **Application Server** — middleware tier (Tuxedo-based) that handles business logic and database access
- **Database** — Oracle, MS SQL Server, DB2, or other supported RDBMS

**Batch Processing:**
- **Application Engine** — PeopleSoft's batch processing framework; AE programs contain steps with PeopleCode or SQL actions

**Integration:**
- **Integration Broker** — message-based middleware for connecting PeopleSoft to external systems
- **Component Interfaces** — programmatic access to PeopleSoft components from external code

### PeopleCode Documentation in 8.59
Three documents cover the PeopleCode language:
1. **PeopleTools 8.59: PeopleCode Developer's Guide** (336 pages) — conceptual guide, component processor, events, debugging, performance tips
2. **PeopleTools 8.59: PeopleCode Language Reference** (914 pages) — all built-in functions, meta-SQL, system variables, meta-HTML, language constructs
3. **PeopleTools 8.59: PeopleCode API Reference** (3064 pages) — all PeopleTools-delivered application classes with methods, properties, and examples

### Key 8.59 Features (from documentation context)
- Fluid UI support with `BannerTile` class and related APIs
- Elasticsearch integration via `SetFacetNamesToRemove` and related functions
- `SecureRandomGen` function for cryptographically secure random number generation
- `ShareAttachment` / `UnshareAttachment` for attachment management
- `SetMDAJAXTrf`, `SetMDGuided`, `SetMDListPopup`, `SetMDListSlideout` for guided activity configuration

### Help and Support Resources
- Oracle Help Center — hosted online help (English only; updated regularly)
- My Oracle Support — patches, maintenance packs
- PeopleSoft Online Help — can be hosted or installed locally for on-premise environments
- PeopleTools 8.59 Home Page and Elasticsearch Home Page (linked from documentation)

## Related Concepts
- [[PeopleCode]]
- [[ComponentProcessor]]
- [[PeopleCodeDebugger]]
- [[ApplicationClasses]]
- [[BuiltInFunctions]]

## Source Excerpts
> "PeopleTools 8.59: PeopleCode Developer's Guide — This document provides conceptual information on the PeopleCode language, how PeopleCode interacts with the component buffer, how to develop PeopleCode programs, and a number of other specialized topics."

> "PeopleTools: PeopleCode Language Reference — This document contains information about PeopleCode built-in functions, meta-SQL, system variables, and meta-HTML."

> "PeopleTools: PeopleCode API Reference — This document contains information about certain application classes delivered with Oracle's PeopleTools, as well as specifics about each class's methods and properties."

## Log
- 2026-05-03: Page created from all three PeopleTools 8.59 PeopleCode PDFs
