# Campaignguid

```ts
const campaignguidController = new CampaignguidController(client);
```

## Class Name

`CampaignguidController`

## Methods

* [Retrieve a Campaign](../../doc/controllers/campaignguid.md#retrieve-a-campaign)
* [Update Campaign](../../doc/controllers/campaignguid.md#update-campaign)


# Retrieve a Campaign

Returns details for a campaign.

```ts
async retrieveACampaign(
  campaignGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS5>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `string` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS5`](../../doc/models/success5.md).

## Example Usage

```ts
const campaignGuid = 'Ca1bcd2EFGh';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await campaignGuidController.retrieveACampaign(
    campaignGuid,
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
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Update Campaign

Updates a campaign's details.

```ts
async updateCampaign(
  campaignGuid: string,
  accept: string,
  body: UpdateCampaignRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS5>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `string` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateCampaignRequest`](../../doc/models/update-campaign-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS5`](../../doc/models/success5.md).

## Example Usage

```ts
const campaignGuid = 'Ca1bcd2EFGh';

const accept = 'application/json';

const body: UpdateCampaignRequest = {
  groupGuid: '',
  channelGuids: [
    'Ha1bc2DefGj',
    'Ha1bc2DefGk'
  ],
  description: 'my new campaign',
  name: 'My Campaign',
};

try {
  const { result, ...httpResponse } = await campaignGuidController.updateCampaign(
    campaignGuid,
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
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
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

