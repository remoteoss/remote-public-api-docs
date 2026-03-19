---
title: Delete an Incentive
excerpt: >
  Delete an incentive.


  `one_time` incentives that have the following status **CANNOT** be deleted:

  * `processing`

  * `paid`



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage expenses (`employment_payments`) | - | Manage incentives
  (`incentive:write`) |
api:
  file: openapi_payroll.json
  operationId: delete_delete_incentive
hidden: false
---