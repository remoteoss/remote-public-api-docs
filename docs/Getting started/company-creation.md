---
title: Company Creation
deprecated: false
hidden: true
metadata:
  robots: index
---
This guide covers the full spectrum of company creation methods available for Remote partners.

## Company creation via Partner API

For embedded partners integrating directly with Remote's API, the company creation flow begins with an authenticated API call and hands off to Remote's onboarding interface.

### How it works

* Partner makes a `POST /companies` request to the Remote API.
* On success, Remote returns a magic link. This link allows the admin to log in and complete the onboarding process in the Remote platform.
* The partner can subscribe to webhooks to track progress and prompt the customer for next steps when needed.

### Required information

* **Company details**: Full legal name, trade/DBA names, principal address.
* **Jurisdiction**: State/tribal/foreign location. Foreign companies must also specify their U.S registration state.
* **Tax info**: EIN, TINm or similar tax identifiers.
* **Beneficial ownership**: Required per U.S FinCEN regulations. Includes identifying and certifying information for beneficial owners and applicants.

### Country specific variations

* **Incorporation requirements**: Some jurisdictions may require confirmed company name, company structure, directors and secretary, articles of association, shareholder details, registered office address, bank account with KYC completed.
* **Sequencing**: In some countries, bank setup and incorporation must proceed in parallel. The banking process may require early contact due to document and KYC complexity.