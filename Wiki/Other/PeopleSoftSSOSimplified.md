---
title: PeopleSoft SSO Simplified — Under 30 Minutes, No Code Changes
created: 2026-05-22
updated: 2026-05-22
source: PeopleSoft-SSO-Simplified_27.pdf
tags: [other, sso, security, identity, peoplesoft, ssogen, blueprint4d]
---

# PeopleSoft SSO Simplified — Under 30 Minutes, No Code Changes

## Summary
Presented by Raj Mareddi (SSOGEN Corporation), this session covers a web-tier connector pattern for enabling Single Sign-On (SSO) and MFA for PeopleSoft without application code changes or PeopleSoft customizations. The SSOGEN connector sits at the web tier, intercepts authentication, and injects the authenticated identity into PeopleSoft's existing SignOn PeopleCode function — all within a 30-minute proof of concept.

## Key Points
- Pattern: web-tier connector intercepts requests before they reach PeopleSoft; no PeopleSoft code changes required
- Supported Identity Providers: Azure AD, Okta, Ping Identity, ADFS, Shibboleth
- MFA is handled entirely by the IdP — PeopleSoft sees only the post-authentication assertion
- PS_TOKEN risk: improperly implemented SSO can expose long-lived session tokens — must be handled correctly
- Header injection vulnerability: if the web tier does not validate the assertion before injecting headers, an attacker can forge identity headers
- Five-step fast implementation: IdP → Connector → WebProfile → SignOn Function → Test

## Details
### The Web-Tier Connector Pattern
Traditional PeopleSoft SSO requires integrating at the application level — modifying the PeopleSoft web profile, configuring SAML or OIDC inside PeopleSoft, and sometimes writing custom SignOn PeopleCode. The web-tier connector pattern moves all of this to the reverse proxy / web server layer:

1. User hits the PeopleSoft URL
2. The web-tier connector (SSOGEN) intercepts and redirects to the IdP
3. The IdP authenticates (username, password, MFA) and returns a SAML assertion or OIDC token
4. The connector validates the assertion and injects the authenticated user identity as an HTTP header
5. PeopleSoft's existing SignOn PeopleCode reads the header and establishes the session

PeopleSoft itself never sees the credentials — it only sees the trusted header from the connector.

### Supported Identity Providers
- **Azure AD / Entra ID**: SAML 2.0 and OIDC
- **Okta**: SAML 2.0 and OIDC
- **Ping Identity**: SAML 2.0
- **ADFS** (Active Directory Federation Services): SAML 2.0, WS-Federation
- **Shibboleth**: SAML 2.0 (common in higher education)

### Security Risks to Address
**PS_TOKEN risk**: PeopleSoft's PS_TOKEN is a session cookie with a configurable lifetime. In some SSO implementations, PS_TOKENs are issued with excessively long expiry or without proper invalidation on logout. Best practice: configure PS_TOKEN expiry to match the IdP session lifetime and force invalidation on IdP logout.

**Header injection vulnerability**: The connector must validate the IdP assertion cryptographically before injecting the identity header into the PeopleSoft request. If validation is skipped or incomplete, an attacker who can reach the PeopleSoft web server directly (bypassing the connector) can forge any identity by sending a crafted HTTP header.

Mitigation: Ensure the PeopleSoft web server only accepts requests from the connector host (not directly from the internet), and the connector only injects headers after cryptographic validation of the IdP assertion.

### Five-Step Fast Implementation
1. **Configure IdP**: Register PeopleSoft as a Service Provider in the IdP; export the IdP metadata
2. **Install and configure SSOGEN connector**: Deploy on the web tier; configure the IdP metadata and assertion mapping
3. **Update WebProfile**: In PeopleSoft, configure the WebProfile to enable the SSO SignOn function and set the trusted header name
4. **Enable SignOn Function**: Activate the custom SignOn PeopleCode that reads the trusted header and maps to a PeopleSoft OPRID
5. **Test**: Verify end-to-end SSO and MFA flow with a test user; confirm logout and session expiry behavior

The session claims a proof of concept can be completed in under 30 minutes in a test environment where the IdP is already configured.

## Related Concepts
- [[DesignFirstOCIEnvironment]] — OCI IAM and Bastion Service provide the network security layer that the SSO connector operates within
- [[PeopleSoftEnergizerBunny]] — Security is a named PeopleSoft investment area; SSO modernization is part of this theme
- [[MyOracleSupportPortal]] — MOS authentication uses Oracle SSO separately from PeopleSoft SSO — distinct systems

## Source Excerpts
> "You don't touch a line of PeopleSoft code. The connector handles the IdP, the assertion, and the header injection. PeopleSoft just trusts the header."

> "PS_TOKEN is the risk nobody talks about until after the breach. Set the expiry. Enforce logout. Treat it like a session cookie, not a credential."

## Log
- 2026-05-22: Page created from PeopleSoft-SSO-Simplified_27.pdf
