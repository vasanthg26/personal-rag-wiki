---
title: My Oracle Support Portal Evolution — AI-First 2026
created: 2026-05-22
updated: 2026-05-22
source: Introducing_the_New_My_Oracle_Support_Portal_50.pdf
tags: [other, my-oracle-support, oracle-support, ai, service-request, blueprint4d]
---

# My Oracle Support Portal Evolution — AI-First 2026

## Summary
Presented by Scott Swensen (Oracle Global Support) at Blueprint 4D 2026 (May 6, 2026), this session covers the three-generation evolution of the My Oracle Support (MOS) portal from the 2024 legacy interface through 2025's Fusion Service platform to the current 2026 AI-First experience. The headline change: an AI chatbot pre-fills Service Request (SR) content from a structured conversation before the user ever opens the SR form.

## Key Points
- Three generations: 2024 Legacy MOS → 2025 Fusion Service → 2026 AI-First portal
- AI chatbot: pre-fills SR data from a conversational diagnostic before form submission
- Two roles: Admin (manages user privileges and access) and User (default — may or may not have SR create rights)
- SR form is a 5-section structure: problem summary, product, environment, impact, attachments
- Close and reopen: SRs can be closed and reopened within 7 days of closure
- AI chatbot reduces SR creation time and improves SR quality by structuring the problem before it reaches Support

## Details
### Portal Generation History
**2024 Legacy MOS**: The original MOS portal — functional but dated. Knowledge base, patch downloads, SR management, and community access in a single portal. UI reflected early 2000s design patterns.

**2025 Fusion Service**: Oracle migrated MOS to the Fusion Service platform. Modernized UI, improved search, better mobile experience. SR workflow remained largely the same but the platform infrastructure changed.

**2026 AI-First**: The current release. The AI chatbot is the centerpiece — it changes how SRs are created by front-loading the diagnostic conversation before the form.

### AI Chatbot — Pre-Fill SR from Conversation
The 2026 portal introduces an AI chatbot that guides users through a diagnostic conversation before the SR form opens:
1. User describes the problem in natural language to the chatbot
2. Chatbot asks clarifying questions: product version, environment type, steps to reproduce, error messages
3. Chatbot surfaces relevant Knowledge Base articles — if the issue is resolved by a known article, no SR is needed
4. If an SR is required, the chatbot pre-populates all five SR sections from the conversation history
5. User reviews the pre-populated form, adds attachments, and submits

Benefits: Support engineers receive better-structured SRs with complete diagnostic information, reducing back-and-forth. Users spend less time filling forms.

### SR Form — 5 Sections
The SR form structure remains consistent whether created via chatbot or directly:
1. **Problem Summary**: Short description and detailed narrative
2. **Product**: Oracle product, version, and component
3. **Environment**: Production/non-production, OS, database version, deployment model
4. **Impact**: Business impact level (Severity 1-4) and affected user count
5. **Attachments**: Log files, screenshots, diagnostic output

### User Roles
**Admin**: Manages portal access and privileges for the organization. Can grant or revoke SR create rights. Sees all organization SRs. Controls which named users can access MOS under the organization's CSI (Customer Support Identifier).

**User**: Default role. Access to knowledge base, patches, and communities. SR create access is not automatic — must be granted by the Admin. Without SR create, users can view existing SRs but cannot open new ones.

### Close and Reopen Policy
- SRs can be closed by the customer or by Support after resolution
- Closed SRs can be reopened within 7 days of the closure date if the issue recurs
- After 7 days, a new SR must be opened; the old SR is preserved as history but cannot be reopened

## Related Concepts
- [[PeopleSoftSSOSimplified]] — MOS authentication uses Oracle's own SSO; customers implementing PeopleSoft SSO manage a separate IdP configuration from MOS access
- [[PeopleSoftEnergizerBunny]] — Oracle's continued support investment in PeopleSoft is accessed through MOS; understanding the portal is part of ongoing operational practice

## Source Excerpts
> "The chatbot is not a search box. It is a diagnostic interview. By the time you submit the SR, Support already knows what you've tried and what you've seen."

> "The number one reason SRs take too long is missing information at creation. The AI chatbot solves that by making the information collection part of the conversation, not an afterthought."

## Log
- 2026-05-22: Page created from Introducing_the_New_My_Oracle_Support_Portal_50.pdf
