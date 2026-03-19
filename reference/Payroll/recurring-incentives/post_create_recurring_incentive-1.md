---
title: Create Recurring Incentive
excerpt: >
  Create a Recurring Incentive, that is, a monthly paid incentive.


  Incentives use the currency of the employment specified provided in the
  `employment_id` field.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage expenses (`employment_payments`) | - | Manage incentives
  (`incentive:write`) |
api:
  file: openapi_payroll.json
  operationId: post_create_recurring_incentive
hidden: false
---