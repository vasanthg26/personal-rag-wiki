---
title: Component Processor
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf
tags: [peoplecode, component-processor, event-flow, peopletools]
---

# Component Processor

## Summary
The Component Processor is the PeopleSoft runtime engine that manages the lifecycle of a component (a set of related pages). It controls how data is loaded from the database, how pages are displayed, and when PeopleCode events fire in response to user actions. All PeopleCode execution is triggered by the Component Processor.

## Key Points
- Manages the full lifecycle: search → data retrieval → component build → page display → user interactions → save
- Fires PeopleCode events at specific points in the lifecycle (FieldDefault, FieldChange, SavePreChange, etc.)
- Components behave differently in **deferred mode** (trips to the server are batched)
- The Component Buffer holds all in-memory data for the currently active component

## Details

### Lifecycle Overview
When a user selects a component from a PeopleSoft menu, the Component Processor:
1. **Search processing** — obtains and saves search key values
2. **Data retrieval** — fetches required data from the database server
3. **Component build** — creates in-memory buffers for the component data
4. **Additional processing** — performs default processing and FieldFormula events
5. **Page display** — renders the component and waits for user action

After display, the Component Processor reacts to user actions:

| User Action | What Happens |
|---|---|
| Field modification | Standard edits run; FieldChange PeopleCode fires if edits pass |
| Row insert | RowInsert PeopleCode fires; new row added to buffer |
| Row delete | Row flagged as deleted; RowDelete PeopleCode fires |
| Prompt click | SearchInit fires (if configured); search dialog shown |
| Push button | FieldChange or custom PeopleCode fires |
| Save | Validation runs; SavePreChange → Workflow → SavePostChange; SQL Commit |

### Default Processing
Default processing fills blank fields with their defined default values:
1. Component Processor checks every field in every row
2. If a field is blank (NULL for strings, 0 for numbers), the system applies the value from record field properties
3. If no record field default exists, `FieldDefault` PeopleCode fires
4. If any field changed after default processing, the cycle may repeat
5. After defaults settle, `FieldFormula` fires on all fields in all rows

**Important**: Do not use `Error` or `Warning` statements inside `FieldDefault` PeopleCode — this causes a runtime error.

In PeopleSoft Pure Internet Architecture (PIA), default processing and FieldFormula only run when another event causes a trip to the server (e.g., if a user changes a field but nothing triggers a server trip, defaults don't run until the next server trip).

### Save Processing
Save processing is the most critical sequence:
1. `SaveEdit` — validation; fires on all rows except deleted rows
2. `SavePreChange` — last chance to modify data before the database update; UPDATE/INSERT/DELETE SQLExec statements are allowed here
3. `Workflow` — workflow-related logic
4. `SavePostChange` — fires after the database is updated; use for post-commit logic
5. SQL Commit — finalizes all changes

Note: `SaveEdit` does NOT fire for deleted rows, but `SavePreChange`, `Workflow`, and `SavePostChange` do.

### Deferred Processing Mode
In deferred mode, field-level events (FieldEdit, FieldChange) do not cause a round-trip to the server immediately. They are batched and processed when the user moves to a different page or initiates a save. This improves performance over the internet but changes the event firing sequence.

### Component Buffer
The Component Buffer is the in-memory data store for the active component. It is organized as a hierarchy of rowsets. PeopleCode can read and write fields in the buffer directly using record field references. The buffer is populated during component build and written back to the database during save processing.

## Related Concepts
- [[PeopleCode]]
- [[PeopleCodeEvents]]
- [[PeopleCodeLanguageStructure]]
- [[ApplicationClasses]]

## Source Excerpts
> "The Component Processor flow of execution begins when a user selects a component from a PeopleSoft menu."

> "SaveEdit does not fire for deleted rows, but SavePreChange, Workflow, and SavePostChange do."

> "In PeopleSoft Pure Internet Architecture, if a user changes a field, but there is nothing to cause a trip to the server on that field, default processing and FieldFormula PeopleCode do not run."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf (PeopleTools 8.59: PeopleCode Developer's Guide)
