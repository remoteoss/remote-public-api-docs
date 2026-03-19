---
title: Automatable Contract Amendment
excerpt: >
  Check if a contract amendment request is automatable.

  If the contract amendment request is automatable, then after submission, it
  will instantly amend the employee's contract

  and send them an updated document.


  This endpoint requires and returns country-specific data. The exact required
  and returned fields will

  vary depending on which country the employment is in. To see the list of
  parameters for each country,

  see the **Show form schema** endpoint under the [Contract
  Amendments](#tag/Contract-Amendments) category.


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

  | Manage employments (`employments`) | - | Manage contract amendments
  (`contract_amendment:write`) |
api:
  file: openapi_contracts_legal.json
  operationId: post_automatable_contract_amendment
hidden: false
---