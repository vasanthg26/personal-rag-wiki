# Knowledge Base Log

_This file tracks everything that has been ingested and learned._

---

## 2026-05-22 — Ingested 34 PDFs across 9 subfolders (Blueprint 4D 2026 and related sessions)

- Created pages: [[AIPoweredInvoicing]], [[CashManagementTreasuryAI]], [[IntegratingAIWithPeopleSoft]], [[OracleSuccessNavigator]], [[DefiningPathToAI]] (stub — image-only PDF)
- Created pages: [[LowCodeNoDevelopment]], [[PageAndFieldConfigurator]], [[PeopleSoftOptimization]], [[ReducingCostsComplexity]]
- Created pages: [[PeopleSoftLandingPage]]
- Created pages: [[AHSOracleModernization]], [[ERPModernizationSession]], [[LessonsInWayfinding]], [[PeopleSoftOrPeopleSaaS]], [[SaaSMovesRisks]]
- Created pages: [[DesignFirstOCIEnvironment]], [[PeopleSoftFSDRonOCI]], [[BestOfBothWorlds]], [[CloudManagerUpdate2026]], [[NBCCCaseStudy]], [[AIPoweredCloudOCI]]
- Created pages: [[PeopleSoftSSOSimplified]], [[AvoidingLicensingPitfalls]], [[PeopleSoftDashboards]], [[PhireSIGMeeting]], [[MyOracleSupportPortal]], [[PUGMeeting]], [[IdentifyingTeachableMoments]]
- Created pages: [[PeopleToolsRoadmap2026]]
- Created pages: [[PeopleSoftEnergizerBunny]]
- Created pages: [[ConfiguringAIPluginsOpenSearch]], [[CustomizationInsights2026]], [[SearchAndInsightsDeploymentTips]], [[WorkCenter]]
- Updated pages: [[_index.md]] (full rebuild with all 34 new pages across 9 topic areas)
- Key insights:
  - Source: Blueprint 4D 2026 conference (April-May 2026) plus one Quest Virtual Reconnect session (Oct 2025)
  - Oracle AI Database 26ai announced as the world's first AI-native enterprise database — built-in vector search, RAG, and agentic workflows inside Oracle DB
  - PeopleSoft Premier Support confirmed through December 2037; Applications Unlimited rolling 10-year policy
  - PICASO deprecated (MOS KB877778, March 16 2026); NL Assistant (Chat UI + NL Search Service + MCP) is the replacement architecture
  - App Designer AI Assist adds PeopleCode write-back in PT 8.63 — LLM writes directly into App Designer
  - OpenSearch ML plugins require PT 8.62+; semantic search uses msmarco-distilbert ONNX model (768-dim)
  - Cloud Manager Policy Manager delivers 40%+ non-prod compute cost reduction (NBCC: $92.1K/year)
  - FSDR replaces manual DR runbooks with platform-orchestrated failover; three topologies (Pilot Light/Warm Standby/Active-Active)
  - State of Indiana migrated 140+ VMs to OCI: 30-40% infrastructure cost reduction, zero unplanned downtime
  - WorkCenter V3 adds Work Management (assign, track, audit) and Embedded Insights (live dashboards in-context)
  - Zero percent of audited Oracle customers are fully compliant; Oracle Partitioning Policy is the most common trap
  - SSOGEN web-tier SSO connector: 30-minute POC, no PeopleSoft code changes, MFA handled by IdP

---

## 2026-05-03 — Ingested pt859tpcd-b062021.pdf, pt859tpcl-b062021_lang.pdf, pt859tpcr-b062021.pdf

- Created pages: [[PeopleTools859]], [[PeopleCode]], [[PeopleCodeLanguageStructure]], [[ComponentProcessor]], [[PeopleCodeEvents]], [[BuiltInFunctions]], [[ApplicationClasses]], [[PeopleCodeDebugger]]
- Updated pages: [[_index.md]] (populated from empty)
- Key insights:
  - All three PDFs are Oracle PeopleSoft PeopleTools 8.59 documentation (July 2021)
  - PeopleCode is a proprietary, event-driven, object-oriented language tightly coupled with the Component Processor
  - The Component Processor manages the full component lifecycle; PeopleCode fires at named event points (FieldChange, SavePreChange, etc.)
  - SQLExec can only return one row; use CreateSQL+Fetch for multi-row SELECT
  - Application Classes (OOP) are the modern alternative to FUNCLIB_ function libraries
  - The API Reference (3064 pages) documents all PeopleTools-delivered classes
  - Debugger requires Application Designer in three-tier mode for PIA debugging; two-tier for batch/AE
