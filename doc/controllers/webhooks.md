# Webhooks

```ts
const webhooksController = new WebhooksController(client);
```

## Class Name

`WebhooksController`


# Create Webhook

Creates a webhook.

```ts
async createWebhook(
  accept: string,
  body: CreateWebhookRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CREATED5>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateWebhookRequest`](../../doc/models/create-webhook-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CREATED5`](../../doc/models/created5.md).

## Example Usage

```ts
const accept = 'application/json';

const body: CreateWebhookRequest = {
  name: 'My Webhook',
  url: 'your-webhook-url',
  groupGuid: '',
  isActive: true,
  organizationGuid: '',
  clientId: 'your-oauth-id',
  clientSecret: 'your-oauth-secret',
  oauthUrl: 'your-oauth-url',
  event: 'decodes',
};

try {
  const { result, ...httpResponse } = await webhooksController.createWebhook(
    accept,
    body
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "references": {
    "ut0": "officia est cupidatat fugiat",
    "dolore": "laborum non Duis sit",
    "aliquip_934": "minim aliquip labore"
  },
  "status": "commodo ut",
  "modified_by": "aliquip anim",
  "name": "minim",
  "created": "anim sit aute",
  "url": "mollit dolore adipisicing in",
  "deactivated": "anim Ut nisi",
  "fetch_tags": true,
  "is_active": false,
  "modified": "tempor Excepteur cupidatat officia ea",
  "organization_guid": "laboris dolor cillum",
  "client_id": "Duis",
  "group_guid": "velit",
  "client_secret": "do non fugiat amet",
  "oauth_url": "consequat qui laboris consectetur",
  "guid": "nisi dolor Excepteur nostrud commodo",
  "event": "ipsum amet adipisicing deserunt"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

