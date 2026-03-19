---
title: List contract documents for an employment
excerpt: >
  Lists contract documents for a specific employment with pagination, filtering
  by status, and sorted by updated_at descending (latest first). Only contractor
  employment types are supported.


  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage employment documents (`employment_documents`) | View documents
  (`document:read`) | Manage documents (`document:write`) |
api:
  file: openapi_contracts_legal.json
  operationId: get_index_employment_contract_document
hidden: false
---