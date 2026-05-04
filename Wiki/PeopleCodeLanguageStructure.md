---
title: PeopleCode Language Structure
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf
tags: [peoplecode, syntax, data-types, variables, functions]
---

# PeopleCode Language Structure

## Summary
PeopleCode has a block-structured syntax similar to Visual Basic, with typed variables, conditional and loop constructs, and both built-in and user-defined functions. Variables are prefixed with `&`, system variables with `%`. Declaration scope (Global, Component, Local) determines a variable's lifetime.

## Key Points
- Variables are prefixed `&`; system variables are prefixed `%`
- Three declaration scopes: **Global** (full session), **Component** (active component), **Local** (current program/function)
- Conventional data types: `any`, `boolean`, `date`, `datetime`, `float`, `integer`, `number`, `string`, `time`
- Object data types instantiate PeopleTools classes (e.g., `Rowset`, `Record`, `ApiObject`)
- Use `Number` for money/decimals; use `Integer` only for counters; avoid `Float` unless tuning for performance

## Details

### Data Types
PeopleCode supports both conventional and object data types:

**Conventional:**
- `any` — indeterminate type; PeopleTools picks the type from context. Undeclared locals default to `any`.
- `boolean` — true/false
- `date`, `datetime`, `time` — temporal types
- `integer` — 32-bit signed integer (-2,147,483,648 to 2,147,483,647); use for row counts and loop counters
- `float` — binary floating-point (double precision); NOT suitable for monetary calculations due to precision loss
- `number` — floating decimal, up to 34 digits with up to 32 right of the decimal; the correct choice for money
- `string` — character data

**Object data types** are used to instantiate objects from PeopleTools API classes (e.g., `Rowset`, `Record`, `SQL`, `File`).

### Variables
All user-defined variable names begin with `&`. They may be 1–1000 characters long, using letters, digits, and `#`, `@`, `$`, `_`.

**Scopes:**
- `Global` — survives for the entire session, accessible across components. Must be declared in every program that uses it. Use sparingly.
- `Component` — lives as long as the current component is active. Persists across `TransferPage`, `DoModal`, etc., but NOT across `Transfer`.
- `Local` — default scope. Lives for the duration of the current program or function.

Example declarations:
```
Local Number &AGE;
Global String &OPER_NICKNAME;
Component Rowset &MY_ROWSET;
Local Boolean &Compare = True;
Component PTFP_FEED:FeedFactory &cFeedFactory;
```

### Control Flow
- **If / Else / End-If** — standard conditional
- **Evaluate / When / End-Evaluate** — switch-style branching
- **For / End-For** — counted loop
- **While / End-While** — pre-condition loop; exits when condition is False
- **Repeat / Until** — post-condition loop; executes once before evaluating condition
- **Break** — exits the innermost loop

### Functions
Four types of functions exist in PeopleCode:
1. **Built-in** — standard library; no declaration needed (e.g., `SQLExec`, `GetRowset`, `Split`)
2. **Internal** — defined with `Function...End-function` inside the same program
3. **External PeopleCode** — defined in another record (typically a `FUNCLIB_` record, `FieldFormula` event); must be declared with `Declare Function`
4. **External non-PeopleCode** — C-callable DLL functions; declared with `Declare Function...Library`

By convention, reusable function libraries are stored in records whose names begin with `FUNCLIB_`, attached to the `FieldFormula` event.

Parameters are always passed **by reference** to internal and external PeopleCode functions. Built-in function parameters may be by value or by reference depending on the specific function.

If a user-defined function shares a name with a built-in function, the user-defined function wins — a compile warning is issued.

### Expressions
Expressions evaluate to PeopleCode data type values. They can include:
- Numeric, string, and boolean constants
- Variables and system variables (`%OperatorId`, `%Date`, etc.)
- Record field references (e.g., `EMPL_DATA.EMPLID`)
- Definition name references (e.g., `Record.EMPL_DATA`, `Page.EMP_PAGE`)
- Metastrings/meta-SQL (e.g., `%CurrentDateIn`, `%DateIn(...)`)
- Function calls
- Object method calls via dot notation

## Related Concepts
- [[PeopleCode]]
- [[ComponentProcessor]]
- [[BuiltInFunctions]]
- [[ApplicationClasses]]

## Source Excerpts
> "In its fundamentals, PeopleCode syntax resembles other programming languages. Some aspects of the PeopleCode language, however, are specifically related to the PeopleTools environment."

> "The Float type is a number represented using the machine floating binary point (double precision) representation. This floating binary point representation is not appropriate for exact calculations involving decimal fractions; in particular, calculations involving money."

> "Parameters are always passed to internal and external PeopleCode functions by reference."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf (PeopleTools 8.59: PeopleCode Developer's Guide)
