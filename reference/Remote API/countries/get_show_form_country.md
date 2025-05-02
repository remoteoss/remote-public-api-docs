---
title: Show form schema
excerpt: >+
  Returns the json schema of a supported form. Possible form names are:

  ```

  - address_details 

  - administrative_details 

  - bank_account_details 

  - employment_basic_information 

  - billing_address_details 

  - contract_details 

  - emergency_contact 

  - employment_document_details 

  - personal_details 

  - pricing_plan_details 


  ```


  This endpoint requires a company access token, as forms are dependent on
  certain

  properties of companies and their current employments.

api:
  file: openapi.json
  operationId: get_show_form_country
hidden: false
---