---
title: Submit eligibility questionnaire
excerpt: >
  Submits an eligibility questionnaire for a contractor employment.


  The questionnaire determines if the contractor is eligible for certain
  products or features.

  The responses are validated against the JSON schema for the questionnaire
  type.


  **Requirements:**

  - Employment must be of type `contractor`

  - Employment must be in `created` status

  - Responses must conform to the questionnaire JSON schema



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | - | Manage employments
  (`employment:write`) |
api:
  file: openapi_contractor_actions.json
  operationId: post_create_eligibility_questionnaire
hidden: false
---