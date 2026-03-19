---
title: List countries
excerpt: >
  Returns a list of all countries that are supported by Remote API
  alphabetically ordered.

  The supported list accounts for creating employment with basic information and
  it does not imply fully onboarding employment via JSON Schema.

  The countries present in the list are the ones where creating a company is
  allowed.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View countries (`country:read`)
  | - |
api:
  file: openapi_country_management.json
  operationId: get_supported_country
hidden: false
---