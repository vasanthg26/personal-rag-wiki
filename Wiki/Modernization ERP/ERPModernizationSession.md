---
title: PeopleSoft as a Platform — Modern Strategies for the Cloud Era
created: 2026-05-22
updated: 2026-05-22
source: BP2026-P1-AEngelsrud_32.pdf
tags: [modernization-erp, peoplesoft, cloud, devops, platform-engineering, blueprint4d]
---

# PeopleSoft as a Platform — Modern Strategies for the Cloud Era

## Summary
Presented by Aaron Engelsrud at Blueprint 4D 2026, this session argues that PeopleSoft's problem is not the platform itself — it is an application mindset instead of a platform mindset. The session reframes PeopleSoft as an extensible ecosystem foundation and outlines the operational, architectural, and cultural shifts required to run it with cloud-era discipline: Infrastructure-as-Code, CI/CD pipelines, observability, and a move from system admins to platform engineers.

## Key Points
- The core argument: "PeopleSoft is not the problem" — an application mindset (maintain, patch, support) limits value; a platform mindset (extend, integrate, enable) unlocks it
- Lift-and-shift to cloud without process change delivers no improvement — "If nothing changes but location, nothing improves"
- Infrastructure-as-Code stack: Packer (base images) + Terraform (infrastructure) + Chef (runtime config) + CI/CD pipelines
- Observability requires all three layers: logs (what happened) → metrics (patterns over time) → insights (why it happened)
- OpenSearch powers centralized dashboards for system health, response time, queue depth, and error rates
- The future admin is a platform engineer — DevSecOps mindset, infrastructure ownership, not break-fix support
- Three anti-patterns to avoid: treating cloud like on-prem, over-customization, ignoring automation

## Details
### Application vs. Platform Mindset
| Application Mindset | Platform Mindset |
|--------------------|-----------------|
| Maintain, patch, support | Extend, integrate, enable |
| PeopleSoft as boundary | PeopleSoft as foundation |
| Value from features | Value from capabilities |
| Reactive operations | Observable, proactive operations |

The shift is not just technical — it requires changing how teams are staffed, how ownership is defined, and how value is measured.

### Infrastructure-as-Code Stack
**Packer:** Creates repeatable base images with standardized OS, middleware, and PeopleSoft prerequisites. Every environment starts from a known-good baseline.

**Terraform:** Defines all infrastructure as code — networks, VMs, load balancers, storage, security rules. Environments become reproducible and auditable; they are rebuilt instead of repaired.

**Chef:** Applies runtime configuration per PeopleSoft tier role (web, app, process scheduler, Integration Broker). Maintains consistency across dev, test, staging, and production.

**CI/CD Pipelines:** Connect code, configuration, testing, and deployment. Changes move through controlled promotion paths with automation reducing handoffs and tribal knowledge.

### Observability Architecture
The three layers are not interchangeable:
- **Logs** — individual events; show what happened
- **Metrics** — aggregated patterns over time; show trends
- **Insights** — correlated analysis; explain why something happened

OpenSearch serves as the centralized aggregation and visualization layer, providing real-time dashboards that surface key signals (response time, queue depth, error rates) before users feel the impact.

### Common Anti-Patterns
1. **Treating cloud like on-prem** — static infrastructure, manual processes, over-provisioning; misses elasticity and scalability
2. **Over-customization** — tight coupling to delivered objects increases upgrade complexity and slows feature delivery
3. **Ignoring automation** — manual builds and configuration create inconsistency, tribal knowledge dependency, and high operational risk

### The Future State
> "The future isn't replacing PeopleSoft — it's building around it."

Modernization happens at the edges — integrations, APIs, external services — while the core remains stable. Cloud is the enabler; strategy is the differentiator.

## Related Concepts
- [[PeopleSoftOrPeopleSaaS]] — The business case for modernizing PeopleSoft vs. migrating to SaaS
- [[PeopleToolsRoadmap2026]] — PeopleTools platform capabilities that support the platform mindset
- [[ConfiguringAIPluginsOpenSearch]] — OpenSearch as observability and search platform
- [[AIPoweredCloudOCI]] — OCI as the cloud infrastructure layer for this architecture

## Source Excerpts
> "Stop supporting PeopleSoft. Start enabling the platform."

> "Cloud enables change — but doesn't force it. Value comes from how you use it, not where it runs."

## Log
- 2026-05-22: Page created from BP2026-P1-AEngelsrud_32.pdf
