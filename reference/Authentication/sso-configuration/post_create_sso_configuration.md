---
title: Create the SSO Configuration
excerpt: >
  Creates the SSO Configuration for the company.


  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | - | Manage SSO
  (`sso_configuration:write`) |
api:
  file: openapi_authentication.json
  operationId: post_create_sso_configuration
hidden: false
---