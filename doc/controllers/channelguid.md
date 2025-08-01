# Channelguid

```ts
const channelguidController = new ChannelguidController(client);
```

## Class Name

`ChannelguidController`

## Methods

* [Get a Channel](../../doc/controllers/channelguid.md#get-a-channel)
* [Update a Channel](../../doc/controllers/channelguid.md#update-a-channel)


# Get a Channel

Returns a channel's details.

```ts
async getAChannel(
  channelGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS48>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `string` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS48`](../../doc/models/success48.md).

## Example Usage

```ts
const channelGuid = 'Ha1bc2DefGh';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await channelGuidController.getAChannel(
    channelGuid,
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
  "group_guid": "dolore sunt",
  "guid": "exercitation do deserunt esse commodo",
  "name": "quis aliquip in",
  "modified": "anim dolore veniam ipsum",
  "created": "dolore nostrud",
  "references": {
    "suntf6": "et dolore"
  }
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


# Update a Channel

Updates an existing channel.

```ts
async updateAChannel(
  channelGuid: string,
  accept: string,
  body: UpdateAChannelRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS48>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `string` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAChannelRequest`](../../doc/models/update-a-channel-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS48`](../../doc/models/success48.md).

## Example Usage

```ts
const channelGuid = 'Ha1bc2DefGh';

const accept = 'application/json';

const body: UpdateAChannelRequest = {
  groupGuid: 'ipsum fugiat consectetur laboris labore',
  guid: 'cupidatat',
  name: 'aliqua',
  modified: 'sed est amet cupidatat',
  created: 'enim commodo ipsum Ut',
  bitlinks: [
    {
      campaignGuid: {
        value: '<Error: Too many levels of nesting to fake this schema>',
      },
      bitlinkId: {
        value: '<Error: Too many levels of nesting to fake this schema>',
      },
    },
    {
      campaignGuid: {
        value: '<Error: Too many levels of nesting to fake this schema>',
      },
      bitlinkId: {
        value: '<Error: Too many levels of nesting to fake this schema>',
      },
    }
  ],
};

try {
  const { result, ...httpResponse } = await channelGuidController.updateAChannel(
    channelGuid,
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
  "group_guid": "dolore sunt",
  "guid": "exercitation do deserunt esse commodo",
  "name": "quis aliquip in",
  "modified": "anim dolore veniam ipsum",
  "created": "dolore nostrud",
  "references": {
    "suntf6": "et dolore"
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
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

