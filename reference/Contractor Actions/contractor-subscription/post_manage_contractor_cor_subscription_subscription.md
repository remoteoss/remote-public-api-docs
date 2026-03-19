---
title: Create contractor of record subscription intent
excerpt: >
  Assigns Contractor of Record subscription in pending state to employment.

  Once risk analysis is performed, subscription may start upon contract signing,

  or might be denied.


  Requires a non-blocking eligibility questionnaire to be submitted before
  creating the subscription intent.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage employments
  (`employment:write`) |
api:
  file: openapi_contractor_actions.json
  operationId: post_manage_contractor_cor_subscription_subscription
hidden: false
---