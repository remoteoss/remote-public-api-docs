---
title: Delete a Recurring Incentive
excerpt: |-
  Delete a Recurring Incentive, that is, a monthly paid incentive.

  Internally, Remote schedules upcoming incentives. As such, when you attempt to
  delete a recurring incentive, Remote will **ONLY** delete scheduled incentives
  with the `pending` status.

  Incentives payments that are already scheduled and cannot be deleted will be
  included in the response, in case you need to reference them.
api:
  file: beta-remote-api.json
  operationId: delete_delete_recurring_incentive
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---