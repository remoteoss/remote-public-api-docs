---
title: Show the current SSO Configuration
excerpt: >
  Shows the current SSO Configuration for the company.


  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View SSO configuration
  (`sso_configuration:read`) | Manage SSO (`sso_configuration:write`) |
api:
  file: openapi_authentication.json
  operationId: get_show_sso_configuration
hidden: false
---