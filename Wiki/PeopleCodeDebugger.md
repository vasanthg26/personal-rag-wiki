---
title: PeopleCode Debugger
created: 2026-05-03
updated: 2026-05-03
source: pt859tpcd-b062021.pdf
tags: [peoplecode, debugging, application-designer, development-tools]
---

# PeopleCode Debugger

## Summary
The PeopleCode Debugger is integrated into PeopleSoft Application Designer. It supports breakpoints, step-through execution, variable inspection (including object expansion), and a call stack view. It can debug both online components (via three-tier mode) and batch programs like Application Engine (via two-tier mode).

## Key Points
- Access via **Debug > PeopleCode Debugger Mode** in Application Designer
- For PIA (browser-based) debugging: run Application Designer in **three-tier mode**, logged in with the same user ID as the browser session
- For Application Engine / Component Interface debugging: use **two-tier mode** (direct database connection)
- Hover over any variable in the editor to see its current value in a pop-up bubble
- Breakpoints from previous sessions are restored automatically when reopening the debugger
- Do NOT use the debugger with the `SwitchUser` function — only the first user's session is debuggable

## Details

### Debugger Windows
The debugger provides several inspection panes:
- **Local Variables** — shows all local variables and their current values
- **Global Variables** — shows global-scope variables
- **Component Variables** — shows component-scoped variables
- **Call Stack** — shows the current execution stack
- **Parameter** — shows parameter values passed to the current function

PeopleCode objects can be **expanded** in the inspection windows to view their component properties and sub-objects.

### Starting a Debugging Session
1. Decide whether to run Application Designer in two-tier or three-tier mode:
   - **Two-tier** (direct DB): use for Application Engine or Component Interface PeopleCode
   - **Three-tier** (via app server): use for PIA (browser) components — must be logged into both PIA and Application Designer with the same user ID
2. In Application Designer, go to **Debug > PeopleCode Debugger Mode**
3. The Local Variables and Call Stack panes open; any previously set breakpoints are restored
4. Open the PeopleCode program you want to debug and set breakpoints by clicking the left margin

### Setting Breakpoints
Click the left margin next to a line in the PeopleCode Editor to set or remove a breakpoint. Breakpoints are saved between sessions within Application Designer (but not across restarts if the code has changed significantly).

### Stepping Through Code
Standard debugger controls:
- **Step Into** — executes one statement; steps into function/method calls
- **Step Over** — executes one statement; skips over function/method calls
- **Step Out** — runs to the end of the current function and stops at the caller
- **Run** — continues execution until the next breakpoint

### Tracing (Alternative to Interactive Debugging)
For situations where the debugger cannot be attached (e.g., production-like environments), PeopleCode supports programmatic tracing:
- `SetTracePC` — enables/disables PeopleCode execution tracing to a log file
- `SetTraceSQL` — enables/disables SQL tracing
- `WriteToLog` — writes a message to the application server log at a specified fence level
- The **Log Fence** (`%ApplicationLogFence`) controls the minimum severity level that gets written to the log

Tracing can also be enabled on the web server or application server through configuration settings.

### Known Limitation
Do not use the PeopleCode debugger with the `SwitchUser` function. After the user switch, breakpoints and logging are no longer active for the new user.

## Related Concepts
- [[PeopleCode]]
- [[PeopleCodeEvents]]
- [[ComponentProcessor]]
- [[PeopleTools859]]

## Source Excerpts
> "The PeopleCode debugger is an integrated part of Application Designer. The interface to the debugger has a visual indicator of breakpoints, an arrow indicating the current line, and the ability to step through code."

> "If you are debugging an application in PeopleSoft Pure Internet Architecture (PIA), run Application Designer in three-tier mode, through the application server. You must be logged on to PIA and to Application Designer using the same user ID."

> "Do not try to use the PeopleCode debugger with the SwitchUser function. Only the first user is logged into the PeopleCode debugger."

## Log
- 2026-05-03: Page created from pt859tpcd-b062021.pdf (PeopleTools 8.59: PeopleCode Developer's Guide)
