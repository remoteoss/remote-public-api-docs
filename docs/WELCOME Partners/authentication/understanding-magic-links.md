---
title: Understanding Magic Links
deprecated: false
hidden: true
metadata:
  robots: index
---
\[for easha]: topics to cover in this guide:

* SDK vs. Magic Link vs Raw vs. hybrid
  * What are the differences and trade-offs?"

***

## Overview

Magic links are unique, time-limited URLs that authenticate a user and take them directly to a specific page or action within Remote without requiring password.

Partners can use Magic Links to redirect to redirect users into Remote for tasks such as onboarding employees, or syncing data, eliminating the need for complex OAuth flows or deep API integrations. These links are single-use and expire shortly after creation to ensure security.

## Prerequisites

Partners need to ensure the following criteria is met before they can use magic links.

* Every external user must have a matching user in Remote.
* The company is created.

## Core Benefits

* **Frictionless access**: Users don't need to remember passwords or create new accounts, reducing barriers to entry and support overhead.
* **Faster time to value**: Magic links accelerate onboarding and engagement, especially in referral or embedded flows.
* **Minimal development effort**: With a valid magic link, there is no need to implement full OAuth or user management flows.
* **Higher conversion rates**: One-click access improves user engagement and authorization completion rates.
* **Secure by design**: Magic links are time bound, single-use, and scoped to a specific context, minimizing misuse risks.

## When to use Magic Links

* **Embedded partner flows**: Partners can use magic links to give their users access to Remote features without requiring SSO or user account provisioning.
* **Referral flows**: Partners referring new customers can generate magic links that tie the onboarding session to the referring source, ensuring accurate tracking and attribution.

## How it works

1. Partner requests or generates a magic link for a specific user and action.
2. The link is shared with the user, usually via email or an in-app interface.
3. The user then clicks the link, which authenticates them and redirects them to the designation workflow in Remote.
4. The system ties the session to both the user and the originating partner for audit, attribution, and control.

> :information_source: **Important**: A company must already be created in Remote and have received a `201` response before a magic link can be generated.

To learn more about how Magic links work and can be generated, please refer to [this guide](https://developer.remote.com/docs/magic-links-for-passwordless-login#/).

## Special considerations

### Commercial eligibility

Magic links are usually reserved for partners with a commercial or revenue-sharing agreement with Remote. This ensures the features align with mutual business goals an prevents data leakage.

### Security considerations

* Magic links are valid for **3 minutes** and are **single-use**.
* If the user is already logged in as another user, that session will be terminated upon using the magic link.
* Clicking the magic link generation button again invalidates the previous link for a user.
* Magic link usage must be logged and auditable.

### Integration requirements

* Magic links can only be used once a user ad company exist in Remote database.

### User experience

* Ensure the magic link flow clearly communicates what action is being performed.
* Handle scenarios like expired or misrouted links gracefully with helpful error messaging.
* Be transparent about the temporary access granted via the link to reduce user confusion or mistrust.

## Known limitations and edge cases

* If a user is already logged in, magic link authentication will be skipped.
* If logged in as a different user, the system logs them out before continuing with the magic link session.
* EOR employees cannot be assigned as company managers, as this would incorrectly grant them full admin access.
* Not all partners are granted access to magic links by default. Remote evaluates eligibility based on risk, technical alignment, and business goals. Please reach out to your Remote integration partner for details.

## Frequently asked questions

### How do magic links work for admins?

Admins can use magic link to access Remote directly. The can also log in using the "reset password" flow, which won't affect magic link access. For example, admins integrated via partner platform can still enter through their SSO.

### How do magic links work for EOR employees?

Any EOR employee that has the `invited` or `active` state is eligible for magic links login. The magic links creation method and usage remain the same for an EOR employee.

### How does magic link authentication work technically?

It provides a temporary, tokenized login session. If no other session is active, the user is logged in directly. If another user is logged in, that session will end.