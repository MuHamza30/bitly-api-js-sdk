# Organizationguid

```ts
const organizationguidController = new OrganizationguidController(client);
```

## Class Name

`OrganizationguidController`

## Methods

* [Retrieve an Organization](../../doc/controllers/organizationguid.md#retrieve-an-organization)
* [Get Shorten Counts for an Organization](../../doc/controllers/organizationguid.md#get-shorten-counts-for-an-organization)
* [Get Plan Limits](../../doc/controllers/organizationguid.md#get-plan-limits)
* [Get Webhooks](../../doc/controllers/organizationguid.md#get-webhooks)


# Retrieve an Organization

Retrive details for the specified organization.

```ts
async retrieveAnOrganization(
  organizationGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS`](../../doc/models/success.md).

## Example Usage

```ts
const organizationGuid = 'organization_guid0';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await organizationGuidController.retrieveAnOrganization(
    organizationGuid,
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
    "nisi52": "in consequat",
    "ameta6": "proident eu",
    "laborumab6": "ad ut aliqua"
  },
  "name": "velit ad sint dolor in",
  "bsds": [
    "sit sunt pariatur in nulla",
    "Lorem culpa a"
  ],
  "created": "pariatur incididunt dolore adipisicing ipsum",
  "is_active": true,
  "modified": "dolore in et nostrud",
  "tier_display_name": "consectetur reprehenderit",
  "tier_family": "officia dolore aute sunt",
  "tier": "ad voluptate id proident",
  "role": "Excepteur",
  "guid": "in exercitatio"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Shorten Counts for an Organization

Returns the shorten counts for a specific organization over a specified time period.

```ts
async getShortenCountsForAnOrganization(
  unit: string,
  units: number,
  unitReference: string,
  organizationGuid: string,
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
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS1`](../../doc/models/success1.md).

## Example Usage

```ts
const unit = 'day';

const units = 5;

const unitReference = '01/02/2006 22:04:05';

const organizationGuid = 'organization_guid0';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await organizationGuidController.getShortenCountsForAnOrganization(
    unit,
    units,
    unitReference,
    organizationGuid,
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
  "units": 32237636,
  "facet": "referrers_by_domain",
  "unit_reference": "proident anim",
  "unit": "qui id incididunt",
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


# Get Plan Limits

Returns all plan limits and counts available for an organization.

```ts
async getPlanLimits(
  organizationGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS2>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS2`](../../doc/models/success2.md).

## Example Usage

```ts
const organizationGuid = 'organization_guid0';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await organizationGuidController.getPlanLimits(
    organizationGuid,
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
    "ut9c": "adipis"
  },
  "organization_guid": "sed enim",
  "plan_limits": [
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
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
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Webhooks

Fetch all webhooks available for an Organization

```ts
async getWebhooks(
  organizationGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS3>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS3`](../../doc/models/success3.md).

## Example Usage

```ts
const organizationGuid = 'organization_guid0';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await organizationGuidController.getWebhooks(
    organizationGuid,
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
  "webhooks": [
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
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

