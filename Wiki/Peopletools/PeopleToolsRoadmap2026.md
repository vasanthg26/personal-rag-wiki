---
title: PeopleTools Roadmap 2026 — PT 8.63 and Beyond
created: 2026-05-22
updated: 2026-05-22
source: 20260504-PeopleTools-Roadmap_6.pdf
tags: [peopletools, roadmap, ai, nl-assistant, app-designer, landing-page, blueprint4d]
---

# PeopleTools Roadmap 2026 — PT 8.63 and Beyond

## Summary
Presented by Sasank Vemana (Oracle Director, PeopleTools Strategy) at Blueprint 4D 2026 (May 4, 2026), this session outlines PeopleTools 8.63 and the broader 2026 PeopleTools direction. Major themes include the PICASO deprecation, the NL Assistant architecture (Chat UI + NL Search Service + MCP), App Designer AI Assist with PeopleCode write-back, and Landing Page enhancements including the browser-based Landing Page Modeler.

## Key Points
- PICASO deprecation: Statement of Direction issued March 16, 2026 (MOS KB877778); Chatbot Integration Framework has defined support horizon
- NL Assistant: three components — Chat UI template, NL Search Service, MCP (Model Context Protocol) support
- App Designer AI Assist: embedded LLM context from project objects; PeopleCode write-back in 8.63; supported object types expanded
- Configurable Magic Button: add a button to any Fluid field via Related Actions — no customization required
- Landing Page 8.63: refreshed banner/ocean theme, role-based section security, cluster-aware dashboards, configurable QAB
- Landing Page Modeler: browser-based configuration plugin (MOS patch 38578165)

## Details
### PICASO Deprecation
Oracle issued a formal Statement of Direction on March 16, 2026 (MOS Knowledge Base article KB877778):
- PICASO (PeopleSoft Intelligent Chat Assistant for Services and Operations) is being deprecated
- The Chatbot Integration Framework has a defined, finite support horizon — not indefinitely maintained
- The long-term path for conversational AI in PeopleSoft is the NL Assistant (NL Search Service + REST APIs), not PICASO

Organizations with active PICASO investments should begin planning migration to the NL Assistant architecture.

### NL Assistant Architecture
The NL Assistant replaces PICASO with a modern, three-component architecture:

**1. Chat UI Template**: A Fluid-based chat interface that can be embedded in PeopleSoft pages or deployed as a standalone panel. No custom UI development required — configure and deploy.

**2. NL Search Service**: Translates natural language queries into structured OpenSearch queries. The service is the AI layer between the user's plain-English request and PeopleSoft's Search Framework. Uses the same OpenSearch cluster as standard PeopleSoft Search (see [[ConfiguringAIPluginsOpenSearch]]).

**3. MCP Support (Model Context Protocol)**: Enables the NL Assistant to call external tools as agents. Tool 1 is the NL Search Service itself. Tool 2 through N are REST API integrations (Absence Management, Expense, etc.) — the assistant can query, summarize, and take action through these APIs.

This architecture supports Retrieval-Augmented Generation (RAG): the assistant retrieves relevant PeopleSoft data via search and API calls, then passes it as context to the LLM for answer synthesis.

### App Designer AI Assist
App Designer AI Assist embeds an LLM directly in the App Designer IDE:
- **Context cache**: The LLM receives context from all objects in the current App Designer project — not just the open file
- **Supported object types**: Components, Records, Pages, Application Engine, Application Packages, PeopleCode
- **PeopleCode write-back** (new in 8.63): The LLM can write generated or modified PeopleCode back into App Designer directly — not just suggest it in a side panel
- **Python plugin support**: Cline and OCAider are supported as plugin interfaces for developers who prefer VS Code-style AI assistance integrated with App Designer

### Configurable Magic Button
The Configurable Magic Button lets administrators add an action button to any Fluid field without customization:
- Configured through Related Actions framework
- Button appears contextually when the configured field has focus or a value
- Can trigger any Related Action target — navigation, modal, external URL, or custom action
- Use cases: field-level help links, quick-launch to related transactions, AI-powered field suggestions

### Landing Page Enhancements (PT 8.63)
Landing Page receives multiple updates in 8.63:
- **Refreshed theme**: New banner design and ocean color palette — visual modernization without structural changes
- **Role-based section security**: Landing Page sections can be restricted by role — different user populations see different section configurations
- **Cluster-aware dashboards**: Dashboards on the Landing Page can adapt based on which PeopleSoft cluster (pillar) the user primarily works in
- **Configurable QAB (Quick Action Bar)**: Administrators can configure the QAB without code customization

### Landing Page Modeler
The Landing Page Modeler is a browser-based tool for visually configuring Landing Page layouts:
- Delivered as a browser plugin/extension (available via MOS patch 38578165)
- Allows drag-and-drop layout configuration of Landing Page sections and tiles
- Changes are written back to PeopleSoft configuration — no manual XML or SQL required
- Reduces Landing Page configuration from a developer task to an admin task

## Related Concepts
- [[ConfiguringAIPluginsOpenSearch]] — The OpenSearch ML configuration that the NL Search Service builds on
- [[WorkCenter]] — WorkCenter V3's Embedded Insights complements the NL Assistant for operational AI use cases
- [[CustomizationInsights2026]] — PT 8.62/8.63 features context for Customization Insights and Customization Groups
- [[AIPoweredCloudOCI]] — OCI-level AI capabilities that complement PeopleTools-level AI features

## Source Excerpts
> "PICASO has served its purpose. The NL Assistant is the architecture we are investing in — Chat UI, NL Search Service, and MCP. That is where the roadmap goes."

> "App Designer AI Assist with PeopleCode write-back in 8.63 means the LLM is not a suggestion engine anymore. It is a collaborator in the IDE."

## Log
- 2026-05-22: Page created from 20260504-PeopleTools-Roadmap_6.pdf
