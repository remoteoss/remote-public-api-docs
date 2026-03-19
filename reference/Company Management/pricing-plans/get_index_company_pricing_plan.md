---
title: List pricing plans
excerpt: >
  List all pricing plans for a company.

  Currently the endpoint only returns the pricing plans for the EOR monthly
  product and the contractor products (Standard, Plus and COR).



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage companies (`company_management`) | View pricing plans
  (`pricing_plan:read`) | Manage pricing plans (`pricing_plan:write`) |
api:
  file: openapi_company_management.json
  operationId: get_index_company_pricing_plan
hidden: false
---