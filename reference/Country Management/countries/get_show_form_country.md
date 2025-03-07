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

  - global_payroll_administrative_details 

  - global_payroll_contract_details 

  - global_payroll_personal_details 


  ```


  This endpoint requires a company access token, as forms are dependent on
  certain

  properties of companies and their current employments.

api:
  file: remote-api.json
  operationId: get_show_form_country
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---