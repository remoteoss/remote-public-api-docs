---
title: List Company Managers
excerpt: >
  List all company managers of an integration. If filtered by the company_id
  param,

  it lists only company managers belonging to the specified company.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View managers
  (`company_manager:read`) | Manage managers (`company_manager:write`) |
api:
  file: openapi_company_management.json
  operationId: get_index_company_manager
hidden: false
---