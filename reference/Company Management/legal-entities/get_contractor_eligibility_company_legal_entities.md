---
title: Show contractor eligibility and COR-supported countries for legal entity
excerpt: >
  Returns which contractor products (standard, plus, cor) the legal entity is
  eligible to use,

  and the list of country codes where COR is supported for this legal entity.

  COR-supported countries exclude sanctioned and signup-prevented countries and
  apply entity rules (same-country, local-to-local).

  When the legal entity is not COR-eligible, `cor_supported_country_codes` is an
  empty list.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View companies (`company:read`)
  | Manage companies (`company:write`) |
api:
  file: openapi_company_management.json
  operationId: get_contractor_eligibility_company_legal_entities
hidden: false
---