---
title: PeopleCode Built-In Functions
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcl-b062021_lang.pdf
tags: [peoplecode, built-in-functions, sql, language-reference]
---

# PeopleCode Built-In Functions

## Summary
PeopleCode provides hundreds of built-in functions covering SQL execution, scroll/rowset manipulation, string processing, date/time math, file attachments, messaging, and more. They are the standard library of the language — callable without any declaration or object instantiation. The Language Reference is the authoritative catalog.

## Key Points
- Built-in functions are called directly without declaring them; they are not methods (no object required)
- `SQLExec` is the primary function for direct SQL execution; it can only SELECT a single row
- `ScrollSelect` / `ScrollSelectNew` load rows into a component scroll area from a SQL query
- `SortScroll` is deprecated — use the `Sort` method on a Rowset object instead
- `Split` converts a delimited string into an array

## Details

### SQL Functions

#### SQLExec
```
SQLExec({sqlcmd | SQL.sqlname}, [bindexprs [, outputvars]])
```
Executes a SQL command directly against the database, bypassing the Component Processor.

Key limitations:
- **SELECT**: only fetches the **first row**; subsequent rows are silently discarded. Use `CreateSQL`/`GetSQL` + `Fetch` for multi-row selects.
- **UPDATE/INSERT/DELETE**: only allowed in `SavePreChange`, `Workflow`, `SavePostChange`, and `FieldChange` events.
- Opens a **new cursor** every time it executes — can be expensive in loops.
- PeopleSoft record name in the SELECT must be **uppercase**.

Best practice: if you need only one row, `SQLExec` is faster than `CreateSQL` because only one row is fetched. For multiple rows, use `CreateSQL` + `Fetch`.

#### CreateSQL / GetSQL
Used for multi-row SQL operations. Returns a SQL object; use the `Fetch` method in a loop to process rows.

### Scroll / Rowset Functions

#### ScrollSelect
```
ScrollSelect(level, scrollpath, record, wherestring [, bindvars])
```
Populates a scroll area in the component buffer from a SQL SELECT. Works at component levels 1–3.

#### ScrollSelectNew
Similar to `ScrollSelect` but does not flush existing rows first.

#### ScrollFlush
Empties a scroll area before repopulating.

#### SortScroll (deprecated)
```
SortScroll(level, scrollpath, sort_fields)
```
Sorts rows in a scroll area. **Deprecated** — use the `Sort` method on a `Rowset` object instead.

### Array Functions
- `CreateArray` — creates a new array
- `CreateArrayRept` — creates an array pre-populated with repeated values
- `Split(string, separator)` — splits a delimited string into an array of strings. If separator is `""`, splits into individual characters. If separator is omitted, splits on spaces.

### String Functions
Common string manipulation functions include `RTrim`, `LTrim`, `Len`, `Substring`, `Upper`, `Lower`, `Value`, `String`, `Rept`, `Find`, `Replace`.

### Date/Time Functions
- `Date`, `Date3` — construct a Date from components
- `DateValue`, `DateTimeValue` — parse string to date/datetime
- `Today`, `%Date`, `%DateTime` — system date/time
- `FormatDateTime` — format a datetime as a string
- `DateDiff`, `AddToDate` — date arithmetic

### Math Functions
- `Abs`, `Sign`, `Sqrt`, `Round`, `Truncate`
- `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`
- `SinglePaymentPV` — financial: future value of a single monetary unit after n periods

### Messaging / Communication
- `SendMail` — sends an email from PeopleCode
- `WriteToLog` — writes to the application server log (respects `%ApplicationLogFence`)

### Attachment Functions
- `AddAttachment`, `GetAttachment`, `PutAttachment`, `DeleteAttachment`, `ViewAttachment`
- `ShareAttachment`, `UnshareAttachment`, `CleanAttachments`, `CopyAttachments`

### Application Engine
- `CallAppEngine` — invokes an Application Engine program synchronously from PeopleCode
- `CommitWork` — issues a database commit

### Functional Categories (selected)
The Language Reference organizes functions by category including:
- Analytic Calculation Engine, Application Classes, Application Engine
- Arrays, Attachments, Bulk operations, Business Interlinks
- Character Processing, Charting, Component Interfaces
- Database, Date/Time, File, HTML, Image
- Math, Messaging, Rowset, SQL, String, Tree, URL, Workflow

## Related Concepts
- [[PeopleCode]]
- [[PeopleCodeEvents]]
- [[PeopleCodeLanguageStructure]]
- [[ApplicationClasses]]

## Source Excerpts
> "SQLExec can only Select a single row of data. If your SQL statement retrieves more than one row of data, SQLExec sends only the first row to its output variables. Any subsequent rows are discarded."

> "SortScroll... This function remains for backward compatibility only. Use the Sort rowset method instead."

> "Split does not split an array. If separator is omitted, a blank is used. If separator is a null string (''), the string is split into single characters."

## Log
- 2026-05-03: Page created from pt859tpcl-b062021_lang.pdf (PeopleTools 8.59: PeopleCode Language Reference)
