---
title: Create Employment
deprecated: false
hidden: true
metadata:
  robots: index
---
The sandbox environment provides dedicated endpoints for creating and updating employments. These endpoints allow you to test:

* Time off balances
* Offboarding processes
* Probation period-related features

> :information_source: These endpoints are only available in sandbox and will return a `404 Not Found` if used outside this environment.

## Create employment

The [Create employment](https://developer.remote.com/reference/post_create_employment#/) endpoint allows you to create employments without `provisional_start_date` validation. Specifically, it enables the creation of employments where the `provisional_start_date` is in the past.

To create a new employment in sandbox, provide:

* `country_code`: Specifies the country in which the employment is created.
* `basic_information`: Specifies an object containing employee's basic details.
  * When using this field, other root-level fields such as `full_name`, `personal_email`, `job_title`, `provisional_start_date`, and `seniority_date` are ignored.
  * Properties may vary by country, so it is advised to call the [show form schema](https://developer.remote.com/reference/get_show_form_country#/) endpoint with `country_code` and `employment_basic_information` as params to get a list of required properties.

You can also provide a few optional parameters as well.

* `type`: Specifies the type of employment. Possible values are `employee` and `contractor`.
* `external_id`: A unique reference code linking the employment record to external systems. Defaults to `null` if no value is provided.

The response of this request looks like:

```json
{
  "data": {
    "employment": {
      "basic_information": {
        "email": "jane@smith.com",
        "has_seniority_date": "no",
        "job_title": "Engineer",
        "name": "Jane Smith",
        "provisional_start_date": "2022-07-10"
      },
      "company_id": "20a72f86-company-id-20a72f86",
      "country_code": "AUS",
      "created_at": "2021-07-15T18:18:17Z",
      "employment_lifecycle_stage": "employment_creation",
      "full_name": "Jane Smith",
      "id": "663e0b79-c893-45ff-a1b2-f6dcabc098b5",
      "job_title": "Engineer",
      "personal_email": "jane@smith.com",
      "provisional_start_date": "2022-07-10",
      "type": "employee",
      "updated_at": "2021-07-15T18:18:17Z"
    }
  }
}
```

To understand more about the request and response parameters, please refer to [employment lifecycle](https://developer.remote.com/docs/employment-lifecycle-stages#/) guide.

## Update employment

The [Update employment](https://developer.remote.com/reference/patch_update_employment-3#/) endpoint updates an existing employment, primarily for testing different employment states in the sandbox environment.

To update an employment, you need to provide the following parameters in the request:

* `employment_id`: The unique identifier of the employment record that needs to be updated. This ID is the `id` returned when an employment is created.
* `status`: Refers to the new status of employment. Possible values are: `active`, `created`, `created_awaiting_reserve`, `created_reserve_paid`, `initiated`, `invited`, `pending`, `review`, `archived`, `deleted`.

> :information_source: In sandbox, you can only update the employment status of an employee.

The response of this API call will be a detailed breakdown of the employment record along with the change in status.

```json
{
  "data": {
    "employment": {
      "address_details": {},
      "administrative_details": {},
      "bank_account_details": [],
      "basic_information": {},
      "billing_address_details": {},
      "company_id": "e31adae1-company-id-af5fba7dd803",
      "contract_details": {},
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
      "created_at": "2021-11-11T18:44:39",
      "eligible_for_onboarding_cancellation": true,
      "emergency_contact_details": {},
      "employment_lifecycle_stage": "employee_self_enrollment",
      "files": [],
      "full_name": "Jane Smith",
      "id": "20a72f86-employment-id-9e4942a902ff",
      "job_title": "Engineer",
      "manager": "John Doe",
      "manager_email": "john.doe@company.com",
      "manager_employment_id": "20a72f86-employment-id-9e4942a902ff",
      "onboarding_tasks": {
        "address_details": {
          "description": "Primary residence.",
          "status": "completed"
        },
        "administrative_details": {
          "description": "Information we need for tax purposes.",
          "status": "completed"
        },
        "bank_account_details": {
          "description": "Bank account used for receiving salary payments.",
          "status": "completed"
        },
        "billing_address_details": {
          "description": "Address associated with the employee's bank account.",
          "status": "completed"
        },
        "contract_details": {
          "description": "Employee-specific details for their employment agreement.",
          "status": "completed"
        },
        "emergency_contact_details": {
          "description": "Who should be called in an emergency.",
          "status": "completed"
        },
        "employment_document_details": {
          "description": "We need some additional documents.",
          "status": "pending"
        },
        "personal_details": {
          "description": "Personal details, such as name and date of birth.",
          "status": "completed"
        },
        "pricing_plan_details": {
          "description": "How often Remote will bill employers for management fees.",
          "status": "completed"
        }
      },
      "personal_details": {},
      "personal_email": "jane@smith.com",
      "pricing_plan_details": {
        "frequency": "annually"
      },
      "provisional_start_date": "2021-07-03",
      "status": "created",
      "type": "employee",
      "updated_at": "2021-07-15T18:18:17Z",
      "user_status": "active",
      "work_email": "jane.smith@company.com"
    }
  }
}
```