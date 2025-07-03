---
title: Company Creation Approaches
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

### Company creation via partner API

Partners can create companies via the `POST /companies` endpoint. A successful call returns a `201 Created` response and a magic link for the admin to complete onboarding in Remote.

Required data includes:

* Legal name and trade/DBA names
* Jurisdiction of formation and main country
* Tax ID and bank details
* Beneficial owners and applicant details
* Country-specific items: directors, shareholding, registered address, etc.
* Some markets require incorporation checklists, notarized documents, and KYC-verified bank accounts.
* In certain countries, incorporation and banking can proceed in parallel, but banking steps often take longer.

#### Role assignment

* No dedicated "partner" role exists. The assigned user is provisioned as an employer.
* Access control can be managed using `assigned_role` and `default_user_role` fields.

#### Monitoring and webhooks

Partners can monitor key onboarding steps using webhooks. The details of these webhooks and when they are triggered is explained in the chart below.

// add webhooks chart here

After creation, the company enters a "pending" state until KYB/KYC is complete. In this time, admins can upload documents, configure webhooks, and import employee data.

### Self service web app (UI) flow

Customers can directly create a company through the [Remote UI](https://employ.remote.com/sign-up). They need to:

1. Enter work email and set a password.
2. Confirm email via link.
3. Accept Remote's terms and conditions.
4. Enter company information (name, tax ID, country, currency, etc.).

Upon this request, Remote creates the company profile and sends a welcome email. The registrant becomes the **Company Owner** and can now add additional users by inviting them manually.

#### Special considerations

* Duplicate EINs block company creation.
* Country-specific compliance questions may be presented during onboarding.
* Multi-entity companies may face entity-specific constraints.
* Access to Remote platform is restricted until verification is complete.

### Referral or co-branded landing page flow

Partners may provide a co-branded or referral link to customers. Customers follow the same self-service signup path, but the signup source is logged as a referral.

#### Special considerations

* Attribution may be missed if the customer uses the wrong link.
* Some referral programs require Remote or partner teams to follow up manually.
* All standard onboarding and compliance steps apply in this approach as well.

### Special referaal paths

In cases where customers discover Remote via the partner marketplace or redeem perks from within their dashboard, the following happens:

* Signups are logged for attribution.
* Access to certain offers is gated by role (Owner, Super admin, or a custom role with permission).
* In some cases, a partner may need to assist the customer manually to complete onboarding.

For sandbox access, staging credential, or implementation support, please contact your Remote integration partner.