---
title: Integration Approaches with Remote
deprecated: false
hidden: true
metadata:
  robots: index
---
Partners can integrate with Remote in several ways, depending on their technical preferences, product goals, and user experience requirements. This guide covers these approaches in detail.

## Software Development Kit (SDK)

A pre-built toolkit (React components and hooks) that allows partners to embed Remote workflows within their own apps without managing API endpoints or building UX from scratch.

**How it works**:

* Install the Remote SDK in your codebase.
* Use plug-and-play components for quick setup or hooks to build a custom UI while reusing Remote's business logic.
* Handles backend wiring, validation, and API communication out of the box.

**Pros**:

* Extremely fast to implement.
* Minimal backend development required.
* Token and permission management handled by Remote making this approach secure.
* Business logic and flows are automatically maintained.
* Allows alignment with your design team.

**Setbacks**:

* Some limitations in fine-grained design customization.
* Requires a React-based environment.

**Business and user experience impact**:

Ideal for partners who want fast, embedded flows with moderate UI customization and low engineering overhead.

## Magic Link

A passwordless authentication method that gives users a one-time, time-restricted URL to access a specific Remote workflow.

**How it works**:

* Generate a Magic Link and redirect the user to a Remote-hosted page.
* Typically used for lightweight, single-action workflows.
* Links are short-lived, single-use, and scoped to specific users and actions.

**Pros**:

* Very quick and lightweight to implement.
* No major integration work or credential storage needed.
* Secure by default.

**Setbacks**:

* No UI customizations.
* Not suitable for embedded or seamless in-app experiences.

**Business and user experience impact**:

Best for minimal effort setups like referrals, quick onboardings, or one-off tasks with no branding needs.

## Raw (Direct API)

Direct integration with Remote's APIs, giving partners full control over data, logic, and interface.

**How it works**:

* Build and maintain your own UI, token handling, validations, and error handling.
* Access and use any functionality exposed by the API.

**Pros**:

* Full flexibility and customizations.
* Tailored UI and custom workflows.
* Enables white-labeled experiences.

**Setbacks**:

* Long implementation time.
* High engineering and maintenance overhead.
* Manually manage API changes, compliance, and security.
* Higher risk of incorrect or inconsistent implementation.

**Business and user experience impact**:

Suitable for partners with strong engineering resources who require full control.

## Hybrid approach

A combined use of SDK, Magic Link, and/or Raw API to optimize for speed, flexibility, or customization based on workflow needs.

**How it works**:

* Mix and match approaches per use case.
* Example: Use Magic Links for quick onboarding, SDK for embedded flows, and RAW API for complex admin tasks.

**Pros**:

* Flexibility to optimize each workflow.
* Quick initial rollout with long-term customization potential.
* Supports phased integration strategies.

**Cons**:

* Increased integration and maintenance complexity.
* Requires careful planning to maintain a cohesive user journey.

**Business and user experience impact**:

Useful for partners evolving their integration over time, balancing speed and customization.

## Comparison

| Approach   | Time-to-market | Partner complexity | UI customization | Security & control | Use case                          |
| :--------- | :------------- | :----------------- | :--------------- | :----------------- | :-------------------------------- |
| SDK        | Fast           | Low - medium       | Medium - high    | High               | Embedded flows                    |
| Magic link | Very fast      | Low                | None             | High               | Hand-off, referral, single action |
| Raw API    | Slowest        | High               | Full             | Partner's end      | Full custom, white label          |
| Hybrid     | Variable       | Medium - high      | Varied           | Mixed              | Agile, phased, segmented flows    |