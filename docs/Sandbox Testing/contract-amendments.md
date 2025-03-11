---
title: Contract Amendments
deprecated: false
hidden: false
metadata:
  robots: index
---
A contract amendment is a formal modification to an existing employment contract. Instead of replacing the original contract, amendments allow for changes while maintaining a history of previous terms.

> :information_source: This guide talks about contract amendment endpoints that are strictly for sandbox testing. In a production environment, contract amendments undergo standard review and approval workflows.

In the sandbox environment, you can perform two actions on contract amendments:

1. Approve a contract amendment
2. Cancel a contract amendment

## Approve contract amendment

The [Approve contract amendment](https://developer.remote.com/reference/put_approve_contract_amendment#/) endpoint allows approval of a contract amendment employment request within the sandbox environment. These approvals are processed **immediately**, irrespective of the effective date specified when the amendment was created.

To approve a contract amendment, pass the contract amendment request ID in the path parameter. This ID is the `amendment_contract_id` returned when the contract amendment was created.

In response, you will get a detailed breakdown of the contract amendment, which includes the changes made to the contract, and its status.

```json
{
  "data": {
    "contract_amendment": {
      "amendment_contract_id": "8772a9f1-b43c-46be-a1ce-e50b6819f5ee",
      "changes": {
        "compensation.amount": {
          "current": 500000,
          "previous": 400000
        },
        "contract.job_title": {
          "current": "A new job title",
          "previous": "An old job title"
        },
        "contract_details.details.contract_duration_type": {
          "current": "fixed_term",
          "previous": "indefinite"
        }
      },
      "employment_id": "1e74fdc2-7420-4eef-ab0a-b794cbbef4e1",
      "id": "ba310525-9282-40c9-8977-14d844bf891a",
      "request_details": {
        "additional_comments": null,
        "effective_date": "2024-03-04",
        "reason_for_change": "annual_pay_adjustment",
        "reason_for_change_description": null,
        "salary_decrease_details": null
      },
      "requested_by": "5a31f3c1-d7a7-4311-89cb-928959d3d540",
      "status": "submitted",
      "submitted_at": "2023-04-13T13:35:06Z",
      "zendesk_ticket_url": "https://zendesk.com/ticket-23333"
    }
  }
}
```

## Cancel contract amendment

The [Cancel contract amendment](https://developer.remote.com/reference/put_cancel_contract_amendment#/) endpoint allows the cancellation of a contract amendment request within the sandbox environment. When canceled, the original contract remains unchanged.

To cancel the amendment, pass the `contract_amendment_request_id`, which maps to the `amendment_contract_id` returned when the contract amendment request is created.

If successful, the response will return a `"status": "ok"` message and the [contract\_amendment.canceled](https://developer.remote.com/reference/contract_amendmentcanceled#/) webhook is triggered.