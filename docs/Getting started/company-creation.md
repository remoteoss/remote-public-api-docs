---
title: Company Creation
deprecated: false
hidden: true
metadata:
  robots: index
---
This guide provides a comprehensive overview of how companies are created in Remote through various partner-led and customer-driven flows. But before we jump into the different approaches, let's understand a few important concepts.

## Default legal entity and API behavior

### Default legal entity

* When a company has only one legal entity, that entity is automatically set as default.
* If a company expands into a new country and adds another legal entity, Remote reassigns the default based on the main country of operation.
* The default legal entity determines onboarding flows and billing behavior. If a default entity does not exist for the main country, Remote will create one using the company's information.

### API support

* Remote's API supports the creation of companies and (where applicable) their associates legal entities.
* When using the API, default entity setup is automated.
* Most current onboarding workflows rely on the default legal entity, but support for entity-specific operations is growing.
* Employment and billing API endpoints use the default entity unless a specific one is defined.

## Compliance, activation, and risk checks

### Required fields for company activation

To activate a company, the following fields are required:

* Legal company name and any trade/DBA names
* Principal place of business or head office address
* Country and jurisdiction of formation
* First state of registration (for U.S-based foreign entities)
* Tax ID (EIN, TIN, VAT, etc.)
* Industry
* Taxpayer type (corporate, partnership, etc.)
* Company bank details (for payroll/funding)
* Details of beneficial owners (those with significant control)
* Details of company applicants or founders (e.g. required for FinCEN)
* And in some jurisdictions, providing directors, company secretary, share structure, registered address, articles of association are required as well

### Compliance logic

* After submission, the entity enters "pending" state.
* Activation of the company the depends on passing KYB/KYC and compliance checks. These checks may requires:
  * Document uploads: passport, licenses, proof of address, etc.
  * Completion of internal onboarding checklists
  * Wet/e-signatures and notorization in some jurisdictions
* Certain products require manual review or customer success approval before the entity becomes "active".

### Fraud prevention and credit risk

Remote performs fraud and credit checks during and after company creation. These checks may flag synthetic identities, inconsistent or unverified information, or falsified documents.

Companies in high-risk industries or with politically exposed persons (PEPs) may undergo Enhanced Due Diligence (EDD). EDD may include requests for source of funds, declarations about controlling person, and multi-layered ownership verification. Failure to pass credit risk checks may delay or block activation.

> Entities that do not pass fraud or credit risk evaluation cannot access full Remote services or onboard employees.

## Testing and sandbox

...

## General edge cases

* **Duplicate checks**:
  * Companies with a tax ID (EIN, VAT) or email domain that already exists in Remote will be blocked from creation.
  * If no public pre-check exists, partners need to handle company creation errors before proceeding.
* **Role limitations**:
  * A company may only have one Company Owner, in which case all other users must be manually invited.
  * Custom roles must be configured after setup.
* **Jurisdiction logic**:
  * A company's jurisdiction determines onboarding requirements, supported documents, and product eligibility. Please verify this information before proceeding.
* **Signup source tracking**:
  * Remote tracks the signup source for all company accounts. This is used for attribution (e.g., referral, partner-generated), marketplace access and eligibility, and revenue and partner performance reporting.

***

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