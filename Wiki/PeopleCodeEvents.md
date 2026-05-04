---
title: PeopleCode Events
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf
tags: [peoplecode, events, component-processor, event-flow]
---

# PeopleCode Events

## Summary
PeopleCode events are the named trigger points within the Component Processor lifecycle at which PeopleCode programs execute. Every PeopleCode program is attached to both a definition (record, component, page, etc.) and a specific event. Understanding which event to use for a given task is fundamental to PeopleCode development.

## Key Points
- Every PeopleCode program has exactly one event; events fire in a defined order
- Record field events are the most common attachment point
- Save events (SavePreChange, SavePostChange) are the only place where database-modifying SQLExec calls are safe
- SearchInit and SearchSave control the search dialog behavior
- Application Class PeopleCode has only one event: `OnExecute`

## Details

### Core Component Processor Events (in execution order)

#### Search Events
- **SearchInit** — fires before the search page is displayed; use to set defaults or restrict the search
- **SearchSave** — fires when the user clicks Look Up; use to validate or modify search criteria

#### Component Build Events
- **RowSelect** — fires for each row fetched from the database during component build; use to filter rows from the buffer (return False to exclude a row)
- **FieldDefault** — fires on blank fields during default processing; use to set computed defaults
- **FieldFormula** — fires after defaults are set; historically used for derived/calculated fields (now largely replaced by Application Classes)

#### Field-Level Events
- **FieldEdit** — fires after the user leaves a field and standard edits pass; use for custom field-level validation (throw errors/warnings here)
- **FieldChange** — fires after FieldEdit passes; use to respond to a field value change (update other fields, recalculate totals, etc.)

#### Row Events
- **RowInsert** — fires when a new row is inserted into a scroll area; use to initialize new row data
- **RowDelete** — fires when a row is deleted; use to validate or prevent deletion

#### Save Events (fire in this order)
- **SaveEdit** — fires on all non-deleted rows before the save; use for cross-field or cross-row validation
- **SavePreChange** — fires just before database updates; safe place for direct SQL (UPDATE/INSERT/DELETE via SQLExec); fires on deleted rows too
- **Workflow** — fires after SavePreChange; triggers workflow events
- **SavePostChange** — fires after the database commit; use for post-save logic (e.g., sending notifications)

#### Page Events
- **PreBuild** — fires before the component is built; use to control component-level defaults
- **PostBuild** — fires after the component is built and before display
- **Activate** — fires each time a page within the component is activated/displayed
- **PrePopup** — fires before a pop-up menu is displayed

### Where PeopleCode Can Be Attached
- **Record Field** — the most granular and most common attachment; code runs when the event fires for that specific field on that record
- **Component Record Field** — overrides or supplements the record field PeopleCode for a specific component
- **Component Record** — fires for all fields on a record within the component
- **Component** — fires at the component level (PreBuild, PostBuild, SaveEdit, SavePreChange, SavePostChange, Workflow)
- **Page** — fires Activate for each page in the component
- **Application Class** — single `OnExecute` event; runs when the class is instantiated and called

### Event Restrictions on SQLExec
`SQLExec` UPDATE, INSERT, and DELETE statements may only be issued in:
- `SavePreChange`
- `Workflow`
- `SavePostChange`
- `FieldChange`

If a SQLExec assumes prior component saves have been committed, it must be placed in `SavePostChange` (the only event that fires after the SQL Commit).

### Events Outside the Component Processor
Some PeopleCode runs outside the standard component flow:
- **Application Engine** — batch programs; no component processor
- **Component Interface** — programmatic access to components from external systems
- **Application Messages** — integration broker subscriptions
- **iScripts** — internet scripts that generate HTTP responses

## Related Concepts
- [[ComponentProcessor]]
- [[PeopleCode]]
- [[BuiltInFunctions]]
- [[PeopleTools859]]

## Source Excerpts
> "All PeopleCode programs are associated with a definition and an event. The events run in a particular order from the Component Processor."

> "SaveEdit does not fire for deleted rows, but SavePreChange, Workflow, and SavePostChange do."

> "SQLExec statements that result in a database update (specifically, UPDATE, INSERT, and DELETE) can only be issued in the following events: SavePreChange, WorkFlow, SavePostChange, FieldChange."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf (PeopleTools 8.59: PeopleCode Developer's Guide)
