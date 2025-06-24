---
title: Authentication
excerpt: >-
  This guide provides an overview of authentication options for partners
  integrating with Remote. It covers authentication methods, access scopes,
  setup requirements, and security best practices.
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

Remote offers multiple authentication flows to support a variety of integration scenarios. Partners can authenticate either as themselves (to act on behalf of companies) or on behalf of specific users (e.g., company admins or employees). Authentication tokens are scoped to ensure secure and limited access.

## Authentication Methods

### 1. Client Credentials flow

The Client Credentials flow is best suited for server-to-server communication when acting on behalf of your integration or a connected company. In this flow, the partner uses their `client_id` and `client_secret` to request access token from Remote. These tokens can then be used to authenticate requests for integration-level operations.

* Use your `client_id` and `client_secret` to receive an access token from Remote.
* This access token is valid for **1 hour**. We recommend refreshing it every 55 minutes to maintain continuity.
* To perform employee-specific actions (.. add details here of the new auth flow)
* Tokens in the above case remain valid as long as the company integration exists, even if the original authorization user is removed.

### 2. OAuth 2.0 Authorization Code flow

The Authorization Code flow is designed for cases where your application needs to act on behalf of a specific user, such as a company admin or employee. This is ideal when your integration presents Remote features in a user-facing UI, and user consent is required to access or manipulate their data.

The flow begins when a user clicks a Remote OAuth link in your app. They are redirected to Remote's login and authorization screen. Upon successful login and consent, Remote redirects the user back to your application with an authorization code, which can then be exchanged for an access token.

**Requirement**: Your application must be registered with Remote and include:

* A client ID and secret
* A valid OAuth callback URL
* A contact email for communication
* An SVG logo to brand the consent interface

This access token is scoped to the authorizing user and can be used to perform actions on their behalf within the permitted scopes.

^Q. what are these permitted scopes and do we need to mention them here?

### 3. Assertion (JWT bearer) Grant

The assertion flow is meant for partners who need to perform actions on behalf of their employees or users without requiring interactive login. This is typically used in embedded scenarios, background tasks, or automated jobs. This flow uses a signed JWT token that carries identity claims, providing a secure and flexible method for impersonation.

In this flow, the partner creates a JWTT signed with their `client_secret`, including required claims such as audience `aud`, subject `sub`, and issuer `iss`. This JWT is then submitted to the token endpoint as an assertion. If the JWT is valid and correctly formatted, Remote returns an access token scoped to the specified user.

> :information_source: JWT should be securely signed and short-lived.

### 4. Client tokens (for public endpoints)

Certain endpoints, like the Cost Calculator, do not require full authentication. These endpoints are intended for public or unauthenticated use cases and use a lighter authentication mechanism called Client Tokens.

Instead of using access token obtained through a token exchange, these requests are authenticated using a token generated from your `client_id` and `client_token`. This token is Base64 encoded and included in the Authorization header.

> :warning: **Important notes**:
>
> * Only specific endpoints are accessible via client tokens. ^maybe add a list here?^
> * Do not use this method for sensitive or private data.

### 5. Embedded Partner Credentials

Some embedded integrations allow customers to manually paste Remote-issued tokens into the partner's system. This method supports persistent access credentials and enabled impersonation of users, often using the `current_user` context.

This flow is primarily used when partners manage integrations where users cannot perform OAuth flows or where persistent tokens need to be manually shared.

> :information_source: Partner systems should log usage and changes to maintain transparency.

## Access Scopes and Permissions

Access tokens are scoped to control the level of access to Remote APIs. Partners can only access data that belongs to companies connected through their integration. Scopes define which operations a token can perform (e.g., `read:employees`, `write:contracts`).

> :information_source: **Notes**:
>
> * Scopes are assigned during the token exchange process.
> * Use the minimum necessary scopes to reduce risks.
> * Do not attempt to access data for companies or employees not linked to your integration.

## Credential Provisioning

Partners can obtain sandbox and production credentials through Remote. The provisioning process ensures the security and compliance of all integrations.

1. Request access via the Remote Developer Portal or through a manual onboarding process.
2. Complete a lead form with your integration details.
3. Accept the integration terms and conditions, after which Remote will conduct an internal review.
4. Once approved, credentials are provisioned.

## Partner vs Customer authentication

| Feature           | Partner authentication                   | Customer authentication             |
| :---------------- | :--------------------------------------- | :---------------------------------- |
| Credential origin | Issued by Remote during onboarding       | Created by customer in Remote UI    |
| Access scope      | Multiple managed companies               | One company                         |
| Permissions       | Can create and manage companies          | Limited to company-specific actions |
| Consent mechanism | Often requires OAuth from company admins | Managed directly by customer        |

## Security and auditing best practices

Security is critical in all partner integrations. Remote enforces strict standards for authentication and recommends best practices to keep systems secure at all times.

* Always store credentials in a secure backend environment. Never expose secrets in frontend, mobile, or borwser apps.
* Use access scopes to limit over-privileged tokens.
* When impersonating users (via assertion flow or embedded credentials):
  * Include identifying headers or JWT claims
  * Log all API activity
  * Use explicit consent mechanisms where possible

***

If you're unsure which flow to use or need help with your setup, contact your Remote integration partner or refer to the \[guides] for further details.