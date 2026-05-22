---
title: PeopleSoft Dashboards — Evolution and Design Patterns
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026-Dashboards-P052425_28.pdf
tags: [other, dashboards, fluid, embedded-insights, landing-page, blueprint4d, mipro]
---

# PeopleSoft Dashboards — Evolution and Design Patterns

## Summary
Presented by Bennett Walker (MIPRO) at Blueprint 4D 2026, this session covers the evolution of PeopleSoft dashboards from Classic tile-based pages through Fluid WorkCenter sections to the current Dashboards capability. The key design shift: data is pushed to users rather than requiring users to navigate to data, and action buttons take precedence to enable transaction completion without leaving the dashboard context.

## Key Points
- Evolution: Classic tile-based → Fluid WorkCenter sections → Dashboards (push data to users)
- Core design principle: data comes to the user, not the other way around
- Actions take precedence: dashboards surface the most likely next action, reducing navigation clicks
- Reduced clicks: measured reduction in the number of clicks required to complete common transactions
- Flow: dashboard surfaces exception → user takes action → transaction completes → user returns to dashboard

## Details
### Dashboard Evolution
**Classic (pre-Fluid)**: PeopleSoft navigation was menu-and-page driven. Users navigated to the data. Dashboards existed only as third-party products or custom-built iScript solutions.

**Fluid tile-based pages**: Fluid introduced homepage tiles that could display counts or summaries. Still primarily navigation-oriented — clicking a tile took the user to a list, then to a transaction.

**Dashboards**: The current Dashboards capability (built on OpenSearch Insights) inverts the model. Dashboards aggregate and display live data in configurable panels. Exceptions, metrics, and pending actions surface automatically — users do not need to know what to look for.

### Data Pushed to Users
The central design philosophy of PeopleSoft Dashboards:
- **Proactive surfacing**: The system identifies what needs attention and surfaces it — overdue approvals, exceptions, KPI deviations
- **Role-aware content**: Each user sees data relevant to their role and organizational scope — not a one-size-fits-all view
- **Real-time or near-real-time**: Dashboard data refreshes via OpenSearch — not limited to batch report output

This shifts PeopleSoft from a system users interrogate to a system that informs users.

### Actions Take Precedence
Dashboard design best practice: the most likely next action should be one click away from the exception. The session frames this as "actions take precedence":
- An AP dashboard shows invoices pending approval with an Approve button inline — not a link to the approval transaction
- A payroll dashboard surfaces payroll exceptions with a Correct button — not a navigation link
- An HR manager dashboard shows direct-report leave balances with a View Calendar or Approve buttons

The goal is to complete the loop — surface the exception, take the action, confirm resolution — without leaving the dashboard.

### Reduced Clicks — Measured Impact
The session presents click reduction as a measurable outcome:
- Pre-dashboard: user logs in → navigates menu → finds worklist → opens transaction → approves → returns to start (5-7 clicks minimum)
- Dashboard pattern: user logs in → sees exception on dashboard → approves inline → exception clears (2-3 clicks)

MIPRO measures this reduction as a concrete ROI metric in client engagements.

### Dashboard → Transaction → Return Flow
The full interaction loop:
1. Dashboard surfaces an exception (e.g., an expense report pending approval with a flag for policy violation)
2. User expands the exception for detail — still within the dashboard
3. User takes action (Approve, Reject, Delegate, or Escalate) — action modal appears in context
4. Transaction completes; exception clears from the dashboard
5. User remains on the dashboard to handle the next item

This contrasts with the Classic pattern where each transaction opened a full page and the user had to navigate back to the worklist after each action.

## Related Concepts
- [[WorkCenter]] — WorkCenter V3 Embedded Insights is the same underlying technology as standalone Dashboards
- [[PeopleSoftEnergizerBunny]] — Embedded Insights and Landing Page are named investment areas in Oracle's PeopleSoft roadmap

## Source Excerpts
> "The dashboard is not a place you go to find your work. The dashboard is where your work finds you."

> "Actions take precedence. If a user has to navigate to complete the action, the dashboard hasn't done its job."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026-Dashboards-P052425_28.pdf
