---
title: Onboarding an EOR employee
excerpt: >-
  This file contains consolidated archived text gathered from the previous
  version of the guides "Onboarding an EOR employee" and "Onboarding
  employment". Keeping it here temporarily for facts-checking and transparency.
deprecated: false
hidden: true
metadata:
  robots: index
---
# Onboarding an EOR employee

## Overview

In this guide, you will learn how to:

* Create an employment

* Send employment data

* Advance the employment through the onboarding process

* Invite the new hire

# Before you get started

Before you get started, ensure that you:

* Are familiar with how to create an employment. If you’re not familiar with how to create an employment, you can [follow this guide to create your first company and first employment](https://www.notion.so/How-to-create-your-first-company-and-employment-a21d8dc07ddd407cbbacb825f318b305?pvs=21).
* [Have received company consent to act on their behalf](https://www.notion.so/a6bb98bb1d814f85a9b8a9686ef4ba6a?pvs=21). You will need a company-scoped access token to create and manage employments.

# Creating your employment

## Checking if your desired country is supported

You can check which countries are supported by the Remote API using the [list countries endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Countries/operation/get_supported_country):

```bash
$ curl --location \
       --request GET \
       --header 'Authorization: Bearer eyJraWQ...' \
       'https://gateway.remote-sandbox.com/eor/v1/countries'
```

<aside>
  ℹ️ When you’re ready to release your integration, replace the domain with `https://gateway.remote.com`.
</aside>

<aside>
  ℹ️ This will provide you with a list of countries we support, along with their country codes. You will be asked to provide the “country code” for the employment when creating the employment below.
</aside>

If your desired country is not supported, you can reach out to your Remote contact or email [api-support@remote.com](mailto:api-support@remote.com) to let us know of your interest to hire in your country of choice.

## Starting with the Basic Information

First, you will need to provide the employment “basic information”. The Remote API asks for this information for every supported country. As the payload might be different from country to country, you will have to look up the expected payload.

### Using JSON Schemas for the expected payload

The Remote API uses JSON schemas to define the expected basic information payload. You can use the [show form schema endpoint](https://gateway.remote.com/eor/v1/docs/openapi.html#tag/Countries/operation/get_show_form_country) to get the `employment_basic_information` JSON schema for your country of choice. Looking at the API documentation, you can see that there are two parameters expected, `country_code` and `form`:

```
GET https://gateway.remote-sandbox.com/v1/countries/{country_code}/{form}
```

The employment in this guide is located in Canada, so you have to use Canada’s `{country_code}` to make this request. The `{form}` will be `employment_basic_information`.

To get the `country_code` of a country, make a request to the [supported countries endpoint as shown above](https://www.notion.so/Onboarding-an-employee-7a796ef9be234136b2e7bbd622b2ef59?pvs=21). You’ll see that the `country_code` for Canada is `CAN`.

You’re now ready to make the request:

```bash
$ curl --location \
       --header 'Authorization: Bearer eyJraWQiO...' \
       --request GET 'https://gateway.remote-sandbox.com/v1/countries/CAN/employment_basic_information'
```

You can then use the resulting JSON Schema to know which fields are required, their labels, descriptions, and validation rules.

<aside>
  ⚠️ Getting used to [JSON schemas](https://json-schema.org/) can take time. And because the schemas for employment data are dynamic, we **highly recommend building your UI Forms dynamically** when using the Remote API in production.

  Head over to the [How JSON Schemas Work](https://www.notion.so/How-JSON-Schemas-Work-45d7da2b6c4f43168a85450e360bbd9f?pvs=21) guide to learn more.
</aside>

### Basic Information constraints

**Understanding`provisional_start_date` validations**

Although JSON Schemas have validation rules for each field, the field `provisional_start_date` does not include all the validation rules because some are too complex to be described in a JSON schema. As such, some validations are only available through the API, when calling the [create employment endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Employments/operation/post_create_employment). The JSON Schema for this field looks similar to the following:

```json
{
  "title": "Provisional start date",
  "format": "date",
  "x-jsf-presentation": {
    "inputType": "date",
    "meta": { "mot": 3 },
    "minDate": "2023-09-23"
    }
  }
}
```

Here’s an explanation for each of those validations:

* Minimum Onboarding Time (MOT): For every supported country, there's a minimum amount of working days Remote needs to effectively onboard an employee before their start date. For example, if today is Sept 19 and the MOT is 3 days, then the selected date needs to be Sept 23 or after. This is included in the JSON Schema as above.
* Weekends: In some countries, the start date cannot be on a weekend. Additionally, weekends are not the same worldwide. For example, [some countries consider Sunday a working day](https://en.wikipedia.org/wiki/Workweek_and_weekend). This is not included in the JSON Schema yet.
* Holidays: In some countries, the start date cannot be on a national holiday. This is not included in the JSON Schema yet.
* Arbitrary days: In some countries, certain days are not allowed. For example, the day before Christmas or New Year’s Eve. This is not included in the JSON Schema yet.

The Remote API validates all the rules above per country. If you send a POST or PATCH to `/employments` with a date that doesn’t comply with all the rules above, the API will return an error, explaining the reason behind it.

* As a visual example, this is how the field looks like in the Remote Platform.\
  ![Untitled](https://images.ctfassets.net/dlbjkw4rng8s/66Efob2EPm5ReD7E02Th4F/253f94ca83fddf77b8abfde92a0a27a4/image.png)
  ![Untitled](https://images.ctfassets.net/dlbjkw4rng8s/GfB0eVmGkej87BLs7tQUQ/615a314e57e628ab1e88b5685eeae44f/image.png)
  **UI enhancements:** (coming soon to JSON Schemas). The following features are not included in the JSON Schema. We plan to include it until Q4 2023.
  * The “Learn more” text in the description.
  * The additional text “Good to Know”

<aside>
  ℹ️ Enhancements are in progress for `provisional_start_date` validations. Remote plans to add all the validations described above to the JSON Schema in Q4 2023.
</aside>

**Validation flow:** It’s common for the Customer to take multiple days to finish the Employee Onboarding flow. You can use the `meta.mot` number to implement an “expiration system” that notifies your Customer if the start date is no longer valid. For example: Imagine the MOT is 2 days, today is Monday and they selected the start date for Friday. The days have passed and now it’s Thursday but the customer hasn’t finished the flow yet. The start date is no longer valid, so could automatically notify your Customer about it.

### Sending the Basic Information to Remote

With the JSON schema describing the basic information, you can submit the data using the [create employment endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Employments/operation/post_create_employment).

Start by sending a `POST` request to `https://gateway.remote-sandbox.com/v1/employments`. The employment you create will be assigned to the **company-scoped access token** of the company you would like to create this employment. Here’s how you can build the request:

* Include the `Authorization` header with a valid company-scoped access token.
* Include the `Content-Type: application/json` header to indicate the format of the submitted data.
* Send the required fields encoded in JSON format. Ensure that the `country_code` you’re using is a supported country using the [list countries endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Countries/operation/get_supported_country).

The basic information data should be sent through the **basic\_information** object:

```bash
$ curl --location \
     --request POST 'https://gateway.remote-sandbox.com/v1/employments' \
     --header 'Authorization: Bearer eyJraWQiO...' \
     --header 'Content-Type: application/json' \
     --data-raw '{
    "country_code": "CAN",
    **"basic_information": {
      "name": "Bob Remote",
      "job_title": "Senior Graphic Designer",
      "email": "bob.remote@example.com",
      "provisional_start_date": "2023-05-05",
      "has_seniority_date": "no"
    },**
    "type": "employee"
    }'
```

**Being deprecated:** Currently, you can also send the basic information data using the root fields, but that’s will soon be deprecated in favor of `basic_information`.

```bash
$ curl --location \
     --request POST 'https://gateway.remote-sandbox.com/v1/employments' \
     --header 'Authorization: Bearer eyJraWQiO...' \
     --header 'Content-Type: application/json' \
     --data-raw '{
    "country_code": "CAN",
    "type": "employee",
    // vvv BEING DEPRECATED vvv
   **** "**full_name**": "Bob Remote",
    "**job_title**": "Senior Graphic Designer",
    "**personal_email**": "bob.remote@example.com",
    "**provisional_start_date**": "2023-05-05",
****    }'
```

The basic\_information object also includes some dynamic fields depending on the country, such as `has_seniority_date`. That’s why using JSON Schemas will be crucial here, to ensure each country has its own dynamic required data.

**Email tips:\
-** For the email parameter, in the Sandbox environment, we recommend setting an email address that is unique and can receive emails, so that you can verify that the employee receives the email as you’d expect\*\*:\*\*

* If you’re using a GMail/GSuite or Outlook email address, you can append custom text to your email address with `+randomtext` to make it unique, but still go to the same inbox. For example, if your company email is `bob@example.com`, you could do `bob+1@example.com` to make it a unique email address, but still have all emails go to your inbox. This is a useful email testing strategy.

<aside>
  ℹ️ If your company-scoped access token has expired, follow the [Refresh Token Flow](https://www.notion.so/Refresh-Token-Flow-7ce74a665fcd4106b8943a0e1d6fd6cf?pvs=21) to obtain a new valid token. You will receive an `Unauthorized` response if it’s expired.
</aside>

### Parsing the response

* (Click to expand) Here’s an example response you will receive
  ```json
  {
      "data": {
          "employment": {
              "basic_information": {
                "name": "Bob Remote",
                "job_title": "Senior Graphic Designer",
                "email": "bob.remote@example.com",
                "provisional_start_date": "2023-05-05",
                "has_seniority_date": "no",
              }
              "company_id": "9e88cdac-4e57-46ca-a5a8-580150935cd8",
              "country_code": "CAN",
              "created_at": "2023-02-16T07:30:55",
              "employment_lifecycle_stage": "employment_creation",
              "id": "9fb23136-bb7c-488a-b5dc-37d3b7c9033b",
              "type": "employee",
              "updated_at": "2023-02-16T07:30:56"
          }
      }
  }
  ```

The employment was created successfully. Most of the response you receive is equivalent to the data you provided, except for one: `employment_lifecycle_stage`. This field will be important for moving this employment through the different stages of employment. [You can read more about the individual stages here](https://www.notion.so/Employment-Lifecycle-Stages-b315e45ce122402488b715fd8ac91258?pvs=21). We will also make use of `employment_lifecycle_stage` throughout this guide.

Now that we have an employment, we can get started with its onboarding. **Take note of the employment ID,`9fb23136-bb7c-488a-b5dc-37d3b7c9033b`, we’re going to need it later.**

# Providing employment details

Before the person you’re hiring can be invited to Remote, you will need to provide some information about this employment.

When you create an employment, its  `employment_lifecycle_stage` is `"employment_creation"`. We want to get to the next stage, which is `employment_self_enrollment`. The [update employment endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Employments/operation/patch_update_employment) accepts diverse employment-specific data in its request body.

You’ll need to provide the following details before the next stage to invite the employee:

* `contract_details`
* `pricing_plan_details`

The API documentation gives you details on what’s needed for these two fields. For example, the `contract_details`:

> *Contract information. As its fields vary depending on the country, you must query the Show form schema endpoint passing the country code and contract\_details as path parameters.*

## Fetching the necessary JSON schemas

In the same way we did above to fetch the JSON Schemas for the `employment_basic_information`, we’ll do the same for `contract_details`.

You’re now ready to make the request:

```bash
$ curl --location \
     --request GET 'https://gateway.remote-sandbox.com/v1/countries/CAN/contract_details' \
     --header 'Authorization: Bearer eyJraWQiO...' \
```

You’ll receive a JSON schema as a result, similar to how we did above with the basic information.

Make sure to do the same for `pricing_plan_details`.

## Updating the employment with the necessary details

With the `contract_details` and `pricing_plan_details` JSON Schemas handy, you’re ready to call the [update employment endpoint](https://gateway.remote.com/v1/docs/openapi.html#tag/Employments/operation/patch_update_employment) to set the necessary details.

In order to update the employment, you will need to send a `PATCH` request to `/v1/employments/{id}`. Replace the `{id}`  with the ID you got for this employment during the employment creation step (for the employment created in this guide, it was `9fb23136-bb7c-488a-b5dc-37d3b7c9033b`):

* Include the `Authorization` header with a valid company-scoped access token.
* Include the `Content-Type: application/json` header to indicate the format of the submitted data.
* Send the fields you’d like to update encoded in JSON format.

### Request example

Here’s an example of what details you may be setting for your employment. **Keep in mind that every country has a different fields and they change over time,** so yours might look different than the example here\*\*:\*\*

* Example
  ```bash
  $ curl --location --request PATCH 'https://gateway.remote-sandbox.com//v1/employments/9fb23136-bb7c-488a-b5dc-37d3b7c9033b??actions=no_invite' \
       --header 'Authorization: Bearer eyJhbGci...' \
       --header 'Content-Type: application/json' \
       --data-raw '{
      "contract_details": {
          "available_pto": 33,
          "annual_gross_salary": 100000,
          "benefits": {
              "employee_assistance_program": "no",
              "health": "Basic - Employee Only (Canada Life - Basic Health Employee Only; Canada Life - Basic Dental Employee Only; Canada Life - Basic Vision; Canada Life - Basic Life; Canada Life - Basic AD&D)",
              "retirement": "Basic Retirement (Canada Life - Basic Retirement)"
          },
          "bonus_details": "every year",
          "commissions_details": "15% every year",
          "contract_duration": "Permanent",
          "company_business_description": "We are a consulting company, helping businesses implement the best APIs out there.",
          "experience_level": "Level 3 - Associate - Employees who perform independently tasks and/or with coordination and control functions",
          "equity_compensation": {
              "offer_equity_compensation": "no"
          },
          "has_bonus": "yes",
          "has_commissions": "yes",
          "has_signing_bonus": "yes",
          "probation_length": 3,
          "role_description": "Manage a quickly growing and business-critical team. Contribute to hiring and retaining product designers; help to shape the team culture.",
          "province_of_residency": "AB",
          "signing_bonus_amount": 15000,
          "supervisor_name": "Sally",
          "work_address_is_home_address": "yes"
      },
      "pricing_plan_details": {
          "frequency": "annually"
      }
  }'
  ```

A successful update will result in a `200 OK` response.

## Invitation

When you have sent all the required data, you are ready to invite the employee through the [Invite employment endpoint](https://remote.com/resources/api/reference#operation/post_invite_employment_invitation).

```bash
$ curl --location \
     --request POST 'https://gateway.remote-sandbox.com/v1/employments/9fb23136-bb7c-488a-b5dc-37d3b7c9033b/invite' \
     --header 'Authorization: Bearer eyJraWQiO...' \
```

A successful invite will result in a `200 OK` response. The employee will then receive an email from `no-reply@remote-sandbox.com` that looks like the image below. Then they’ll start their own self-enrollment to provide the missing details, such as administrative details, home address, etc.

![The email the employee receives may be slightly different than this one, but it should still prompt them to “start self-enrollment”.](https://images.ctfassets.net/dlbjkw4rng8s/6H0xQ96B0F85RMz6s8aoix/69c53aa9b50e8179dc89e2cbb7cde4ee/image.png)

The email the employee receives may be slightly different than this one, but it should still prompt them to “start self-enrollment”.

### Validations

When this endpoint is called, some data is invalidated to ensure the employment is still valid. For example, **the`provisional_start_date` is re-validated.** If it’s no longer valid, the endpoint will fail and you’ll need to update the invalid data using the [Update Employment endpoint](https://remote.com/resources/api/reference#operation/patch_update_employment%20\(2\)).

### Checking the employment status

After the invitation, if you need to check again if an employee was already invited, you can look at their employment: If it has `employment_lifecycle_stage: "employee_self_enrollment`", it means the employee has received an email to join the Remote platform at their email.

```
{
	"data": {
    "employment": {
      ...,
      "employment_lifecycle_stage": "employee_self_enrollment",
      ...,
      "id": "9fb23136-bb7c-488a-b5dc-37d3b7c9033b",
      ...
      "status": "invited",
    }
	}
}
```

## Modifying the employment further

<aside>
  ℹ️ After an invite is sent to an employee, **you will not be able to update employment data through the Remote API**. After onboarding, only a limited set of employment data will be available for updates, such as `emergency_contact_details`.

  If you want to provide additional information for employment, please make sure to do so before the employee is invited. We block updates to the employment data because employees need to agree to amendments in certain cases, such as when there are changes to their `contract_details`. Currently, these amendments can only be done through the Remote Platform.
</aside>

It’s possible to change all the information sent during the creation step, as well as add more information to the employment, beyond just the contract and pricing plan details. For example, you can also provide details for home address, bank accounts, emergency contacts, and much more. You can check all possible parameters and details (as they may vary depending on the country of employment) from the [Update Employment](https://gateway.remote.com/v1/docs/openapi.html#tag/Employments/operation/patch_update_employment) endpoint documentation.

For example, you can update the emergency contact details for this employment as well:

```bash
$ curl --location \
     --request PATCH 'https://gateway.remote-sandbox.com/v1/employments/9fb23136-bb7c-488a-b5dc-37d3b7c9033b' \
     --header 'Authorization: Bearer eyJraWQiO...' \
     --header 'Content-Type: application/json' \
     --data-raw '{
		"emergency_contact_details": {
			"email": "taylor@example.com",
			"name": "Taylor Johnson",
			"phone_number": "+3519194512312",
			"relationship": "Best friend"
		}
}'
```

# What's next?

Congratulations, you sent the first self-onboarding invitation!

***

# onboarding employment

The Remote API allows adding new employees and contractors to a company programmatically. However, it doesn't mean they are ready to start working after the creation operation is successful. There are a few steps between providing all the required information and getting the employment ready to commence.

## Creating a new employment

You can create a new employment using the [Create employment](ref:post_create_employment-2) endpoint. A typical employment body looks like this:

```json
{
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
  "created_at": "2023-02-01T15:42:03",
  "employment_lifecycle_stage": "employment_creation",
  "full_name": "Jane Smith",
  "id": "663e0b79-c893-45ff-a1b2-f6dcabc098b5",
  "job_title": "Engineer",
  "personal_email": "jane@smith.com",
  "provisional_start_date": "2022-07-10",
  "type": "employee",
  "updated_at": "2023-02-01T15:42:03"
  }
}
```

In this request,

* `basic_information`: includes an employee's basic data.
* `company_id`: corresponds to the unique company ID to which the employee needs to be added.
* `country_code`: indicates the country where the employee is located.
* `created_at`: marks the timestamp at which the new employment was created.
* `employment_lifecycle_stage`: (Refer to the detailed section below).
* `provisional_start_date`: refers to the official start date of the new employment.
* `type`: indicates the type of employment being created. The employment can be an `employee` or a `contractor`.
  > :information_source: For the employment types `contractor`, `global_payroll_employee` and `direct_employee`, only [List employments](ref:get_index_employment) and [Show employment](ref:get_show_employment) operations are available.
* `updated_at`: refers to the timestamp at which the employment was last updated.

### Employment lifecycle stage

Below is a list of possible stages in the employment lifecycle, represented by the `employment_lifecycle_stage` field in the Employment resource of the Remote API.

* `employment_creation`: This is the initial stage when required fields are still missing. Employment data can be submitted once using [Create employment](ref:post_create_employment-2)and later completed via [Update employment](ref:patch_update_employment-2). Once all required information is provided, the stage automatically advances to `employment_self_enrollment`.
* `employment_self_enrollment`: At this stage, the employee or contractor must log in to the Remote platform and complete the necessary forms, which vary by country. Some information can be pre-filled with the [Update employment](ref:patch_update_employment-2) endpoint. Refer to the API specification for details.
* `right_to_work_check`: Remote verifies the employee's or contractor's work eligibility for the specified country. After passing this check, Remote will facilitate contract signing. There's no need for Remote API at this stage.
* `contract_signing`: Once self-enrollment (and, the right-to-work check, if applicable) is complete, the employee remains in this stage until both parties sign the Employment Agreement Contract. This process takes place outside of the Remote API with Remote assisting as needed.
* `remote_enrollment`: After contract signing is done, Remote handles benefits enrollment, payroll setup, and other administrative steps. No API action is required at this time. This is the final step before employment begins.
* `onboarded`: The employee is officially ready to start work.
* `offboarded`: The employment is archived, and the employee is offboarded.

> :information_source: The `employment_creation` is the **only stage that requires data to be sent through the API**. The other stages will move forward automatically based on the events that happen in the Remote Platform or taken by any party — company, employment, or Remote.

#### `offboarded` Stage: Specific Cases

The transition to the `offboarded` stage takes time, as it requires both the employment to be archived and the `termination_date` to be reached. Here are some edge cases:

* **Employee initiated resignation after`provisional_start_date`** :\
  If the employee resigns through Remote's platform and their `termination_date` is **after** the `provisional_start_date`, the `employment_lifecycle_stage` remains `onboarded` until the `termination_date` is reached.
  Once this `termination_date` passes, the employment status changes to `archived`, and the lifecycle stage is updated to `offboarded`.
* **Termination or resignation before`provisional_start_date`** :\
  If the employee is terminated or resigns before their `provisional_start_date` and has not started onboarding, Remote will delete the employee without triggering any webhooks.
  After deletion, API calls to the [Employments](ref:employments) endpoints will return a 404 response.

## Post employment creation

When an employment is created, the employment goes through a few stages as well. Let's take a look at what an employment body looks like after creation:

```json
{
  "employment": {
    "address_details": {},
    "administrative_details": {},
    "bank_account_details": [],
    "basic_information": {},
    "billing_address_details": {},
    "company_id": "e31adae1-company-id-af5fba7dd803",
    "contract_details": {},
    "country": {
      ...
    },
      "created_at": "2021-11-11T18:44:39",
      "eligible_for_onboarding_cancellation": true,
      "emergency_contact_details": {},
      "files": [],
      "full_name": "Jane Smith",
      "id": "20a72f86-employment-id-9e4942a902ff",
      "job_title": "Engineer",
      "manager": "John Doe",
      "manager_email": "john.doe@company.com",
      "manager_employment_id": "20a72f86-employment-id-9e4942a902ff",
      "onboarding_tasks": {
        ...
      },
        "provisional_start_date": "2021-07-03",
        "status": "created",
        "type": "employee",
        "updated_at": "2021-11-11T18:44:39",
        "user_status": "active",
        "work_email": "jane.smith@company.com"
      }
}
```

Here are some new fields that you will notice in this definition:

* `status`:\
  Here is a list of all possible values represented by `status` in the employment API.
  * `created`: Indicates that the employment has been created. At this stage, employer can edit employee's data.
  * `created_awaiting_reserve`: Indicates that the employment has been created but Remote is waiting for a reserve payment before an employer can invite the employee.
  * `created_reserve_paid`: Indicates that the reserve payment has been paid by the employer.
  * `invited`: Indicates that the employee has been invited but didn't start the onboarding process. At this stage, employer can no longer make changes to the employee's contract details.
  * `initiated`: Indicates that the employee has started their onboarding.\
    On completion of every onboarding task, the [employment.onboarding\_task.completed](ref:employmentonboarding_taskcompleted) event is triggered.
  * `review`: Indicates that the employee has completed onboarding and are being reviewed by the Remote admin.
  * `pending`: Indicates that employment is missing necessary fields while onboarding.
  * `active`: Indicates that the employment is active. The status is set to active when all user tasks are completed and the user status is also `active`. (Learn more about user statuses in the section below).\
    On `active`, the [employment.onboarding.completed](ref:employmentonboardingcompleted) event is triggered.
  * `archived`: Indicates that the employment has been archived and no longer in use. When an employment is marked as archived, the user status changes to `inactive`.
  * `deleted`: Indicates that the employment has been soft deleted by the admin. Accounts are deleted at the request of the users. When this is done, the user will no longer appear on the team page.
* `user_status`:
  * `created`: Indicates that a user was creates but did not start the onboarding.
  * `initiated`: Indicates that a user has started their onboarding process.
  * `active`: Indicates that a user has completed onboarding. This status is achieved when all onboarding user tasks are completed and the corresponding employment has a status `review`, `pending`, `active`, or `archived`.\
    The [employment.user\_status.activated](ref:employmentuser_statusactivated) webhook is triggered when a user status changes to `active`.
  * `cancelled`: Indicates that a user contract was canceled. At this stage, the user can still log in and access their data and documents.
  * `deleted`: Indicates that a user has been deleted and can no longer log into Remote platform. Deleted users do not show up on the people page but can be searched in the Users table by a Remote admin.
  * `inactive`: Indicates that a user was deactivated and their employment is suspended. At this stage, the user can still log into the platform to access their data and documents but their invoicing capabilities have been revoked. The employer can reactivate a user at any time.\
    The [employment.user\_status.deactivated](ref:employmentuser_statusdeactivated) webhook is triggered every time a user status changes to `inactive`.

## Updating an employment

An already created employment, that is not deleted can be updated using the [Update employment](ref:patch_update_employment) endpoint. When updating an employment, the following events are triggered depending on what change was made to the employment.

1. [employment.start\_date.changed](ref:employmentstart_datechanged): Triggered when an employer changes an employment's starting date.
2. [employment.personal\_information.updated](ref:employmentpersonal_informationupdated): This event is triggered every time an employment's personal information is changed.
3. [employment.details.updated](ref:employmentdetailsupdated): Triggered when an employment's `department` or `manager` is updated.
4. [employment.account.updated](ref:employmentaccountupdated): Triggered whenever an employment's email account is updated.