# Misc

```ts
const miscController = new MiscController(client);
```

## Class Name

`MiscController`

## Methods

* [Shorten a Link](../../doc/controllers/misc.md#shorten-a-link)
* [Expand a Bitlink](../../doc/controllers/misc.md#expand-a-bitlink)
* [Get BS Ds](../../doc/controllers/misc.md#get-bs-ds)
* [Retrieve O Auth App](../../doc/controllers/misc.md#retrieve-o-auth-app)


# Shorten a Link

Converts a long url to a Bitlink. You may see errors returned from this endpoint - "BRANDED_LINK_MONTHLY_LIMIT_EXCEEDED" occurs if you have shortened more links than your account is configured for for the month, and "DNS_CONFIGURATION_ERROR" occurs if you are attempting to shorten links against a custom domain which doesn't have DNS properly configured.

```ts
async shortenALink(
  accept: string,
  body: ShortenALinkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS52>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`ShortenALinkRequest`](../../doc/models/shorten-a-link-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS52`](../../doc/models/success52.md).

## Example Usage

```ts
const accept = 'application/json';

const body: ShortenALinkRequest = {
  groupGuid: '',
  domain: 'bit.ly',
  longUrl: 'https://dev.bitly.com',
};

try {
  const { result, ...httpResponse } = await miscController.shortenALink(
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
    "sunt_131": "in"
  },
  "archived": false,
  "tags": [
    "id consequat",
    "do nisi eiusmod mollit"
  ],
  "created_at": "minim quis",
  "deeplinks": [
    {
      "bitlink": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_uri_path": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "os": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "brand_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "bitlink": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_uri_path": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "os": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "brand_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "long_url": "null",
  "custom_bitlinks": [
    "esse ut amet Excepteur",
    "irure tempor consequat officia"
  ],
  "link": "cillum laborum labore consectetur",
  "id": "dolor labore laboris commodo"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 417 | Expectation Failed | [`EXPECTATIONFAILEDError`](../../doc/models/expectationfailed-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 429 | Too Many Requests | [`TOOMANYREQUESTSError`](../../doc/models/toomanyrequests-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Expand a Bitlink

Returns the short link and long URL for the specified link.

```ts
async expandABitlink(
  accept: string,
  body: ExpandABitlinkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS53>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`ExpandABitlinkRequest`](../../doc/models/expand-a-bitlink-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS53`](../../doc/models/success53.md).

## Example Usage

```ts
const accept = 'application/json';

const body: ExpandABitlinkRequest = {
  bitlinkId: 'bit.ly/12a4b6c',
};

try {
  const { result, ...httpResponse } = await miscController.expandABitlink(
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
  "long_url": "qui aliqua",
  "created_at": "deserunt nostrud aliquip cupidatat",
  "link": "elit reprehenderit exercitation",
  "id": "sed dolore"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 410 | Gone | [`GONEError`](../../doc/models/gone-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get BS Ds

Fetch all Branded Short Domains

```ts
async getBSDs(
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS54>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS54`](../../doc/models/success54.md).

## Example Usage

```ts
const accept = 'application/json';

try {
  const { result, ...httpResponse } = await miscController.getBSDs(accept);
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
  "bsds": [
    "commodo reprehenderit",
    "laborum in Ut anim"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Retrieve O Auth App

Retrieve the details for the provided OAuth App client ID

```ts
async retrieveOAuthApp(
  clientId: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS55>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Template, Required | (Required) The client ID of an OAuth app |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS55`](../../doc/models/success55.md).

## Example Usage

```ts
const clientId = '1234a56b789cd0e123456fg7h8901j123km45n6p';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await miscController.retrieveOAuthApp(
    clientId,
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
  "name": "in aliqua",
  "client_id": "ex aliqua anim commodo",
  "link": "consectetur laborum proident",
  "description": "labore"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

