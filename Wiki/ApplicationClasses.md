---
title: Application Classes and Packages
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf, pt859tpcr-b062021.pdf
tags: [peoplecode, application-classes, oop, packages, api-reference]
---

# Application Classes and Packages

## Summary
Application Classes bring object-oriented programming to PeopleCode. They are organized into Application Packages (hierarchies of packages and subpackages, with classes at the leaves). The API Reference documents the PeopleTools-delivered classes. Developers can also create their own custom application classes as a cleaner alternative to FUNCLIB_ function libraries.

## Key Points
- Application Packages can have up to **two levels of subpackages** below the primary package
- Class names must be unique within a package/subpackage; the **fully qualified name** (e.g., `PT_FRUIT:Recipes:Raw`) is always unique
- Application Class PeopleCode has a single event: `OnExecute`
- Use `import` statements to reference classes from other packages; the `create` keyword instantiates them
- `%This` refers to the current object inside a class (like `this` in Java)

## Details

### Application Package Structure
An Application Package definition is a tree with:
- **Primary package** (top-level) — e.g., `PT_FRUIT`
- **Subpackages** — up to two levels deep (e.g., `PT_FRUIT:Recipes`, `PT_FRUIT:Recipes:Raw`)
- **Classes** — leaves of the tree; contain the actual PeopleCode

Naming rules: names must start with an alphabetic character and contain only alphanumerics and underscores. Two classes can share the same short name as long as their fully qualified paths differ.

### Creating Application Packages
In Application Designer: **File > New > Application Package** to create a new package. To add subpackages or classes: open the package, right-click, and select **Insert Package** or **Insert App Class**.

Operations available in the Application Package Editor:
- **Insert App Class** / **Insert Package** — add nodes
- **Delete** — removes a node (not permanent until saved; recoverable by reinserting before save)
- **Rename** — renames a class or subpackage; all referencing PeopleCode is updated on save
- **View PeopleCode** — opens the PeopleCode editor for a class
- **Find Definition References** — searches the codebase for usages

### The OnExecute Event
Application class PeopleCode is attached to a single event: `OnExecute`. Unlike Component Processor events, `OnExecute` is not part of any automatic event flow — it runs when the class is instantiated and its methods/properties are called.

### Referencing and Instantiating Classes
```peoplecode
import PT_FRUIT:Recipes:SmoothieRecipe;

Local PT_FRUIT:Recipes:SmoothieRecipe &mySmoothie;
&mySmoothie = create PT_FRUIT:Recipes:SmoothieRecipe();
```

The `%This` system variable refers to the current class instance inside its own PeopleCode (equivalent to `this` in Java/C++).

### PeopleTools-Delivered API Classes
The API Reference documents all classes delivered with PeopleTools. Major class families include:
- **Array** — dynamic arrays with Push, Pop, Sort, Find, Subarray, etc.
- **Rowset / Row / Record / Field** — component buffer manipulation
- **SQL** — CreateSQL, GetSQL, Fetch for multi-row SQL
- **File** — file I/O operations
- **MCFOutboundEmail / MCFMailStore** — email integration
- **Chart, OrgChart, GanttChart** — UI charting objects
- **BannerTile** — Fluid UI tile management
- **ClassInfo / MethodInfo / PropertyInfo** — reflection/introspection

### Application Classes vs. FUNCLIB Libraries
Application Classes are the preferred modern approach over `FUNCLIB_` record-based function libraries because:
- They provide true encapsulation (data + methods together)
- They support constructors, properties, and inheritance
- They are easier to discover and navigate in Application Designer
- Code reuse is cleaner with `import` rather than `Declare Function`

## Related Concepts
- [[PeopleCode]]
- [[PeopleCodeLanguageStructure]]
- [[BuiltInFunctions]]
- [[ComponentProcessor]]

## Source Excerpts
> "Application classes can provide an alternative, and sometimes cleaner, mechanism for separating functionality than the functions stored in function libraries."

> "You cannot create a structure for which more than two levels of subpackages are defined below the primary package."

> "Only one event is defined for an application class, OnExecute. This is not an event in the Component Processor flow. The application class runs when called."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf and pt859tpcr-b062021.pdf (Developer's Guide + API Reference)
