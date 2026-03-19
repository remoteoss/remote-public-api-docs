---
title: Show form schema
excerpt: >
  Returns the json schema of a supported form. Possible form names are:

  ```

  - address_details 

  - administrative_details 

  - bank_account_details 

  - employment_basic_information 

  - contractor_basic_information 

  - contractor_contract_details 

  - billing_address_details 

  - contract_details 

  - emergency_contact 

  - emergency_contact_details 

  - employment_document_details 

  - personal_details 

  - pricing_plan_details 

  - company_basic_information 

  - global_payroll_administrative_details 

  - global_payroll_basic_information 

  - global_payroll_contract_details 

  - global_payroll_federal_taxes 

  - global_payroll_personal_details 

  - benefit_renewal_request 

  - hris_personal_details 


  ```


  Most forms require a company access token, as they are dependent on certain

  properties of companies and their current employments. However, the
  `address_details`

  and `company_basic_information` forms can be accessed using client_credentials

  authentication (without a company).




  ## Scopes


  | Category | Read only Scope | Write only Scope (read access implicit) |

  |---|---|---|

  | Manage company resources (`company_admin`) | View forms (`form:read`) | - |
api:
  file: openapi_country_management.json
  operationId: get_show_form_country
hidden: false
---