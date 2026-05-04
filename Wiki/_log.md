# Knowledge Base Log

_This file tracks everything that has been ingested and learned._

---

## 2026-05-03 — Ingested pt859tpcd-b062021.pdf, pt859tpcl-b062021_lang.pdf, pt859tpcr-b062021.pdf

- Created pages: [[PeopleTools859]], [[PeopleCode]], [[PeopleCodeLanguageStructure]], [[ComponentProcessor]], [[PeopleCodeEvents]], [[BuiltInFunctions]], [[ApplicationClasses]], [[PeopleCodeDebugger]]
- Updated pages: [[_index.md]] (populated from empty)
- Key insights:
  - All three PDFs are Oracle PeopleSoft PeopleTools 8.59 documentation (July 2021)
  - PeopleCode is a proprietary, event-driven, object-oriented language tightly coupled with the Component Processor
  - The Component Processor manages the full component lifecycle; PeopleCode fires at named event points (FieldChange, SavePreChange, etc.)
  - SQLExec can only return one row; use CreateSQL+Fetch for multi-row SELECT
  - Application Classes (OOP) are the modern alternative to FUNCLIB_ function libraries
  - The API Reference (3064 pages) documents all PeopleTools-delivered classes
  - Debugger requires Application Designer in three-tier mode for PIA debugging; two-tier for batch/AE
