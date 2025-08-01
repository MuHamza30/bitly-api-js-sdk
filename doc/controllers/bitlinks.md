# Bitlinks

```ts
const bitlinksController = new BitlinksController(client);
```

## Class Name

`BitlinksController`

## Methods

* [Retrieve Bitlinks by Group](../../doc/controllers/bitlinks.md#retrieve-bitlinks-by-group)
* [Bulk Update Bitlinks](../../doc/controllers/bitlinks.md#bulk-update-bitlinks)
* [Retrieve Sorted Bitlinks for Group](../../doc/controllers/bitlinks.md#retrieve-sorted-bitlinks-for-group)
* [Create a Bitlink](../../doc/controllers/bitlinks.md#create-a-bitlink)


# Retrieve Bitlinks by Group

Returns a paginated collection of Bitlinks for a group.

```ts
async retrieveBitlinksByGroup(
  size: number,
  page: number,
  keyword: string,
  query: string,
  createdBefore: number,
  createdAfter: number,
  modifiedAfter: number,
  archived: string,
  deeplinks: string,
  domainDeeplinks: string,
  campaignGuid: string,
  channelGuid: string,
  customBitlink: string,
  tags: string,
  launchpadIds: string,
  encodingLogin: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS11>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `page` | `number` | Query, Required | Integer specifying the numbered result at which to start |
| `keyword` | `string` | Query, Required | Custom keyword to filter on history entries |
| `query` | `string` | Query, Required | the value that you would like to search |
| `createdBefore` | `number` | Query, Required | Timestamp as an integer unix epoch |
| `createdAfter` | `number` | Query, Required | Timestamp as an integer unix epoch |
| `modifiedAfter` | `number` | Query, Required | Timestamp as an integer unix epoch |
| `archived` | `string` | Query, Required | Whether or not to include archived bitlinks |
| `deeplinks` | `string` | Query, Required | Filter to only Bitlinks that contain deeplinks |
| `domainDeeplinks` | `string` | Query, Required | Filter to only Bitlinks that contain deeplinks configured with a custom domain |
| `campaignGuid` | `string` | Query, Required | Filter to return only links for the given campaign GUID, can be provided |
| `channelGuid` | `string` | Query, Required | Filter to return only links for the given channel GUID, can be provided, overrides all other parameters |
| `customBitlink` | `string` | Query, Required | - |
| `tags` | `string` | Query, Required | filter by given tags |
| `launchpadIds` | `string` | Query, Required | filter by launchpad id |
| `encodingLogin` | `string` | Query, Required | Filter by the login of the authenticated user that created the Bitlink |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS11`](../../doc/models/success11.md).

## Example Usage

```ts
const size = 10;

const page = 1;

const keyword = 'chauncey';

const query = 'api';

const createdBefore = 1501027200;

const createdAfter = 1501027200;

const modifiedAfter = 1501027200;

const archived = 'both';

const deeplinks = 'both';

const domainDeeplinks = 'both';

const campaignGuid = 'Ca1bcd2EFGh';

const channelGuid = 'Ha1bc2DefGh';

const customBitlink = 'both';

const tags = 'bitly';

const launchpadIds = 'M1234567890';

const encodingLogin = 'chauncey';

const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinksController.retrieveBitlinksByGroup(
    size,
    page,
    keyword,
    query,
    createdBefore,
    createdAfter,
    modifiedAfter,
    archived,
    deeplinks,
    domainDeeplinks,
    campaignGuid,
    channelGuid,
    customBitlink,
    tags,
    launchpadIds,
    encodingLogin,
    groupGuid,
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
  "pagination": {
    "total": 3530056,
    "size": 60402546,
    "prev": "est in sint ea ",
    "page": -47721514,
    "next": "dolor sit ullamco officia"
  },
  "links": [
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
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Bulk Update Bitlinks

Bulk update can add or remove tags or archive up to 100 links at a time; The response includes a list of bitlink ids that were updated.

```ts
async bulkUpdateBitlinks(
  groupGuid: string,
  accept: string,
  body: BulkUpdateBitlinksRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS12>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`BulkUpdateBitlinksRequest`](../../doc/models/bulk-update-bitlinks-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS12`](../../doc/models/success12.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

const body: BulkUpdateBitlinksRequest = {
  action: 'edit_tags',
  links: [
    'bit.ly/1234abcd',
    'bit.ly/5678efgh'
  ],
  addTags: [
    'tag1',
    'tag2'
  ],
};

try {
  const { result, ...httpResponse } = await bitlinksController.bulkUpdateBitlinks(
    groupGuid,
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
  "links": [
    "occaecat reprehenderit esse ut cupidatat",
    "aliquip anim qui enim sunt"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Retrieve Sorted Bitlinks for Group

Returns a list of Bitlinks sorted by group.

```ts
async retrieveSortedBitlinksForGroup(
  unit: string,
  units: number,
  unitReference: string,
  size: number,
  groupGuid: string,
  sort: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS13>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | A unit of time |
| `units` | `number` | Query, Required | An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `sort` | `string` | Template, Required | (Required) The type of sorting that you would like to do |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS13`](../../doc/models/success13.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const size = 10;

const groupGuid = 'group_guid6';

const sort = 'clicks';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinksController.retrieveSortedBitlinksForGroup(
    unit,
    units,
    unitReference,
    size,
    groupGuid,
    sort,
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
  "sorted_links": [
    {
      "clicks": -72831963,
      "id": "aute ex"
    },
    {
      "clicks": 56827849,
      "id": "velit eiusmod ex ull"
    }
  ],
  "links": [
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
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Create a Bitlink

Converts a long url to a Bitlink and sets additional parameters. You may see errors returned from this endpoint - "BRANDED_LINK_MONTHLY_LIMIT_EXCEEDED" occurs if you have shortened more links than your account is configured for for the month, and "DNS_CONFIGURATION_ERROR" occurs if you are attempting to shorten links against a custom domain which doesn't have DNS properly configured.

```ts
async createABitlink(
  accept: string,
  body: CreateABitlinkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS36>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateABitlinkRequest`](../../doc/models/create-a-bitlink-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS36`](../../doc/models/success36.md).

## Example Usage

```ts
const accept = 'application/json';

const body: CreateABitlinkRequest = {
  domain: 'bit.ly',
  title: 'Bitly API Documentation',
  groupGuid: '',
  tags: [
    'bitly',
    'api'
  ],
  deeplinks: [
    {
      appUriPath: '/store?id=123456',
      installType: 'promote_install',
      installUrl: 'https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US',
      appId: 'com.bitly.app',
    }
  ],
  longUrl: 'https://dev.bitly.com',
};

try {
  const { result, ...httpResponse } = await bitlinksController.createABitlink(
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
    "quis_6": "consequat"
  },
  "archived": false,
  "is_deleted": true,
  "tags": [
    "pariatur enim do Excepteur",
    "aliqua eu"
  ],
  "created_at": "officia cillum eiusmod",
  "title": "adipisicing minim",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "culpa aute reprehenderit qui",
  "long_url": "",
  "client_id": "exercitation",
  "custom_bitlinks": [
    "id aliqua",
    "laborum irure sun"
  ],
  "link": "pariatur elit dolore est",
  "launchpad_ids": [
    "",
    "magna"
  ],
  "id": "incididunt fugiat velit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 417 | Expectation Failed | [`EXPECTATIONFAILEDError`](../../doc/models/expectationfailed-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 429 | Too Many Requests | [`TOOMANYREQUESTSError`](../../doc/models/toomanyrequests-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

