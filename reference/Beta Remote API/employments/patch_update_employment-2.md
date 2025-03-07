---
title: Update employment
excerpt: >-
  Updates an employment.


  **For `created` employments:** You can change all basic params and onboarding
  tasks or perform a per onboarding task update. You can also update
  basic_information.


  **For `active` employments:** You can update the manager (`manager_id` field),
  emergency_contact_details and address_details.


  This endpoint requires and returns country-specific data. The exact required
  and returned fields will

  vary depending on which country the employment is in. To see the list of
  parameters for each country,

  see the **Show form schema** endpoint under the [Countries](#tag/Countries)
  category.


  Please note that the compliance requirements for each country are subject to
  change according to local

  laws. Given its continual updates, using Remote's
  [json-schema-form](https://remote.com/resources/api/how-json-schemas-work)
  should be considered in order to avoid

  compliance issues and to have the latest version of a country requirements.


  If you are using this endpoint to build an integration, make sure you are
  dynamically collecting or

  displaying the latest parameters for each country by querying the _"Show form
  schema"_ endpoint.


  For more information on JSON Schemas, see the **How JSON Schemas work**
  documentation.


  To learn how you can dynamically generate forms to display in your UI, see the
  documentation for

  the [json-schema-form](https://remote.com/resources/api/how-json-schemas-work)
  tool.



  #### Automatically inviting an employee


  When you submit the `contract_details` and `pricing_plan_details`, Remote
  should have all the required data to automatically

  send an invite to the employee. You can tell if an automatic invite has been
  sent by looking at the `employment_lifecycle_stage`

  field value. If its value is `employee_self_enrollment`, it means the employee
  has received an email to join the Remote platform

  at their `personal_email`.


  After an automatic invite is sent to an employee, **you will not be able to
  update employment data through the Remote API**.

  After onboarding, only a limited set of employment data will be available for
  updates, such as `emergency_contact_details`.

  If you want to provide additional information for an employment, please make
  sure to do so **before** the employee is invited.

  We block updates to some employment data because employees need to agree to
  amendments in certain cases,

  such as when there are changes to their contract_details.

  Currently, these amendments can only be done through the Remote UI.


  Please contact Remote if you need to update contractors via API since it's
  currently not supported.
api:
  file: beta-remote-api.json
  operationId: patch_update_employment (2)
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---