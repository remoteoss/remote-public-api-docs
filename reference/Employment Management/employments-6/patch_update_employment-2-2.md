---
title: Update employment
excerpt: >
  Updates an employment.


  **For `created` employments:** You can change all basic params and onboarding
  tasks or perform a per onboarding task update. You can also update
  basic_information.


  **For `active` employments:** You can update the manager (`manager_id` field),
  emergency_contact_details, address_details and work_email.


  **For `invited` employments:** You can update the work_email.


  After onboarding, only a limited set of employment data will be available for
  updates, such as `emergency_contact_details`.

  If you want to provide additional information for an employment, please make
  sure to do so **before** the employee is invited.

  We block updates to some employment data because employees need to agree to
  amendments in certain cases, such as when there are changes to their
  contract_details.

  Currently, these amendments can only be done through the Remote UI.


  It is possible to update the `external_id` of the employment for all
  employment statuses.


  ## Global Payroll Employees


  To update a Global Payment employment your input data must comply with the
  global payroll json schemas.


  **For `active` employments:** In addition to the above list, you can update
  personal_details.


  ## Direct Employees


  To update an HRIS employment your input data must comply with the HRIS json
  schemas.


  This endpoint requires and returns country-specific data. The exact required
  and returned fields will

  vary depending on which country the employment is in. To see the list of
  parameters for each country,

  see the **Show form schema** endpoint under the [Countries](#tag/Countries)
  category.


  Please note that the compliance requirements for each country are subject to
  change according to local

  laws. Given its continual updates, using Remote's
  [json-schema-form](https://developer.remote.com/docs/how-json-schemas-work)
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

  the
  [json-schema-form](https://developer.remote.com/docs/how-json-schemas-work)
  tool.



  Please contact Remote if you need to update contractors via API since it's
  currently not supported.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage employments
  (`employment:write`) |
api:
  file: openapi_employment_management.json
  operationId: patch_update_employment (2)
hidden: false
---