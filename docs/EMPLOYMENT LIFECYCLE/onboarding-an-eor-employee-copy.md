---
title: Onboarding an EOR Employee (COPY)
deprecated: false
hidden: true
metadata:
  robots: index
next:
  description: >-
    The Remote API allows adding new EOR employees, however, it doesn't mean
    they are ready to start working after the creation operation is successful. 
    Employee Lifecycle Stages outlines what happens next.
  pages:
    - slug: employment-lifecycle-stages
      title: Employment Lifecycle Stages
      type: basic
---
## Prerequisites

Before you begin, ensure that you meet the following requirements:

* You know the process of creating an employment record. If you need guidance, refer to [this guide on creating your first company and employment]().
* You have obtained [company consent to act on their behalf](). A company-scoped access token is required to create and manage employments.

## Create employment

### Check country availability

Before proceeding, confirm that your desired country is supported by the Remote API. You can do this by calling the [list countries](https://developer.remote.com/reference/get_supported_country#/) endpoint. The API response of this call will include a list of supported countries along with their respective country codes. These codes are required to create an employment.

> :information_source: If your desired country is not on the list of supported countries, you can reach out to your Remote contact or email \[] to express your interest in hiring in that country.

### Provide basic information

First, you will need to provide the employment's "basic information". The Remote API requires this information for every supported country. As the required payload may cary by country, you will have to look up the expected payload.

#### Using JSON schema for expected payload

The Remote API uses JSON schemas to define the expected basic information payload format. You can retrieve the `employment_basic_information` JSON schema for your country using the [show form schema endpoint](). This endpoint required two parameters: `country_code` and `form`. Let's say, your country of employment is Canada, your request will look like:

```curl
$ curl --location \
       --header 'Authorization: Bearer eyJraWQiO...' \
       --request GET 'https://gateway.remote-sandbox.com/v1/countries/CAN/employment_basic_information'
```

The resulting JSON schema provides the required fields, labels, descriptions, and validation rules.

\{show json schema form here}

> :warning: Since employment data schemes are dynamic, we highly recommend dynamically generating UI forms when using the Remote API in production. Learn more from [How JSON Schemas Work](doc:how-json-schemas-work) guide.

#### Basic information constraints

1. **Understanding`provisional_start_date` validations**\
   While JSON schemas define validation rules for most fields, `provisional_start_date` includes additional complex rules that are only enforced by the API when calling the [create employment]() endpoint. Here's an example schema snippet:
   ```json
   {
     "title": "Provisional start date",
     "format": "date",
     "x-jsf-presentation": {
       "inputType": "date",
       "meta": { "mot": 3 },
       "minDate": "2025-03-10"
     }
   }
   ```
   Key validation rules include:
   1. **Minimum onboarding time (MOT)**: Each country has a minimum number of working days required to onboard an employee before their start date. The `meta.mot` field defines this in the schema. For example, if today is March 10 and the MOT is 3 days, then the selected date needs to be March 13 or after. This is included in the JSON Schema above.
   2. **Weekends**: Some countries do not allow start dates on weekends, which may differ globally.
   3. **Holidays**: National holidays may restrict start dates.
   4. **Arbitrary dates**: Certain days (e.g., Christmas Eve) may be disallowed.\
      The Remote API enforces these rules and if a request violates any of them, an error response will explain the issue.
2. **Validation flow**\
   The onboarding process may take several days. You can use `meta.mot` to implement an expiration system that notifies customers if a selected start date becomes invalid. For example, let's say the MOT is 3 days, today is Monday and they selected the start date for Friday. The days have passed and now it’s Thursday but the customer hasn’t finished the flow yet. The start date is no longer valid, so through `meta.mot`, you can automatically notify your customer about it.

#### Send basic information to Remote

After retrieving the JSON schema, submit the data using the [create employment endpoint](https://developer.remote.com/reference/post_create_employment-2#/).

```json
{
  "basic_information": {
    "name": "Jane Smith",
    "job_title": "Engineer",
    "email": "jane_smith@abc.com",
    "provisional_start_date": "2025-04-01",
    "has_seniority_date": "no"
  },
  "type": "employee",
  "country_code": "CAN"
}
```

On success, you will get the following response:

```json
{
  verify
}
```

The