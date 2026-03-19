---
title: Magic links generator
excerpt: >
  Generates a magic link for a passwordless authentication.

  To create a magic link for a company admin, you need to provide the `user_id`
  parameter.

  To create a magic link for an employee, you need to provide the
  `employment_id` parameter.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | - | Create magic links
  (`magic_link:write`) |
api:
  file: openapi_authentication.json
  operationId: post_generate_magic_link
hidden: false
---