---
title: Show form schema
excerpt: >
  Returns the json schema of the `contract_amendment` form for a specific
  employment.

  This endpoint requires a company access token, as forms are dependent on
  certain

  properties of companies and their current employments.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | View contract amendments
  (`contract_amendment:read`) | Manage contract amendments
  (`contract_amendment:write`) |
api:
  file: openapi_contracts_legal.json
  operationId: get_show_contract_amendment_schema
hidden: false
---