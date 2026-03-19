---
title: Update federal taxes
excerpt: >
  Updates employment's federal taxes.


  Requirements to update federal taxes successfully:

  * Employment should be Global Payroll

  * Employment should be in the post-enrollment state

  * Employment should belong to USA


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




  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage employments
  (`employment:write`) |
api:
  file: openapi_employment_management.json
  operationId: put_update_employment_federal_taxes
hidden: false
---