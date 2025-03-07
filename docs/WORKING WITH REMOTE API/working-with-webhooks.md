---
title: Working with Webhooks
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
<br>

## Overview

In this guide, you will learn how to:

* Register and delete a webhook
* Test webhooks in the sandbox environment

## Before you get started

Before you get started, ensure that you’ve [created an access token to access the Remote API](https://remote.com/resources/api/auth-and-authorization).

## Registering a webhook

If you want to listen to one or more of the changes indicated by our webhook event types, first you need to register a webhook callback. The payload consists of the `subscribed_events` you want to listen to and the `URL` our system will call and send the identifier of the resource related to the event. The `URL` must be unique, so if you want to listen to multiple webhook event types, we suggest registering them all at once.

To see the list of available webhook event types, please refer to the API Reference documentation.

<aside>
ℹ️ If you need to update the `subscribed_events` for this webhook, you will need to first [delete the webhook](https://www.notion.so/Working-with-Webhooks-f8c1277817ce4d3db10e154e736e6547?pvs=21) and then re-register it following these same instructions.

</aside>

### Request Example

<aside>
ℹ️ When you’re ready to release your integration, replace the domain with `https://gateway.remote.com`

You can find the API documentation for the `/v1/webhook-callbacks` endpoint [here](https://remote.com/resources/api/reference#tag/Webhook-Callbacks).

</aside>

```json
$ curl --location \
     --request POST 'https://gateway.remote-sandbox.com/v1/webhook-callbacks' \
     --header 'Authorization: Bearer eyJraWQiO...' \
     --header 'Content-Type: application/json' \
     --data-raw '{
				"subscribed_events": [
					"employment.onboarding_task.completed",
					"payslip.released"
				],
				"url": "https://example.com/callback"
			}'
```

The response to this request will include an `id`. Make sure you save this ID, as you will need it to delete the webhook callback you just registered.

## Deleting a webhook

If the webhook is not needed anymore, you can delete it. 

The [delete a webhook callback endpoint](https://remote.com/resources/api/reference#operation/delete_delete_webhook_callback) is also useful if there a need to modify a webhook callback registered previously. To modify an already registered webhook callback, you'll have to delete and create it again.

### Request Example

```bash
$ curl --location \
     --request DELETE 'https://gateway.remote-sandbox.com/v1/webhook-callbacks/3548ce99-bfa1-41f8-9a2b-022c3ff0d3ab' \
     --header 'Authorization: Bearer eyJraWQiO...' 
}'
```

<aside>
ℹ️ When you’re ready to release your integration, replace the domain with `https://gateway.remote.com`

You can find the API documentation for the `/v1/webhook-callbacks` endpoint [here](https://remote.com/resources/api/reference#tag/Webhook-Callbacks).

</aside>

## Testing webhooks in Sandbox

First, you'll need to have a webhook callback registered. Then, you can use the `POST /sandbox/webhook-callbacks/trigger` endpoint to simulate triggering one of the event types. 

<aside>
ℹ️ This endpoint is **not** available in production.

</aside>

When developing your integration, you’ll usually be working with a locally running server. Your local server will typically accept connections `http://localhost:xxxx`, but our servers can’t send webhooks directly to your local server, since your local server is not exposed to the Internet. We recommend using a reverse proxy or a tunneling service such as [ngrok](https://ngrok.com/docs/secure-tunnels/tunnels/http-tunnels#local-https), to forward requests to your local server.

<aside>
🛑 **We only recommend using *ngrok* when testing in the Sandbox environment.** **Do not use the free version of *ngrok* in production**, as ngrok assigns URLs randomly.

If you forget to delete a registered webhook callback after shutting down the *ngrok* service, your randomly-assigned *ngrok* URL may get assigned to another free *ngrok* user, in which case your webhook data would get sent there.

</aside>

### Example: Testing `payslip.released` webhook event type

Suppose you want to be notified when an employee's payslip is released. After registering the `subscribed_events` and the webhook callback `URL`, send a POST request to the `/webhook-callbacks/trigger` endpoint with the required parameters and you'll receive the following response in the registered `URL`.

### Request Example

```bash
$ curl --location \
     --request POST 'https://gateway.remote-sandbox.com/v1/sandbox/webhook-callbacks/trigger' \
     --header 'Authorization: Bearer eyJraWQiO...' \
     --header 'Content-Type: application/json' \
     --data-raw '{
		    "employment_id": "5e9e8861-9ead-4a2a-a402-c130bcfac5d6",
		    "event_type": "payslip.released"
			}
```

### Webhook Event Response Example

```json
{
    "employment_id": "aab0f8c2-bef6-4b22-b61f-f3fc7357e5ca",
    "event_type": "payslip.released",
    "payslip_id": "a87c2792-sandbox-sample-payslip-693312ee2bee"
}
```

With the identifier, you can query the Remote API to get the most recent version of the resource. Specifically for the `payslip.released` event type, if the payslip exists, its identifier will be returned. Otherwise, the Remote API will return the identifier of a sample payslip file. Then, they can be checked using the [Download payslip PDF file](https://remote.com/resources/api/reference#operation/get_download_payslip_payslip) endpoint. 

<aside>
ℹ️ The sample payslip file is only displayed for testing purposes since it can take some time to have payslips in the test environment, and it does not reflect an actual payslip, as these may have different formats and information depending on each country.

</aside>
