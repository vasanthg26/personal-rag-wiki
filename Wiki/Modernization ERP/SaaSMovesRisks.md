---
title: SaaS Moves — What Could Go Wrong?
created: 2026-05-22
updated: 2026-05-22
source: BP4D26_SaaS_Moves_What_Could_Go_Wrong_(P-052430)_66.pdf
tags: [modernization-erp, saas, migration, risk, peoplesoft, blueprint4d, gideon-taylor]
---

# SaaS Moves — What Could Go Wrong?

## Summary
Presented by Paul Taylor (Founder/CEO, Gideon Taylor) at Blueprint 4D 2026, this session provides a pragmatic, risk-first framework for organizations considering a move to SaaS ERP. The core argument: most organizations rush to SaaS without addressing the foundational problems that make their current system painful — and then discover those problems have just moved to a new platform. The session prescribes eight preparation steps and uses a "when is the right time to move?" timing framework.

## Key Points
- Moving to SaaS without addressing customizations and processes replicates problems on a new platform
- Organizations lose good customizations and bolt-ons in a SaaS move unless they are re-expressed in the SaaS extension space or replaced with platform-agnostic bridge tools
- Eight preparation steps to de-risk a SaaS migration (or to make staying worthwhile)
- "Just Right" timing for migration: platform parity, trained/invested workforce, architect mentality, commodity pricing, viable path off the new platform
- Northwell Health (70,000 employees, 12 Oracle HCM modules) case study: big-bang go-live January 2021, completed remotely during COVID
- Bridge tools (AI, RPA, configuration-based UI, BI/analytics) should be platform-agnostic so they survive a platform switch

## Details
### The Core Problem
When organizations move to SaaS, they face two hidden costs:
1. **Losing good customizations** — logic that delivers real value gets left behind because it can't migrate to SaaS directly
2. **Losing bolt-on systems** — third-party integrations and extensions built for the on-prem platform don't work in SaaS

The solution architecture: move customizations into the SaaS **extension space** (platform-native), and build bridge tools that are **platform-agnostic** (work regardless of where the ERP runs).

### Eight Preparation Steps
1. **Build a Bridge** — Invest in platform-agnostic tools now: AI/ML, RPA, process automation, BI/analytics. If your custom logic has no safe home to live in, you aren't ready to move.
2. **Reap Cloud Benefits Incrementally** — Cloud migration can happen in stages. Consider managed hosting ("SaaSify PeopleSoft") before full re-platforming. Adopt DevOps and CI/CD delivery now.
3. **Rekindle the Flame with Business Processes** — The baseline you set before migration defines success criteria. Get new capabilities into the current system first, then use them as selection criteria for the next platform.
4. **Define Up Success** — Establish measurable success criteria before committing to migration. Know what "better" looks like in concrete terms.
5. **Clean House** — Remove dead-weight processes and reports. Make shadow systems justify their existence. Re-audition third-party systems.
6. **Replumb Your House** — Audit all integrations for cloud-readiness. Modern integration protocols (REST, OIC) are more portable than legacy protocols. Consider a preemptive refactor.
7. **Build a Portable Face** — Invest in a user experience layer you can take with you (e.g., WebUX, AI chatbot). This smooths the transition for users because the front-end feels familiar regardless of back-end.
8. **Get Your Team Out of the Frying Pan** — Don't overwork a team already stretched thin. Cross-train early. Automate current operations to free up bandwidth for migration work.

### Migration Timing Framework
| Too Soon | Just Right | Too Late |
|----------|-----------|----------|
| Immature platform | Platform parity | Stagnant platform |
| Skilled resource shortage | Trained/invested workforce | Skilled resource shortage |
| Herd mentality | Architect mentality | Dinosaur mentality |
| Must jettison innovation | Plan for uninterrupted innovation | Culture of innovation has died |
| Bleeding-edge premium | Commodity discount | Escalating costs |
| No path off the new platform | Beaten path on, viable path off | No path off the old platform |

## Related Concepts
- [[PeopleSoftOrPeopleSaaS]] — Detailed TCO analysis of modernization vs. migration
- [[AHSOracleModernization]] — Real-world case of a completed SaaS migration with its risks materialized
- [[LessonsInWayfinding]] — Another completed migration case study
- [[ERPModernizationSession]] — Platform engineering mindset for running PeopleSoft like a cloud service

## Source Excerpts
> "If you don't have a safe space for your custom functionality to live and grow, you aren't ready."

> "Don't rush it, crush it — maintaining continuous improvement is more important than getting it done."

> "Your parachute-building success may lessen the urgency to jump."

## Log
- 2026-05-22: Page created from BP4D26_SaaS_Moves_What_Could_Go_Wrong_(P-052430)_66.pdf
