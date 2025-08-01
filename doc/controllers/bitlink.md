# Bitlink

```ts
const bitlinkController = new BitlinkController(client);
```

## Class Name

`BitlinkController`

## Methods

* [Update a Bitlink](../../doc/controllers/bitlink.md#update-a-bitlink)
* [Retrieve a Bitlink](../../doc/controllers/bitlink.md#retrieve-a-bitlink)
* [Get Metrics for a Bitlink by Country](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-country)
* [Get Metrics for a Bitlink by Referring Domains](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referring-domains)
* [Get a QR Code](../../doc/controllers/bitlink.md#get-a-qr-code)
* [Get Metrics for a Bitlink by City](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-city)
* [Get Metrics for a Bitlink by Device Type](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-device-type)
* [Get Metrics for a Bitlink by Referrers by Domain](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referrers-by-domain)
* [Get Metrics for a Bitlink by Referrers](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referrers)


# Update a Bitlink

Updates fields in the specified link.

```ts
async updateABitlink(
  bitlink: string,
  accept: string,
  body: UpdateABitlinkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS27>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateABitlinkRequest`](../../doc/models/update-a-bitlink-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS27`](../../doc/models/success27.md).

## Example Usage

```ts
const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

const body: UpdateABitlinkRequest = {
  references: {
    in9: 'occaecat non ipsum exercitation',
  },
  archived: true,
  isDeleted: true,
  tags: [
    'Excepteur',
    'Lorem do'
  ],
  createdAt: 'officia adipisicing ut',
  title: 'deserunt consequat',
  deeplinks: [
    {
      value: '<Error: Too many levels of nesting to fake this schema>',
    },
    {
      value: '<Error: Too many levels of nesting to fake this schema>',
    }
  ],
  createdBy: 'proident eu',
  longUrl: 'fugiat in consectetur',
  clientId: 'consectetur reprehenderit',
  customBitlinks: [
    'do ea',
    'est do incididunt'
  ],
  link: 'cupidatat esse amet',
  launchpadIds: [
    'laborum deserunt eiusmod ut',
    'U'
  ],
  id: 'ad quis',
};

try {
  const { result, ...httpResponse } = await bitlinkController.updateABitlink(
    bitlink,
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
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Retrieve a Bitlink

Returns information for the specified link.

```ts
async retrieveABitlink(
  bitlink: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS27>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS27`](../../doc/models/success27.md).

## Example Usage

```ts
const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinkController.retrieveABitlink(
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
  "references": {
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Metrics for a Bitlink by Country

Returns the country origins of click traffic for the specified link.

```ts
async getMetricsForABitlinkByCountry(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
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
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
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

const bitlink = 'bit.ly/12a4b6c';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByCountry(
    unit,
    units,
    size,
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
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Metrics for a Bitlink by Referring Domains

Returns the referring domain click counts for the specified link.

```ts
async getMetricsForABitlinkByReferringDomains(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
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
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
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

const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByReferringDomains(
    unit,
    units,
    size,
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
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get a QR Code

Generates a QR code for a Bitlink.

```ts
async getAQRCode(
  color: string,
  excludeBitlyLogo: boolean,
  imageFormat: string,
  bitlink: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS31>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `color` | `string` | Query, Required | A color denoted in hexidecimal RGB format |
| `excludeBitlyLogo` | `boolean` | Query, Required | Removes the Bitly logo from the center of the generated QR image |
| `imageFormat` | `string` | Query, Required | Determines the image format of the returned QR code |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS31`](../../doc/models/success31.md).

## Example Usage

```ts
const color = '1133ff';

const excludeBitlyLogo = false;

const imageFormat = 'svg';

const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinkController.getAQRCode(
    color,
    excludeBitlyLogo,
    imageFormat,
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
  "qr_code": "adipisicing non qui",
  "link": "adipisicing incididunt do",
  "id": "esse elit ex"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |


# Get Metrics for a Bitlink by City

Returns the city origins of click traffic for the specified link.

```ts
async getMetricsForABitlinkByCity(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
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
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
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

const bitlink = 'bit.ly/12a4b6c';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByCity(
    unit,
    units,
    size,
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
  "units": 15458905,
  "facet": "referrers_by_domain",
  "unit_reference": "esse",
  "unit": "mini",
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
    "other_city_clicks": 76143487,
    "no_city_clicks": 17045656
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
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Metrics for a Bitlink by Device Type

Returns the device types generating click traffic to the specified link.

```ts
async getMetricsForABitlinkByDeviceType(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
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
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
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

const bitlink = 'bit.ly/12a4b6c';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByDeviceType(
    unit,
    units,
    size,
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
  "units": 81785721,
  "facet": "shorten_counts",
  "unit_reference": "ad of",
  "unit": "elit nostrud quis cupidatat dolore",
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
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Metrics for a Bitlink by Referrers by Domain

Returns click metrics grouped by referrers for the specified link.

```ts
async getMetricsForABitlinkByReferrersByDomain(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS34>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `number` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `number` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS34`](../../doc/models/success34.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const size = 10;

const unitReference = '01/02/2006 22:04:05';

const bitlink = 'bit.ly/12a4b6c';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByReferrersByDomain(
    unit,
    units,
    size,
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
  "units": -15937648,
  "facet": "referrers_by_domains",
  "referrers_by_domain": [
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "aliqua nisi Duis velit"
    },
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "ut labore eiusmod"
    }
  ],
  "unit_reference": "aliquip ipsum aliqua",
  "unit": "eu culpa in in qui"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Metrics for a Bitlink by Referrers

Returns referrer click counts for the specified link.

```ts
async getMetricsForABitlinkByReferrers(
  unit: string,
  units: number,
  size: number,
  unitReference: string,
  bitlink: string,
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
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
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

const bitlink = 'bit.ly/12a4b6c';

const accept = 'text/csv';

try {
  const { result, ...httpResponse } = await bitlinkController.getMetricsForABitlinkByReferrers(
    unit,
    units,
    size,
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
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

