---
title: Cancel onboarding
excerpt: >
  Cancel onboarding.


  Requirements for the cancellation to succeed:


  * Employment has to be in `invited`, `created`, `created_awaiting_reserve`,
  `created_reserve_paid`, `pre_hire` status

  * Employee must not have signed the employment contract



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage onboarding
  (`onboarding:write`) |
api:
  file: openapi_employee_onboarding.json
  operationId: post_update_cancel_onboarding
hidden: false
---