---
title: Delete a Recurring Incentive
excerpt: >
  Delete a Recurring Incentive, that is, a monthly paid incentive.


  Internally, Remote schedules upcoming incentives. As such, when you attempt to

  delete a recurring incentive, Remote will **ONLY** delete scheduled incentives

  with the `pending` status.


  Incentives payments that are already scheduled and cannot be deleted will be

  included in the response, in case you need to reference them.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage expenses (`employment_payments`) | - | Manage incentives
  (`incentive:write`) |
api:
  file: openapi_payroll.json
  operationId: delete_delete_recurring_incentive
hidden: false
---