---
title: Create Incentive
excerpt: >
  Creates an Incentive.


  Incentives use the currency of the employment specified provided in the
  `employment_id` field.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage expenses (`employment_payments`) | - | Manage incentives
  (`incentive:write`) |
api:
  file: openapi_payroll.json
  operationId: post_create_incentive
hidden: false
---