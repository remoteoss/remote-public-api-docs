---
title: List all companies
excerpt: >
  List all companies that authorized your integration to act on their behalf. In
  other words, these are all the companies that your integration can manage. Any
  company that has completed the authorization flow for your integration will be
  included in the response.


  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View companies (`company:read`)
  | Manage companies (`company:write`) |
api:
  file: openapi_company_management.json
  operationId: get_index_company
hidden: false
---