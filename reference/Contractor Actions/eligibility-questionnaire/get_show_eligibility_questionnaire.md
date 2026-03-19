---
title: Get eligibility questionnaire schema
excerpt: >
  Returns the JSON schema for the eligibility questionnaire by type.


  The schema defines the structure and validation rules for the questionnaire
  responses.

  Supports versioning to allow for schema evolution while maintaining backwards
  compatibility.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | View employments (`employment:read`) |
  Manage employments (`employment:write`) |
api:
  file: openapi_contractor_actions.json
  operationId: get_show_eligibility_questionnaire
hidden: false
---