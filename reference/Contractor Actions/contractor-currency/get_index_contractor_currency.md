---
title: List all currencies for the contractor
excerpt: >
  The currencies are listed in the following order:

  1. billing currency of the company

  2. currencies of contractor’s existing withdrawal methods

  3. currency of the contractor’s country

  4. the rest, alphabetical.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employments (`employments`) | View employments (`employment:read`) |
  Manage employments (`employment:write`) |
api:
  file: openapi_contractor_actions.json
  operationId: get_index_contractor_currency
hidden: false
---