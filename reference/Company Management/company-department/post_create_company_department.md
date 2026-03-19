---
title: Create New Department
excerpt: >
  Creates a new department in the specified company. Department names may be
  non-unique and must be non-empty with no more than 255 characters (Unicode
  code points).


  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | - | Manage departments
  (`company_department:write`) |
api:
  file: openapi_company_management.json
  operationId: post_create_company_department
hidden: false
---