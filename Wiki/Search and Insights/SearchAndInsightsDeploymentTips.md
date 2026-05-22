---
title: Proactive Tips for Deploying PeopleSoft Search and Insights
created: 2026-05-22
updated: 2026-05-22
source: P-052576_-_Proactive_Tips_and_Tricks_for_deploying_Search_and_Insights_9.pdf
tags: [search-and-insights, opensearch, deployment, troubleshooting, blueprint4d]
---

# Proactive Tips for Deploying PeopleSoft Search and Insights

## Summary
Presented by Sergio Aoki Miyasato (Oracle Global Support) at Blueprint 4D 2026 (May 4, 2026), this session is a practitioner's guide to deploying PeopleSoft Search and Insights. It covers the five-step setup sequence, required roles, common failure patterns (especially the blank page problem), and community Innovator examples of real-world Insights dashboards in production.

## Key Points
- Five-step setup: Install OSD → Define Search Instance → Verify Search → Verify Insights Welcome Page → Configure Roles
- Eight distinct roles are required — missing any one causes partial failures that are hard to diagnose
- Blank Insights page is the most common issue: caused by OSD misconfiguration, firewall, IPv6, or SSL mismatch
- Fix for blank page: re-deploy dashboards via PeopleTools > Search Framework > Administration > Deploy Insights Dashboards
- Innovator examples span HCM stats, ePerformance, Change Tracking, Project Costing, and Expense dashboards

## Details
### Five-Step Deployment Sequence
The session recommends following these steps strictly in order — skipping ahead creates difficult-to-trace failures:

1. **Install OSD (OpenSearch Dashboards)**: Deploy and configure the OpenSearch Dashboards component; verify it is accessible from the app server and from the end-user browser
2. **Define Search Instance**: In PeopleSoft, configure the Search Instance to point at the OpenSearch cluster (host, port, credentials, SSL settings)
3. **Verify Search**: Run a basic search in PeopleSoft and confirm results are returned — confirms the Search Framework → OpenSearch connection is working
4. **Verify Insights Welcome Page**: Navigate to the Insights landing page in PeopleSoft PIA and confirm it loads without a blank page
5. **Configure Roles**: Assign all required roles to users; test with a non-admin user account

### Required Roles
Eight roles are required for full Search and Insights functionality. Missing any one role results in degraded behavior without a clear error message:
- Search Administrator
- Search Server
- Search Developer
- Search Query Administrator
- Insights Administrator
- Portal Administrator
- PeopleSoft User
- (Role for specific Insights content — varies by pillar)

### Common Failure: Blank Insights Page
The blank Insights Welcome Page is the most frequently reported deployment issue. Root causes in order of frequency:
1. **OSD not configured or not running**: OpenSearch Dashboards service is down or not registered in the Search Instance
2. **Firewall blocking OSD port**: The OSD port (default 5601) is blocked between the PIA server and the OSD server, or between the browser and OSD
3. **IPv6 not enabled**: Some environments have IPv6 disabled at the OS level; OSD binds to IPv6 by default in some configurations — must match OS capability
4. **SSL mismatch**: Search Instance configured with HTTPS but OSD is running HTTP (or vice versa); certificate hostname mismatch

**Fix**: Navigate to PeopleTools > Search Framework > Administration > Deploy Insights Dashboards and re-run the deployment. This re-pushes the dashboard definitions and often resolves stale or incomplete initial deployments.

### Community Innovator Examples
Real-world Insights dashboard implementations from the PeopleSoft community:
- **Cape Cod Healthcare**: HCM statistics dashboard surfacing workforce metrics
- **Collin County**: ePerformance dashboard for performance review tracking
- **Evergy**: PFC Change Tracking dashboard monitoring configuration drift
- **MedStar** (with SpearMC and Mythics): Process Improvement dashboard
- **Sarasota Memorial**: Project Costing dashboard for capital project tracking
- **Western University** (with Gideon Taylor): Expense dashboards for spend analysis

### Troubleshooting Pattern
When Search or Insights is not working, verify in this sequence:
1. Is the OpenSearch cluster running and reachable from the app server?
2. Is the Search Instance definition correct (URL, port, SSL, credentials)?
3. Are all 8 required roles assigned to the test user?
4. Is OSD accessible from the browser (not just the server)?
5. Has "Deploy Insights Dashboards" been run after any environment change?

## Related Concepts
- [[ConfiguringAIPluginsOpenSearch]] — The ML plugin configuration that extends the OpenSearch stack configured here
- [[CustomizationInsights2026]] — The Customization Insights feature that uses the Insights/OpenSearch stack this session sets up
- [[WorkCenter]] — WorkCenter V3's Embedded Insights feature depends on the Search and Insights infrastructure

## Source Excerpts
> "The blank page is almost always one of four things: OSD is not running, a firewall is blocking it, IPv6 is misconfigured, or there is an SSL mismatch. Check those four before opening a Service Request."

> "Re-deploying the Insights dashboards from PeopleTools solves more problems than it should. Make it your first fix, not your last resort."

## Log
- 2026-05-22: Page created from P-052576_-_Proactive_Tips_and_Tricks_for_deploying_Search_and_Insights_9.pdf
