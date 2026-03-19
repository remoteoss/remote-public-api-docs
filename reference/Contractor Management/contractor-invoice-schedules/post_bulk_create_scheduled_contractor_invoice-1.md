---
title: Create Contractor Invoice Schedules
excerpt: >
  Creates many invoice schedules records.

  It's supposed to return two lists: one containing created records, and another
  one containing the schedules that failed to be inserted.



  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage invoices (`invoices`) | - | Manage invoices (`invoices:write`) |
api:
  file: openapi_contractor_management.json
  operationId: post_bulk_create_scheduled_contractor_invoice
hidden: false
---