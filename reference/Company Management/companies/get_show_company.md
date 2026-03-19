---
title: Show a company
excerpt: >
  Given an ID, shows a company.


  If the used access token was issued by the OAuth 2.0 Authorization Code flow,

  then only the associated company can be accessed through the endpoint.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View companies (`company:read`)
  | Manage companies (`company:write`) |
api:
  file: openapi_company_management.json
  operationId: get_show_company
hidden: false
---