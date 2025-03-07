---
title: Working with Time Off
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
This guide walks through how to list, create, update, and cancel time off requests using the Remote API. Each time off must belong to a _type_, and all available types are listed in the “Time off types” section below. Additionally, a time off has a _status_ attribute that can assume one out of the six statuses listed in the “Time off status” section.

## Definitions

### Time off types

The list of available time off types is dynamic as new types might be added in the future. For the complete list of types and their descriptions, choose one returned by the [List Time Off Types](https://gateway.remote.com/v1/docs/openapi.html#tag/Time-Off) endpoint.

Below there's an example of how to fetch the list of available types and their descriptions:

```elixir
curl --location --request GET \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff/types
```

### Time off status

Here is the list of available time off statuses:

- `approved`: The employee time off request was accepted by the employer.
- `taken`: An approved request has been used.
- `declined`: The employee time off request was declined by the employer.
- `requested`: The initial state of a time-off request. This means the request is waiting for employer approval.
- `cancel requested`: The employee asked the employer to cancel a past time off.
- `canceled`: Means that the request was canceled.

### The `approver_id` field

The `approver_id` field must match the `id` of a user in the Remote Platform that has permission to approve time off requests. [Available users](https://support.remote.com/hc/en-us/articles/360054668651-Approving-Declining-time-off-requests#h_01G0014GZKZ3EMN6P7C99HAK55) can be found fetching the [List Company Manager](https://gateway.remote.com/v1/docs/openapi.html#tag/Company-Managers) endpoint.

```bash
curl --location --request GET \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/company-managers
```

### The `timeoff_days` field

The `start_date` and `end_date` define the duration of the leave. If the leave takes only one day, then both values should be the same.

Regardless of that, the `timeoff_days` array must contain one entry per day, even when creating time off for a single day. For example, in a leave from Nov 3 to 4 of 2022, it requires a structure such as:

```json
[
  {"day": "2022-11-03", "hours": 8},
  {"day": "2022-11-04", "hours": 8}
]
```

The number of hours must be an integer between 0 and 8, meaning the number of hours _not worked_ on the referred day.

If the leave period has weekends or other non-workable days, the number of hours must be 0. For example, a leave from Nov 3 to Nov 7 of 2022, would require the following structure:

```json
[
  {"day": "2022-11-03", "hours": 8},
  {"day": "2022-11-04", "hours": 8},
  {"day": "2022-11-05", "hours": 0}, // Saturday
  {"day": "2022-11-06", "hours": 0}, // Sunday
  {"day": "2022-11-07", "hours": 8}
]
```

This system supports partial days off. For example, a half day can be requested by using the value `4` in the `hours` field.

## Operations

### Listing employee's time off

The following request will return a paginated response of time off for all employments:

```bash
curl --location --request GET \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff
```

It’s possible to filter the list of time off by employment, by using `employment_id`:

```elixir
curl --location --request GET \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff?employment_id=f73b4156-64ba-444f-895b-9da0fca9f303
```

It's also possible to filter results by `status` . For instance, for listing only approved time-offs:

```bash
curl --location --request GET \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff?status=approved
```

### Creating a time off

Currently, the Remote API only supports creating already-approved time off. Here is an example of a valid creation payload:

```bash
curl --location --request POST \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff \
  --data '{
	"start_date": "2022-10-31",
  "end_date": "2022-11-02",
  "employment_id": "5509b6b0-5a0a-11ed-a6f6-c38dbde70e6f",
  "timeoff_days": [
    {day: "2022-10-31", hours: 8},
    {day: "2022-11-01", hours: 8},
    {day: "2022-11-02", hours: 8}
  ],
  "timeoff_type": "paid_time_off",
  "timezone": "Etc/UTC",
  "status": "approved",
  "approver_id": "e55eedbe-7c17-46e4-bdd2-2b63d56eb2fc",
  "approved_at": "2022-10-27T15:03:23Z"
}'
```

### Attaching a document

The Remote API allows attaching a Time off document. The `document` field requires two nested fields: `content` and `name`.

The `content` should contain the file's binary encoded using the [Base64](https://en.wikipedia.org/wiki/Base64). The name represents the filename, which should only contain the base name — not the full path. Below there is an example of a request with an attached time off document.

```bash
curl --location --request POST \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff \
  --data '{
	"start_date": "2022-10-31",
  "end_date": "2022-11-02",
  "employment_id": "5509b6b0-5a0a-11ed-a6f6-c38dbde70e6f",
  "timeoff_days": [
    {day: "2022-10-31", hours: 8},
    {day: "2022-11-01", hours: 8},
    {day: "2022-11-02", hours: 8}
  ],
  "timeoff_type": "sick_leave",
  "timezone": "Etc/UTC",
  "status": "approved",
  "approver_id": "e55eedbe-7c17-46e4-bdd2-2b63d56eb2fc",
  "approved_at": "2022-10-27T15:03:23Z",
  "document": {
    "content": "JVBERi0xLjMKJcTl8uXrp/Og0MTGCjMgMCBvYmoKPDwgL0Zpb...",
    "name": "certification_of_illness.pdf"
  }
}'
```

### Updating an approved time off

Currently, the API only supports updating an approved time off, and always requires a reason for the change. The reason for the change should be put in the `edit_reason` field.

```bash
curl --location --request PATCH \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff/daba19dc-61e7-11ed-97bb-5bf1862b6b44 \
  --data '{
  "timeoff_type": "paid_time_off",
  "edit_reason": "Selecting the correct time off type."
}'
```

<aside>
ℹ️ If the `start_date` or `end_date` field is changed, it's crucial to reflect the changes in the `timeoff_days` field as well, as described in the section “The `timeoff_days` field” above.

</aside>

### Cancelling an approved time off

<aside>
ℹ️ It's not possible to cancel a time off via Remote API if its status is `taken`. However, the employee can cancel it using the Remote Platform following [these steps](https://support.remote.com/hc/en-us/articles/7070684194829-Can-I-cancel-a-time-off-request-).

</aside>

Cancelling an approved time off requires updating the `status` to `canceled` and providing a `cancel_reason` in the same payload. Below there's an example of how to cancel a time off.

```bash
curl --location --request PATCH \
  --header "Authorization: Bearer <your token>" \
  --header "Content-Type: application/json" \
  https://gateway.remote-sandbox.com/v1/timeoff/daba19dc-61e7-11ed-97bb-5bf1862b6b44 \
  --data '{
  "status": "cancelled",
  "cancel_reason": "Not taking this leave anymore."
}'
```

## Webhooks

### Time Off Lifecycle and API Flow

Below, you can see some flowcharts regarding webhook events that are triggered in the Time Off lifecycle and in the API flow:

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/96a8dd2-image_3.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Automatic Holidays

Automatic holidays are national holidays recognized by Remote that are booked automatically for all employees of the country. Here’s the list of the webhook events that can be triggered by this feature:

- `timeoff.approved`: Since automatic holidays are always created with an `approved` status, the webhook event is triggered at this moment.
- `timeoff.canceled`: Triggered whenever an automatic holiday is removed.
- `timeoff.date_changed`: Whenever a date is recognized by Remote as a national holiday, it is automatically booked for all employees of that country. This can cause a conflict, as an employee could have previously scheduled PTO that includes this date, and now they are entitled to have it as a holiday instead of a PTO. In this case, the conflict is automatically resolved by having the time off hours of that date changed to take the holiday into consideration, which then triggers the `timeoff.date_changed` event.

<aside>
ℹ️ Depending on the country, not all public holidays are celebrated, or *observed*, on the official date of the holiday. When this happens, it’s called an **observed holiday** – which ensures that employees will be able to enjoy a day off of work, despite the actual holiday landing on a weekend day. In this case, the automatic holiday feature considers the date that the time off actually takes place when creating it.

</aside>