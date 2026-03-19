---
title: Update Incentive
excerpt: >
  Updates an Incentive.


  Incentives use the currency of the employment specified provided in the
  `employment_id` field.


  The API doesn't support updating paid incentives.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage expenses (`employment_payments`) | - | Manage incentives
  (`incentive:write`) |
api:
  file: openapi_payroll.json
  operationId: patch_update_incentive (2)
hidden: false
---