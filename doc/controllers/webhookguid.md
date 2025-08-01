# Webhookguid

```ts
const webhookguidController = new WebhookguidController(client);
```

## Class Name

`WebhookguidController`

## Methods

* [Retrieve Webhook](../../doc/controllers/webhookguid.md#retrieve-webhook)
* [Update Webhook](../../doc/controllers/webhookguid.md#update-webhook)
* [Delete Webhook](../../doc/controllers/webhookguid.md#delete-webhook)
* [Verify Webhook](../../doc/controllers/webhookguid.md#verify-webhook)


# Retrieve Webhook

Returns a webhook.

```ts
async retrieveWebhook(
  webhookGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS37>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS37`](../../doc/models/success37.md).

## Example Usage

```ts
const webhookGuid = 'Wa1bcDefG23';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await webhookGuidController.retrieveWebhook(
    webhookGuid,
    accept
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
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Update Webhook

Update a webhook

```ts
async updateWebhook(
  webhookGuid: string,
  accept: string,
  body: UpdateWebhookRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS37>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateWebhookRequest`](../../doc/models/update-webhook-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS37`](../../doc/models/success37.md).

## Example Usage

```ts
const webhookGuid = 'Wa1bcDefG23';

const accept = 'application/json';

const body: UpdateWebhookRequest = {
  guid: 'webhookGUID',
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
  const { result, ...httpResponse } = await webhookGuidController.updateWebhook(
    webhookGuid,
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


# Delete Webhook

Deletes a webhook.

```ts
async deleteWebhook(
  webhookGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const webhookGuid = 'Wa1bcDefG23';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await webhookGuidController.deleteWebhook(
    webhookGuid,
    accept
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Verify Webhook

Sends ping event to test webhook configuration.

```ts
async verifyWebhook(
  webhookGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS37>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS37`](../../doc/models/success37.md).

## Example Usage

```ts
const webhookGuid = 'Wa1bcDefG23';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await webhookGuidController.verifyWebhook(
    webhookGuid,
    accept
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
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

