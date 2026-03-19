---
title: Update Time Off
excerpt: >
  Updates a Time Off record.

  Warning: Updating the status of a time off through this endpoint is deprecated
  and will be removed on January 13, 2025.

  To approve or cancel an approved time off, use the `/approve` and `/cancel`
  endpoints instead.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage timeoffs (`time_and_attendance`) | - | Manage timeoffs
  (`timeoff:write`) |
api:
  file: openapi_hris.json
  operationId: patch_update_timeoff (2)
hidden: false
---