---
title: Integrating AI with PeopleSoft via REST API
created: 2026-05-22
updated: 2026-05-22
source: BLUEPRINT-4D-2026_P-051914_Upload_56.pdf
tags: [ai, integration, rest-api, peoplesoft, blueprint4d, chatbot]
---

# Integrating AI with PeopleSoft via REST API

## Summary
Presented by Arul T.T. from the North Dakota University System (NDUS), this session covers practical approaches to embedding AI capabilities into PeopleSoft — from connecting to external AI endpoints via REST API through Integration Broker, to building RAG-based chatbots using PeopleSoft's own data, to leveraging AI-as-a-Service platforms. The central message: you don't need to be an AI expert to get started; pick the approach that matches your technical depth and start with small proofs of concept.

## Key Points
- PeopleSoft connects to AI endpoints (OpenAI, Azure OpenAI, etc.) via REST API through Integration Broker (IB)
- Three integration patterns: (1) REST API to external AI, (2) PeopleSoft database/data lake as knowledge source for a chatbot, (3) AI-as-a-Service (e.g., CustomGPT.ai)
- RAG (Retrieval-Augmented Generation) is far cheaper than model fine-tuning — ~90% less cost — and causes less hallucination
- AI Agents = single AI function; Agentic AI = multiple AI agents in a coordinated workflow
- PeopleTools 8.63 introduces an NL (Natural Language) Assistant template that simplifies chatbot embedding
- Use Azure enterprise AI endpoints (not public OpenAI) for security, HIPAA compliance, and data residency
- NDUS use cases demonstrated: resume screening, applicant screening workflow, job posting chatbot, user manual assistant

## Details
### AI Integration Patterns for PeopleSoft
**Pattern 1 — REST API to AI Endpoint:** PeopleSoft page triggers an IB REST service call to an AI endpoint (OpenAI or Azure OpenAI). The response is returned synchronously and displayed in the page. Setup requires: API endpoint URL, model name, secret key, a PeopleSoft Service/Service Operation, and PeopleCode to build the JSON request and parse the response. Oracle's KB244264 provides guidelines.

**Pattern 2 — Database/Data Lake as Chatbot Knowledge:** PeopleSoft tables or an external data lake (Snowflake, Microsoft Fabric, Elastic, AWS S3) feed vector embeddings into an AI agent. The agent uses these embeddings as its knowledge base to answer user questions with PeopleSoft-specific data. NDUS built a Job Posting chatbot and a User Manual assistant this way.

**Pattern 3 — AI as a Service:** Platforms like CustomGPT.ai require no code — upload documents or connect data sources, and a chatbot is ready in minutes. Monthly subscription starts at ~$99. Best for quick POCs. Also GT Ida is a PeopleSoft-specific partner solution.

### Security Considerations
- Application security is enforced at the PeopleSoft page level
- Enterprise Azure endpoints do not use submitted data for model training
- Data stays within the Azure tenant and follows all security standards
- Row-level security is enforced for data fetched from OpenSearch
- Always get approval from security, legal, and IT governance before deploying

### Key Concepts Demystified
- **LLM Training** — expensive (thousands to millions of dollars), requires GPUs; equivalent to studying for an exam from scratch
- **RAG** — cheap, uses just-in-time retrieval from local data; equivalent to summarizing a PDF using ChatGPT
- **AI Agent** — single task (e.g., resume screening)
- **Agentic AI** — orchestrated multi-agent workflow (e.g., full applicant screening pipeline)

## Related Concepts
- [[AIPoweredInvoicing]] — Production example of REST API + IB AI integration at SMH
- [[PeopleTools859]] — IB and PeopleTools infrastructure underlying these integrations
- [[ConfiguringAIPluginsOpenSearch]] — OpenSearch used as vector store for RAG
- [[DefiningPathToAI]] — Strategic framing for AI adoption in PeopleSoft

## Source Excerpts
> "You shouldn't have to know everything about AI to start building in AI."
> "Start small with POCs. If you like AI embedded into PeopleSoft logic, use API connectivity to AI endpoints."

## Log
- 2026-05-22: Page created from BLUEPRINT-4D-2026_P-051914_Upload_56.pdf
