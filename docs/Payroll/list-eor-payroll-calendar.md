---
title: List EOR Payroll Calendar
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

Remote offers a [List Company Payroll Calendar](https://developer.remote.com/docs/list-payroll-calendar#/) endpoint that returns all payroll calendars associated with a company for a specific payroll cycle. However, there is a need to support a broader use case allowing partners to retrieve generic payroll schedule information for all countries where Remote is the Employer of Record (EOR).

The [List EOR Payroll Calendar](https://developer.remote.com/reference/get_index_eor_payroll_calendar#/) endpoint enables partners to get a list of all payroll calendars in Remote's EOR regions regardless of whether the employer has employees onboarded in those regions. The table below breaks down the difference between these two endpoints.

| Feature | List EOR Payroll Calendar | List Company Payroll Calendar |
| :------ | :------------------------ | :---------------------------- |
|         |                           |                               |
|         |                           |                               |

<br />

**Use case**: This endpoint is for you if you want to inform employers about payroll schedules about a region before they start onboarding employees there, enabling partners to offer proactive guidance and planning support to their users.

> :information_source: This endpoint does not support the refresh token authorization flow.

To get the list of all active EOR payroll calendars, you need to request for an access token through [client credentials authorization flow](https://developer.remote.com/docs/client-credentials-flow-for-partners#/). Once you have a token, call the [List EOR Payroll Calendar](https://developer.remote.com/reference/get_index_eor_payroll_calendar#/) endpoint to get a similar response:

```json
{
  "current_page": 1,
  "payroll_calendars": [
    {
      "country": {
        "alpha_2_code": "PT",
        "code": "PRT",
        "country_subdivisions": [
          {
            "code": "PT-06",
            "name": "Coimbra",
            "subdivision_type": "District"
          },
          {
            "code": "PT-11",
            "name": "Lisboa",
            "subdivision_type": "District"
          }
        ],
        "name": "Portugal",
        "region": "Europe",
        "subregion": "Southern Europe",
        "supported_json_schemas": [
          "additional_documents",
          "address_details",
          "administrative_details",
          "employment-basic-information",
          "bank_account_details",
          "contract_details",
          "emergency_contact"
        ]
      },
      "cycle_frequency": "monthly",
      "cycles": [
        {
          "employee_inclusion_cutoff_date": "2021-01-20",
          "end_date": "2021-01-31",
          "input_cutoff_date": "2021-01-15",
          "payment_date": "2021-01-25",
          "start_date": "2021-01-01"
        }
      ],
      "id": "8f7d9b2e-3a1c-4f5d-9e8b-7c6d5a4b3f2e"
    }
  ],
  "total_count": 1,
  "total_pages": 1
}
```

In this response, you have country information, region information, payroll cycle frequency, and the payroll cycle schedule in detail.