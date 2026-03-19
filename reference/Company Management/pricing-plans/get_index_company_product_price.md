---
title: Show product prices in the company's desired currency
excerpt: >
  list product prices in the company's desired currency.

  the endpoint currently only returns the product prices for the EOR monthly
  product and the contractor products (Standard, Plus and COR).

  the product prices are then used to create a pricing plan for the company.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage companies (`company_management`) | View pricing plans
  (`pricing_plan:read`) | Manage pricing plans (`pricing_plan:write`) |
api:
  file: openapi_company_management.json
  operationId: get_index_company_product_price
hidden: false
---