---
title: Benefits Renewal
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
This API handles the creation, management, and interaction with Benefits Renewal requests. These requests are tied to benefit groups, contracts, and renewal selections while providing a seamless way of managing benefit renewals.

## Use case: Scale benefits for global hiring

You work at a global tech company that's looking to expand its operations across multiple countries. As part of the hiring workflow, your company offers region-specific benefits such as health insurance, retirement plans, meal allowances, etc. Using the Benefits Renewal API, your company can:

* Track and manage renewal deadlines for employee benefits in different countries.
* Ensure compliance with local regulations by locking benefit tiers post-renewal.
* Provide employees with up-to-date and relevant benefit options during onboarding.

## List all benefit renewal requests

Retrieve a list of benefit renewal requests for a specific country. The HR team uses this endpoint to get an overview of upcoming renewal deadlines and benefit group details.

**Scenario**:

Your company's HR team that's based out of France uses this endpoint all active benefit renewal requests to ensure no deadlines are missed.

```json
{
  "data": {
    "company_id": "79297cfd-cf60-4cf4-a70f-ac2061d72a74",
    "benefit_renewal_requests": [
      {
        "id": "4fb72991-518e-4a5b-9b1c-65da4333daca",
        "coverage_start_date": "2024-11-12",
        "coverage_end_date": "2025-08-12",
        "renewal_selection_start_date": "2024-07-12",
        "renewal_selection_end_date": "2024-10-12",
        "renewal_selection_instructions": "Choose wisely",
        "benefit_group": {
          "id": "4fb72991-518e-4a5b-9b1c-65da4333test",
          "country_code": "FRA",
          "name": "Health"
        }
      }
    ]
  }
}
```

## Show benefit renewal request

Retrieve a list of a specific benefit renewal request, including affected employees and the current benefit tier.

**Scenario**:

Your HR specialist in Argentina needs to check the current retirement benefit tier for compliance with local laws before submitting updates.

```json
{
  "data": {
    "benefit_renewal_request": {
      "id": "4fb72991-518e-4a5b-9b1c-65da4333daca",
      "coverage_start_date": "2024-11-12",
      "coverage_end_date": "2025-08-12",
      "renewal_selection_start_date": "2024-07-12",
      "renewal_selection_end_date": "2024-10-12",
      "renewal_selection_instructions": "Choose wisely",
      "benefit_group": {
        "id": "4fb72991-518e-4a5b-9b1c-65da4333test",
        "country_code": "ARG",
        "name": "Retirement"
      },
      "number_of_affected_employees": 30,
      "current_benefit_tier": {
        "id": "163d8f6c-2440-4f45-918b-d095f9e0ef79",
        "name": "Standard Plan",
        "description": "A basic retirement plan",
        "display_cost": "$200"
      }
    }
  }
}
```

## Get schema for benefit renewal request

Retrieve the schema for selecting a benefit tier during a renewal. The schema helps dynamically populate HR forms based on available tiers.

**Scenario**:

Your company integrates this schema into their internal HR portal, enabling HR managers in Canada to select benefit tiers without the need of manual data entry.

```json
{
  "data": {
    "version": 7,
    "schema": {
      "type": "object",
      "properties": {
        "health_tier": {
          "type": "string",
          "oneOf": [
            {
              "const": "basic_plan",
              "title": "Basic Plan",
              "x-jsf-presentation": {
                "description": "Basic coverage",
                "meta": {
                  "display_cost": "$50"
                }
              }
            },
            {
              "const": "premium_plan",
              "title": "Premium Plan",
              "x-jsf-presentation": {
                "description": "Premium coverage",
                "meta": {
                  "display_cost": "$100"
                }
              }
            }
          ]
        }
      }
    }
  }
}
```

## Submit benefit renewal response

Submit the selected benefit tiers for a renewal request.

**Scenario**:

After reviewing all options, your HR team from France selects a new health insurance tier for its employees and submits it for final approval.

```json
{
  "health_tier": "premium_plan"
}
```

## Practical use cases

1. **Global compliance management**: A company uses the Remote API to maintain compliance with local benefit laws, such as locking tiers post-renewal in Brazil or providing opt-out options in the U.S.
2. **Automated HR workflows** : A company's HR portal fetches schemas dynamically using the `/schema` endpoint, ensuring forms are always up-to-date with the latest benefit tiers.
3. **Streamlined renewal approvals**: Your company's manager in Argentina track renewal deadlines and submit updates for employee retirement plans using the `/submit` endpoint, eliminating manual follow-ups.
