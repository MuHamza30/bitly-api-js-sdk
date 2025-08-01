# Groupguid

```ts
const groupguidController = new GroupguidController(client);
```

## Class Name

`GroupguidController`

## Methods

* [Update a Group](../../doc/controllers/groupguid.md#update-a-group)
* [Retrieve a Group](../../doc/controllers/groupguid.md#retrieve-a-group)
* [Get Click Metrics for a Group by Referring Networks](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-referring-networks)
* [Retrieve Tags by Group](../../doc/controllers/groupguid.md#retrieve-tags-by-group)
* [Get Clicks by Group](../../doc/controllers/groupguid.md#get-clicks-by-group)
* [Group Overrides](../../doc/controllers/groupguid.md#group-overrides)
* [Get Click Metrics for a Group by Device Type](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-device-type)
* [Get Click Metrics for a Group by Country](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-country)
* [Get Click Metrics for a Group by City](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-city)
* [Retrieve Group Shorten Counts](../../doc/controllers/groupguid.md#retrieve-group-shorten-counts)


# Update a Group

Updates the details of a group.

```ts
async updateAGroup(
  groupGuid: string,
  accept: string,
  body: UpdateAGroupRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS14>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAGroupRequest`](../../doc/models/update-a-group-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS14`](../../doc/models/success14.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

const body: UpdateAGroupRequest = {
  bsds: [
    'chauncey.ly'
  ],
  name: 'My New Group',
  organizationGuid: '',
};

try {
  const { result, ...httpResponse } = await groupGuidController.updateAGroup(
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
  "references": {
    "consectetur_70": "ven",
    "fugiat4": "nulla qui sed"
  },
  "name": "dolore ut",
  "bsds": [
    "veniam cupidatat incididunt",
    "in culpa non sint"
  ],
  "created": "ea do sit cillum",
  "is_active": true,
  "modified": "reprehenderit sit voluptate",
  "organization_guid": "eiusmod qui ullamco ipsum",
  "role": "dolor",
  "guid": "dolor nisi tempor do"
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


# Retrieve a Group

Returns details for a group.

```ts
async retrieveAGroup(
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS15>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS15`](../../doc/models/success15.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.retrieveAGroup(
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
  "references": {
    "nulla_e56": "amet sed ut"
  },
  "name": "aliquip Duis deserunt",
  "bsds": [
    "enim venia",
    "velit officia"
  ],
  "created": "reprehenderit sunt laboris adipisicing nisi",
  "is_active": false,
  "modified": "et eu",
  "organization_guid": "in dolore",
  "role": "commodo occaecat",
  "guid": "ven"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Click Metrics for a Group by Referring Networks

Returns metrics by referring networks for the specified group's links.

```ts
async getClickMetricsForAGroupByReferringNetworks(
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS16`](../../doc/models/success16.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.getClickMetricsForAGroupByReferringNetworks(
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
  "units": 29800491,
  "facet": "shorten_counts",
  "unit_reference": "et Lorem dolor",
  "unit": "eu nulla",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Retrieve Tags by Group

Returns the tags currently used in the specified group. Maximum 1000.

```ts
async retrieveTagsByGroup(
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS17>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS17`](../../doc/models/success17.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.retrieveTagsByGroup(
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
  "tags": [
    "ea commodo aute occaecat",
    "nulla commodo dolore"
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


# Get Clicks by Group

get number of clicks on bitlinks in a group

```ts
async getClicksByGroup(
  unit: string,
  units: number,
  unitReference: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS18>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS18`](../../doc/models/success18.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.getClicksByGroup(
    unit,
    units,
    unitReference,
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
  "units": 26881122,
  "data": [
    {
      "count": -43346718,
      "ts": "esse in sint"
    },
    {
      "count": -7992992,
      "ts": "enim fugiat non"
    }
  ],
  "unit_reference": "Ut consectetur",
  "unit": "sed"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Group Overrides

retrieves all account overrides matching specified group_guid and bsd query filters.

```ts
async groupOverrides(
  groupGuid: string,
  createdAfter: number,
  limit: number,
  offset: number,
  bsd: string,
  groupGuidTemplate: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS19>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Query, Required | GUIDs for a Bitly group |
| `createdAfter` | `number` | Query, Required | Timestamp as an integer unix epoch |
| `limit` | `number` | Query, Required | limit the amount of results returned |
| `offset` | `number` | Query, Required | set the starting index of the result set |
| `bsd` | `string` | Query, Required | a branded short domains to filter results |
| `groupGuidTemplate` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS19`](../../doc/models/success19.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const createdAfter = 1501027200;

const limit = 50;

const offset = 50;

const bsd = 'consequat nisi pariatur enim';

const groupGuidTemplate = 'group_guidTemplate6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.groupOverrides(
    groupGuid,
    createdAfter,
    limit,
    offset,
    bsd,
    groupGuidTemplate,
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
  "overrides": [
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "total_count": 44902084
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


# Get Click Metrics for a Group by Device Type

Returns the device types generating click traffic to the specified group's links.

```ts
async getClickMetricsForAGroupByDeviceType(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS20>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS20`](../../doc/models/success20.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const size = 10;

const unitReference = '01/02/2006 22:04:05';

const groupGuid = 'group_guid6';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await groupGuidController.getClickMetricsForAGroupByDeviceType(
    unit,
    units,
    size,
    unitReference,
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
  "units": -71186860,
  "facet": "cities",
  "unit_reference": "consectetur veniam",
  "unit": "pariatur nisi",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Get Click Metrics for a Group by Country

Returns the geographic origins of click traffic by country for the specified group.

```ts
async getClickMetricsForAGroupByCountry(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS16`](../../doc/models/success16.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const size = 10;

const unitReference = '01/02/2006 22:04:05';

const groupGuid = 'group_guid6';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await groupGuidController.getClickMetricsForAGroupByCountry(
    unit,
    units,
    size,
    unitReference,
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
  "units": 97484401,
  "facet": "cities",
  "unit_reference": "mollit",
  "unit": "elit ut adipisicing",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Get Click Metrics for a Group by City

Returns the geographic origins of click traffic by city for the specified group.

```ts
async getClickMetricsForAGroupByCity(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS22>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS22`](../../doc/models/success22.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const size = 10;

const unitReference = '01/02/2006 22:04:05';

const groupGuid = 'group_guid6';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await groupGuidController.getClickMetricsForAGroupByCity(
    unit,
    units,
    size,
    unitReference,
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
  "units": -32365585,
  "facet": "referring_domains",
  "unit_reference": "consectetur ea ullamco mollit sed",
  "unit": "ad pariatur",
  "metrics": [
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "other_metrics": {
    "other_city_clicks": -89916026,
    "no_city_clicks": 48588317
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


# Retrieve Group Shorten Counts

Returns all the shorten counts for a group.

```ts
async retrieveGroupShortenCounts(
  unit: string,
  units: number,
  unitReference: string,
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS1`](../../doc/models/success1.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await groupGuidController.retrieveGroupShortenCounts(
    unit,
    units,
    unitReference,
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
  "units": -29154403,
  "facet": "referring_domains",
  "unit_reference": "consequat mollit velit consectetur officia",
  "unit": "in eiusmod consectetur nostrud o",
  "metrics": [
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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

