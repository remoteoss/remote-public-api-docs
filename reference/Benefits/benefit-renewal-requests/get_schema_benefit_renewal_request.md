---
title: Show benefit renewal request schema
excerpt: >
  Returns the json schema of the `benefit_renewal_request` form for a specific
  request.

  This endpoint requires a company access token, as forms are dependent on
  certain

  properties of companies and their current employments.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View benefit renewals
  (`benefit_renewal:read`) | Manage benefit renewals (`benefit_renewal:write`) |
api:
  file: openapi_benefits.json
  operationId: get_schema_benefit_renewal_request
hidden: false
---