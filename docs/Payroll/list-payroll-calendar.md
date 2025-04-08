---
title: List Payroll Calendar
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
The List Payroll Calendar API allows you to retrieve payroll calendars associated with your organization for a specific cycle (month/year) or all EOR payroll calendars. This guide walks you through how to use these endpoints.

## Prerequisites

Before you make the endpoint call, you will need:

* **API access**: Ensure you have access to the Remote API.
* **Authentication**: An [OAuth2 token](https://developer.remote.com/docs/authorization-for-customers) for authentication.
* **Environment setup**: Either use the production URL `https://gateway.remote.com` or Remote sandbox `https://gateway.remote-sandbox.com`. We recommend using sandbox before querying live data.

## List company payroll calendars

The [List Company Payroll Calendar](https://developer.remote.com/reference/get_index_payroll_calendar#/) endpoint retrieves payroll calendar information for a specific cycle. This cycle determines the time period (e.g. November 2024) for which payroll calendars will be listed.

This endpoint has two scopes:

* `https://gateway.remote.com/employment.manage` that lets you create, read, update, and delete employments.
* `https://gateway.remote.com/employment.read` that only allows reading the employment data.

To better understand this endpoint, let's say you are managing payroll for your company and you need to review all payroll calendars for *November 2024* to ensure payroll events and schedules align with your processing deadlines. Here's how you will structure your endpoint call:

The request structure for this endpoint looks like the following:

```text
GET https://gateway.remote-sandbox.com/v1/payroll-calendars/2024-11
```

In this call,

* Your **base URL** is `https://gateway.remote-sandbox.com`. Change it to `remote.com` when you are ready for production.
* The required **cycle** for processing is `2024-11`.
* Do not forget to include a valid OAuth2 token in the authorization header.

These are the required parameters to make a successful endpoint call. You can also add optional query parameters such as `page` and `page_size`.

```text
GET https://gateway.remote-sandbox.com/v1/payroll-calendars/2024-11?page=1&page_size=10
```

A successful request returns a `200 OK` status with the requested list of payroll calendars.

```json
{
"current_page": 1,
"payroll_calendars": [
    {
    "country": {"code": "CAN"},
          "owned_by_remote": true,
          "cycle_frequency": "bi-monthly"
          "cycles": [
	          {
	            "start_date": "YYYY-MM-DD",
	            "end_date": "YYYY-MM-DD",
	            "input_cutoff_date": "YYYY-MM-DD",
	            "employee_inclusion_cutoff_date": "YYYY-MM-DD",
              "payment_date": "YYYY-MM-DD"
            }
            ...
          ]
    },
    ...
],
"total_count": 1,
"total_pages": 10
}
```

Here's what each parameter indicates:

* `current_page`: the current page of all the `total_pages`.
* `payroll_calendars`:
  * `code`: code of a supported country on Remote.
  * `owned_by_remote`: a flag that indicates whether the payroll is owned by remote or not.
  * `cycle_frequency`: the frequency at which the payroll calendar is run.
  * `cycles`: refer to the frequency of payroll run in the month passed in the request.
  * `start_date`: the start date of this payroll cycle.
  * `end_date`: the end date of this payroll cycle.
  * `input_cutoff_date`: the last date to accept data for the payroll.
  * `employee_inclusion_cutoff_date`: the date that marks which employees to include in the payroll run. Employees added after this date will not be included.
  * `payment_date`: the scheduled date on which payments are disbursed.
* `total_count`: the total number of records
* `total_pages`: the total number of pages to go through

## List EOR payroll calendars

The [List EOR Payroll Calendar](https://developer.remote.com/reference/get_index_eor_payroll_calendar#/) endpoint allows partners to retrieve generic payroll schedule information for countries where Remote is the Employer of Record (EOR), regardless of whether the employer has employees onboarded in those regions.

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

## Troubleshooting

* `401` Unauthorized: This error occurs when the API call has a missing or invalid OAuth2 token. To fix this, verify that you have a valid token and that it is included in the authorization header.
* `404` Not Found: This error occurs if there are no payroll calendars found for the provided cycle. If you are sure this shouldn't be the case, double-check that you provided the correct cycle.
* `422` Unprocessable Entity: This error occurs when the request body has incorrect request parameters, which in this case means incorrect cycle format, or invalid page and page size. To fix this error, try fixing the cycle format to `YYYY-MM` and verify whether `page` and `page_size` are integers.