---
title: AI-Powered Invoicing — Automating Non-PO Invoice Processing
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_AIPRO_Invoicing_P-052350_-_vfinal5-4_53.pdf
tags: [ai, accounts-payable, peoplesoft, blueprint4d, automation]
---

# AI-Powered Invoicing — Automating Non-PO Invoice Processing

## Summary
Sarasota Memorial Health Care System (SMH) built AiPRO, a Generative AI-powered end-to-end application inside PeopleSoft that automates the intake, validation, and processing of non-PO invoices. The solution uses UiPath agents and LLMs to extract invoice data from images, PeopleSoft Integration Broker for message passing, and OpenSearch to look up supplier IDs — turning data-entry staff into validators and monitors. Presented at Blueprint 4D 2026 by Jeff Dudas (ERP Supervisor, SMH).

## Key Points
- SMH processes ~34,900 non-PO Payment Requests per year — previously all manual data entry
- Three prior automation generations failed due to fragility, extensive AI training requirements, and limited scalability
- AiPRO uses Generative AI (via UiPath + LLMs) to extract invoice data from images without pre-training per supplier
- Integration Broker handles all AI↔PeopleSoft communication via synchronous cXML messages
- OpenSearch index maps extracted supplier names to PeopleSoft Supplier IDs and defaults accounting chartfields
- End users see a side-by-side invoice image + extracted data validation screen before one-click submission to Payment Request (PRQ)
- Architecture principle: keep business logic in PeopleSoft, not in the AI black box

## Details
### The Problem with Non-PO Invoices
Non-PO invoices (invoices without a corresponding purchase order) are inherently complex to automate because they lack a pre-defined accounting structure. SMH's earlier attempts included: (1) a robotic process automation in 2023 that mimicked mouse clicks — fragile and unscalable; (2) a 2024 OCR-based system that required extensive AI training per supplier and gave users no process visibility.

### The AiPRO Architecture
AiPRO solves four core problems: extract invoice data from images, identify the supplier, set accounting defaults, and provide human review.

**Flow:** Invoice submitted (upload in PeopleSoft or email) → UiPath posts image to AI API → LLM extracts structured fields (invoice ID, date, total, line items, description) → IB receives cXML response → IB transformation does supplier lookup via OpenSearch + applies accounting defaults → data surfaced in AiPRO Invoice Center for user validation → one-click create PRQ and submit for approval.

**Generative AI layer:** Uses Retrieval-Augmented Generation (RAG) with predefined extraction prompts. Example prompt: *"Extract a concise description, limited to a single sentence no more than 100 characters, stating the overall purpose of the invoice..."*

**Integration Broker:** All AI↔PeopleSoft communication is asynchronous cXML messaging through IB. The invoice image file and metadata are embedded inside the same message.

### Lessons Learned
- Exploit unique strengths of each toolset — don't make PeopleSoft do AI's job or vice versa
- End users' role shifts from data entry to validation and exception monitoring
- Prototype before committing; resist pushing business logic into AI tools
- Design simplicity and account for process latency introduced by async AI calls
- "Live off the land" — leverage existing licensed software (UiPath, OpenSearch, IB)

## Related Concepts
- [[PeopleTools859]] — AiPRO runs on PeopleSoft FSCM Tools 8.62 / PUM 55
- [[DefiningPathToAI]] — Broader AI adoption strategy for PeopleSoft
- [[ConfiguringAIPluginsOpenSearch]] — OpenSearch used here for supplier lookup
- [[CashManagementTreasuryAI]] — Another finance AI use case in PeopleSoft

## Source Excerpts
> "Resist the idea of pushing business logic into AI tools — don't create a 'black box' in a system you don't control."

> "End users' role changes from data entry to validating and monitoring."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_AIPRO_Invoicing_P-052350_-_vfinal5-4_53.pdf
