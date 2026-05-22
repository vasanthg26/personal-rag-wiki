---
title: PeopleSoft Landing Page
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-052525_LandingPage_Upload_61.pdf
tags: [landing-page, peopletools, fluid, peoplesoft, blueprint4d, oracle, notification-composer]
---

# PeopleSoft Landing Page

## Summary
Presented by Russell Broom of Oracle at Blueprint 4D 2026, this session covers the new PeopleSoft Landing Page feature delivered in PeopleTools 8.62. Landing Page replaces the traditional role-based homepage model with a sectionalized, dynamic dashboard that surfaces personalized content — banners, suggestions, in-progress work, and announcements — driven by the Notification Composer framework and OpenSearch indexing.

## Key Points
- Landing Page requires PeopleTools 8.62 (went live May 3, 2026)
- Delivered for HCM PUM 53, FSCM PUM 55, CS PUM 40, CM PUM 22, ELM PUM 25, CRM PUM 24
- Replaces role-based homepages with a single sectionalized dashboard per user
- Four content sections: Banner, Suggestions, Continue With (in-progress work), Announcements
- All four sections are powered by **Notification Composer** and **Notification Publisher**
- CSS styling controls appearance at four levels: homepage, dashboard, section, and tile
- OpenSearch indexing is required for performance at scale; must be configured before go-live
- Administrators can configure which sections appear and in what order per role

## Details
### What Is the Landing Page?
The Landing Page is a new Fluid homepage design that consolidates all personalized content into a single page divided into named sections. Rather than navigating between multiple role-based homepages, users land on one page that dynamically surfaces what is relevant to them right now.

The four delivered sections:
| Section | Content |
|---------|---------|
| **Banner** | Full-width promotional or awareness message (image + text) |
| **Suggestions** | AI/rules-driven recommendations for actions the user should take |
| **Continue With** | In-progress transactions the user has started but not completed |
| **Announcements** | System-wide or role-specific informational messages |

### Notification Composer and Publisher
Both the content population and the delivery of Landing Page sections run through the **Notification Composer** framework:
- **Notification Composer**: Defines notification templates — what content goes into a notification, how it is formatted, which roles receive it
- **Notification Publisher**: The runtime engine that evaluates rules and pushes notifications to the appropriate section of the Landing Page

This means Landing Page content is managed through the same framework as other PeopleSoft notifications (email, push), giving administrators a unified configuration surface.

### CSS Styling Architecture
Landing Page styling is controlled at four levels of granularity:
1. **Homepage level** — overall page background and layout
2. **Dashboard level** — spacing and container styling for the sectionalized layout
3. **Section level** — per-section appearance (header, background, borders)
4. **Tile level** — individual tile appearance within sections

CSS overrides follow PeopleSoft's standard Fluid stylesheet override pattern — no delivered files are modified.

### OpenSearch Requirement
OpenSearch must be configured and indexing must be running before Landing Page is enabled in production. The Suggestions and Continue With sections rely on search index queries to retrieve and rank content efficiently. Without OpenSearch, these sections either do not populate or perform unacceptably at scale.

### Application Delivery
Landing Page was delivered in the following PUM images:
- HCM: PUM 53
- FSCM: PUM 55
- Campus Solutions: PUM 40
- Contracts Management: PUM 22
- Enterprise Learning Management: PUM 25
- CRM: PUM 24

PeopleTools 8.62 is the minimum required tools release.

## Related Concepts
- [[PeopleTools859]] — PeopleTools platform that Landing Page is built on
- [[PeopleToolsRoadmap2026]] — Broader PeopleTools direction Landing Page fits into
- [[ConfiguringAIPluginsOpenSearch]] — OpenSearch configuration required for Landing Page performance
- [[LowCodeNoDevelopment]] — Low-code toolkit used to customize Landing Page content without modifying delivered objects

## Source Excerpts
> "Landing Page is designed to meet users where they are — surfacing the right content at the right time without requiring users to navigate to find their work."

> "All Landing Page section content is driven by Notification Composer. If you understand Notification Composer, you understand how to manage Landing Page content."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-052525_LandingPage_Upload_61.pdf
