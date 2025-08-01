# Clicks

```ts
const clicksController = new ClicksController(client);
```

## Class Name

`ClicksController`

## Methods

* [Get Clicks for a Bitlink](../../doc/controllers/clicks.md#get-clicks-for-a-bitlink)
* [Get a Clicks Summary for a Bitlink](../../doc/controllers/clicks.md#get-a-clicks-summary-for-a-bitlink)


# Get Clicks for a Bitlink

Returns the click counts for the specified link in an array based on a date.

```ts
async getClicksForABitlink(
  unit: string,
  units: number,
  unitReference: string,
  bitlink: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS25>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS25`](../../doc/models/success25.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await clicksController.getClicksForABitlink(
    unit,
    units,
    unitReference,
    bitlink,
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
  "units": 29821187,
  "unit_reference": "cillum",
  "unit": "week",
  "link_clicks": [
    {
      "date": "qui eu",
      "clicks": -72409576
    },
    {
      "date": "aliqua cupidatat",
      "clicks": -78363135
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


# Get a Clicks Summary for a Bitlink

Returns the click counts for the specified link rolled up into a single field.

```ts
async getAClicksSummaryForABitlink(
  unit: string,
  units: number,
  unitReference: string,
  bitlink: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS26>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS26`](../../doc/models/success26.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await clicksController.getAClicksSummaryForABitlink(
    unit,
    units,
    unitReference,
    bitlink,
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
  "units": 96534090,
  "unit": "minute",
  "total_clicks": -46486521,
  "unit_reference": "laborum laboris dolor cillum"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

