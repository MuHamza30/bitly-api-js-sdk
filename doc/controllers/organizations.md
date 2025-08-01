# Organizations

```ts
const organizationsController = new OrganizationsController(client);
```

## Class Name

`OrganizationsController`


# Retrieve Organizations

Retrieve a list of organizations.

```ts
async retrieveOrganizations(
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS4>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS4`](../../doc/models/success4.md).

## Example Usage

```ts
const accept = 'application/json';

try {
  const { result, ...httpResponse } = await organizationsController.retrieveOrganizations(accept);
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
  "organizations": [
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_display_name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_family": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_display_name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_family": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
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

