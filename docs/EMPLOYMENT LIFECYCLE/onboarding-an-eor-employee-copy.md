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

```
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
   ```
   {
     "title": "Provisional start date",
     "format": "date",
     "x-jsf-presentation": {
       "inputType": "date",
       "meta": { "mot": 3 },
       "minDate": "2023-09-23"
     }
   }
   ```
   Key validation rules include:
   1. **Minimum onboarding time (MOT)**: Each country has a minimum number of working days required to onboard an employee