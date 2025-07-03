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

### Know Your Business (KYB) checks

**Purpose and timing**:

* Ensures that business clients are genuine, authorized, not prohobited or sanctioned, and presents no fraud or money laundering risk.
* These checks are mandatory in regulated sectors (finance, payroll payments, cross-border payments) but we strongly recommend going through these as it is best practice for any business partnership involving money movement or sensitive data.
* KYB is triggered when a business first attempts to engage in payments (such as hiring contractors, running payroll), or in some workflows when the first employee/contractor is invited.

**What is verified in these checks**:

* **Business identity**: Company name, registration number, address, articles of incorporation, registry extracts, etc.
* **Legal representatives**: Identity and authority of those acting on behalf of the company.
* **Ultimate Beneficial Owners (UBOs)**: Individuals with significant ownership or control (often >25%).
* **Tax IDs and bank details**: VAT, EIN, NIF, and company bank account information.
* **Business activity**: Screening to ensure the sector is permitted.
* **sanctions and watchlists**: Company and personnel are screened against global lists for sanctions, PEPs, and adverse media.
* **Website/domain validation**: Used to validate that the business has a legitimate, operational presence.
* **Proof of address**: Recent utility bill, bank statement, or insurance document to check provided address is legitimate. The documents needed to verify address must usually be less than 90 days old.
* **Authority validation**: Ensures that the account administrator has legal authority on behalf of the company. Sometimes Power of Attorney is required as well.

**Process flow and statuses**:

* KYB initiation is usually automates, with initial information taken from the registration flow.
* Submissions are reviewed by compliance analysts.
* Statuses include:
  * "Not Started"
  * "Ready": uploaded docs are ready for review
  * "In Progress": analyst is reviewing the documents
  * "Pass": approved
  * "Fail": company failed verification or became unresponsive
* Requests for additional documentation are sent by dashboard/email, and unresponsive customers may fail the process.
* Some payment providers perform separate KYB reviews in parallel for certain products. In this cases, both Remote and provider KYB checks must be passed before company activation.

**Advanced/enhanced due diligence**:

* Escalated if high risk factors are present, e.g., PEPs, complex ownership, high dollar volume, and suspicious activity.
* May require full source-of-funds audit, multi-layer UBO tracing, or notarized documents.
* Ongoing periodic review for active accounts can occur with update triggers for material changes, transactions over a threshold, or new red flags are noticed.

### Know Your Customer (KYC) checks

**Purpose and timing**:

* Identifies and verifies users—employees, contractors, or company admins tied to business accounts.
* Required before onboarding anyone as an employee or contractor (especially for payment-enabled functions).

**What is verified**:

* **Personal identity**: Legal name, date/place of birth, nationality, ID document (passport, ID card, driver's license).
* **Selfie/liveness check**: Usually through a third-party tool for biometric matching against ID.
* **Proof of address**: Utility bill or bank statement, depending on risk/country.
* **Sanctions/adverse media screening**: Checked against global criminal, sanctions, and PEP lists.
* **Special requirements**: For some high-risk or sanctioned countries, more documentation is needed, and KYC may be manually verified.

**Process and statuses**:

* Initiated via invite email or via platform for contractors and employees.
* Workflow is usually automated, but manual compliance review is triggered for mismatches, failed liveness, or documents from higher-risk places.
* The KYV team is responsible for handling exceptions, redos, and escalations.
* Contractors/employees cannot be hired or paid until KYC is passed.

### Operational insights

* KY/KYC are legal requirements for RegTech, global payroll, and payments. Even when not strictly mandated, they are a commercial best practice for fraud and risk management.
* If KYB or KYC fails, the account cannot proceed. This means that for companies, they can't hire or pay anyone, and employees/contractors cannot be onboarded.
* Both company and individual identities are periodically screened and reviewed against updated lists.
* Most requests for information are delivered through the dashboard, with reminders and notifications. Delays in document uploads or unclear answered slow down verification and account activation.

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