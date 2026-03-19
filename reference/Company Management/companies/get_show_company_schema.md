---
title: Show form schema
excerpt: >
  Returns the json schema of the requested company form.

  Currently only supports the `address_details` form.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View companies (`company:read`)
  | Manage companies (`company:write`) |
api:
  file: openapi_company_management.json
  operationId: get_show_company_schema
hidden: false
---