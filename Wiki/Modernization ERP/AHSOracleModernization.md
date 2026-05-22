---
title: Atlantic Health System — Oracle ERP Modernization Journey
created: 2026-05-22
updated: 2026-05-22
source: AHS-Oracle_34.pdf
tags: [modernization-erp, oracle-fusion, healthcare, implementation, blueprint4d]
---

# Atlantic Health System — Oracle ERP Modernization Journey

## Summary
Atlantic Health System (AHS) shared its multi-year journey migrating from legacy ERP systems to Oracle Fusion Cloud, covering HCM, Payroll, Supply Chain, Finance, Budgeting, and AP. Initiated in July 2018, the project went live in October 2023 — one year later than originally planned — due to internal leadership turnover and boundary system failures. Implementation partner was Deloitte Consulting.

## Key Points
- Vendor selection in mid-2020 evaluated Oracle Fusion, Infor Lawson, and Workday; Oracle Fusion was selected for healthcare-specific SaaS capabilities
- Deloitte was selected as SI based on proven Oracle healthcare implementation track record
- Go-live deferred one year (from Oct 2022 to Oct 2023) due to leadership turnover in a key pillar and resulting department reorganization
- Five rounds of System Integration Testing (SIT) and extensive payroll reconciliation testing preceded go-live
- Boundary system failures at go-live: conveyor system (supply chain), package tracking, and banking partner check issuance all had critical issues
- Payroll challenges post-go-live: leave-of-absence benefit calculations, holiday/PTO accounting, expense reimbursement delays — all resolved in partnership with Deloitte
- OCR (Oracle IDR — Intelligent Document Recognition) required extended learning time to adapt to AHS invoice formats
- Ongoing performance degradation issue escalated to Oracle leadership; partially addressed by rescheduling backend jobs

## Details
### Implementation Timeline
| Date | Milestone |
|------|-----------|
| July 2018 | Program initiated |
| October 2020 | Oracle agreement formalized |
| March 2021 | Deloitte partnership secured |
| May 2021 | Implementation phase commenced |
| October 2023 | Go-live (1 year later than planned) |

### Challenges
**Internal Crisis (Summer 2022):** A key delivery pillar experienced significant leadership and staffing turnover, requiring a full departmental reorganization and suspension of several implementation workstreams. The program manager also unexpectedly departed due to a health crisis. Both crises were managed through proactive succession planning.

**Boundary System Failures:** Three critical systems failed at or near go-live — the supply chain conveyor system was unprepared for operational load, the package tracking vendor had staffing shortages, and the primary banking partner was unreliable for check issuance. AHS resolved the banking issue by internalizing check issuance.

**AP Challenges:** Late-stage AP manager replacement compounded by the banking issues and ongoing OCR learning curve for IDR.

### Lessons Learned
1. **Define guiding principles early** — use them as a strategic compass throughout; resist replicating legacy processes
2. **Select your SI in parallel with ERP vendor selection** — minimizes licensing costs and accelerates timeline
3. **Leverage peer insights** — engage organizations that completed similar implementations; attend vendor user groups
4. **Executive buy-in is non-negotiable** — sustained leadership support must be active at every phase
5. **Automate the chart-of-account crosswalk** — instantly correlates old and new account numbers during transition
6. **Comprehensive training matters** — in-person, virtual, recorded sessions, and Oracle Guided Learning combined for high adoption

## Related Concepts
- [[LessonsInWayfinding]] — Kamehameha Schools' complementary PeopleSoft → Oracle Fusion journey
- [[SaaSMovesRisks]] — Framework for understanding what can go wrong in SaaS migrations
- [[OracleSuccessNavigator]] — Oracle's platform for guiding Fusion Cloud adoption post-go-live
- [[PeopleSoftOrPeopleSaaS]] — Framing of the stay-vs-migrate decision

## Source Excerpts
> "Treat your SI as AI — they have patterns from hundreds of implementations. Heed their guidance on critical issues."

> "Resist the inclination to replicate legacy processes within new systems. Actively leverage cutting-edge technology and redesign workflows to optimize for efficiency and future-readiness."

## Log
- 2026-05-22: Page created from AHS-Oracle_34.pdf
