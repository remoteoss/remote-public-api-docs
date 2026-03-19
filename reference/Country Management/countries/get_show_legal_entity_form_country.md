---
title: Show legal entity administrative details form schema
excerpt: |
  Returns the json schema of a supported form. Possible form names are:
  ```
  - administrative_details
  ```

  Most forms require a company access token, as they are dependent on certain
  properties of companies and their current employments.



  ## Scopes

  | Category | Read only Scope | Write only Scope (read access implicit) |
  |---|---|---|
  | Manage company resources (`company_admin`) | View forms (`form:read`) | - |
api:
  file: openapi_country_management.json
  operationId: get_show_legal_entity_form_country
hidden: false
---