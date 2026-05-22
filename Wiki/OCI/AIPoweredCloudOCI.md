---
title: AI-Powered Cloud — What's New in Oracle OCI and PeopleSoft
created: 2026-05-22
updated: 2026-05-22
source: P-051594_AI-Powered_Cloud-_What's_New_in_Oracle_OCI_and_PeopleSoft_61.pdf
tags: [oci, ai, peoplesoft, oracle-database, automation, mythics, blueprint4d]
---

# AI-Powered Cloud — What's New in Oracle OCI and PeopleSoft

## Summary
Presented by Joe Finlinson (Mythics) at Quest Virtual Reconnect October 2025, this session covers Oracle's shift from AI for users to AI for systems — positioning OCI as an intelligent infrastructure platform and Oracle Database 26ai as the world's first AI-native enterprise database. The session maps where AI is already flowing through PeopleSoft operations and provides a practical "explore → pilot → expand" starting framework.

## Key Points
- Oracle has shifted from AI for users to AI for systems: intelligent resource management, autoscaling, and optimization happen automatically
- Oracle AI Database 26ai: built-in vector search, embeddings, agentic workflows, and RAG support inside the database — no data movement required
- OCI uses AI for predictive autoscaling, anomaly detection, and resource optimization that benefits PeopleSoft workloads directly
- Three AI application areas for PeopleSoft: (1) Monitoring/Compliance, (2) Automation/Patching, (3) Insights/Support
- "You don't have to move PeopleSoft to use AI" — AI can be applied wherever PeopleSoft runs
- Starting framework: Explore (identify a pain point) → Pilot (test a lightweight model/agent) → Expand (scale what works)

## Details
### Oracle's AI Platform Shift
The central thesis: AI is no longer only a feature inside applications (copilots, recommendations). Oracle has embedded AI into the infrastructure and platform layers:
- **Infrastructure**: OCI predicts resource needs and auto-scales without manual intervention
- **Database**: Oracle AI Database 26ai makes the database itself the AI runtime, not just a data store
- **PeopleSoft**: AI flows through operations (patching, monitoring) and UX (natural language, personalization)

### Oracle AI Database 26ai
26ai is the next evolution after Oracle Database 23ai:
- **Built-in vector search**: Semantic similarity queries without a separate vector database
- **Embeddings inside the DB**: Generate and store AI embeddings alongside relational data — no ETL to an AI service
- **Agentic workflows**: AI agents can execute multi-step operations directly inside the database
- **RAG support**: Retrieval-Augmented Generation runs within the database boundary — data never leaves Oracle's security perimeter
- **100% workload-compatible**: Existing SQL, PL/SQL, and application code runs unchanged; 23ai → 26ai upgrade path with no recertification
- **Unified data model**: Relational, JSON, graph, and spatial data coexist — PeopleSoft's relational data is queryable alongside unstructured documents

### OCI as AI Platform
OCI uses AI for:
- **Predictive autoscaling**: Anticipates load spikes (e.g., payroll runs, open enrollment) and pre-scales compute
- **Anomaly detection**: Flags performance or behavior deviations before users feel them
- **Resource optimization**: Continuously right-sizes running resources to balance performance and cost
- **Autonomous Database integration**: ADB adds self-tuning, self-patching, and self-securing on top of OCI's AI infrastructure layer

These capabilities benefit PeopleSoft workloads even without any application changes — the infrastructure layer becomes smarter by default.

### AI in PeopleSoft Operations — Three Areas
**1. Monitoring & Compliance**
- Anomaly detection on process logs and telemetry to predict performance or security issues before they occur
- Correlate audit logs and configuration changes with machine learning to flag drift and compliance risks

**2. Automation & Patching**
- Generative AI summarizes PUM updates and PeopleTools patch impacts for faster analysis by admins
- AI agents automate validation steps and recommend next actions during patching cycles

**3. Insights & Support**
- Natural-language queries: users ask questions about PeopleSoft data without needing reports or SQL
- AI copilots summarize service tickets and suggest likely resolutions to support teams

### Practical Starting Framework
The session prescribes a three-stage adoption approach:
1. **Explore**: Identify something you wish "just worked smarter" — a manual process, a recurring alert, a report that always comes too late
2. **Pilot**: Test a lightweight AI model or agent against that specific problem — measure time saved or accuracy gained
3. **Expand**: Scale what works; retire what doesn't

The framing is deliberate: organizations do not need a comprehensive AI strategy before starting. A single successful pilot with measurable ROI creates the organizational confidence to expand.

## Related Concepts
- [[CloudManagerUpdate2026]] — Cloud Manager integrates with OCI AI capabilities for intelligent environment lifecycle management
- [[DesignFirstOCIEnvironment]] — The OCI tenancy foundation that makes these AI services available
- [[ERPModernizationSession]] — Platform engineering mindset that positions PeopleSoft to leverage OCI AI capabilities
- [[IntegratingAIWithPeopleSoft]] — AI integration patterns within PeopleSoft applications that complement this OCI-level AI

## Source Excerpts
> "Oracle has shifted from AI for users to AI for systems. Intelligent resource management, scaling, and optimization now happen automatically."

> "Oracle AI Database 26ai turns your database into an AI platform, not just a data store."

> "You don't have to move PeopleSoft to use AI. Every PeopleSoft team can take a first step — one that saves time, reduces risk, and builds confidence."

## Log
- 2026-05-22: Page created from P-051594_AI-Powered_Cloud-_What's_New_in_Oracle_OCI_and_PeopleSoft_61.pdf
