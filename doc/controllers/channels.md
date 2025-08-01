# Channels

```ts
const channelsController = new ChannelsController(client);
```

## Class Name

`ChannelsController`

## Methods

* [Create Channel](../../doc/controllers/channels.md#create-channel)
* [Retrieve Channels](../../doc/controllers/channels.md#retrieve-channels)


# Create Channel

Creates a new channel.

```ts
async createChannel(
  accept: string,
  body: CreateChannelRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS48>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateChannelRequest`](../../doc/models/create-channel-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS48`](../../doc/models/success48.md).

## Example Usage

```ts
const accept = 'application/json';

const body: CreateChannelRequest = {
  groupGuid: 'cupidatat reprehenderi',
  guid: 'in labore',
  name: 'exercitation',
  modified: 'ea',
  created: 'Lorem id',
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
  const { result, ...httpResponse } = await channelsController.createChannel(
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


# Retrieve Channels

Returns the channels available to a user.

```ts
async retrieveChannels(
  groupGuid: string,
  campaignGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS51>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Query, Required | A GUID for a Bitly group |
| `campaignGuid` | `string` | Query, Required | A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS51`](../../doc/models/success51.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const campaignGuid = 'Ca1bcd2EFGh';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await channelsController.retrieveChannels(
    groupGuid,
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
  "channels": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ]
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

