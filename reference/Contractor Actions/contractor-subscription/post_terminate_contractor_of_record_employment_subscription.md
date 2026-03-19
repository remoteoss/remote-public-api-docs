---
title: Terminate contractor of record employment
excerpt: >
  Initiates a termination request for a Contractor of Record employment.

  When a termination request is sent, a stop work order is issued and the
  contractor remains active until a final invoice is paid or waived.

  Currently, only Contractor of Record employments can be terminated.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage employments
  (`employment:write`) |
api:
  file: openapi_contractor_actions.json
  operationId: post_terminate_contractor_of_record_employment_subscription
hidden: false
---