# Custombitlinks

```ts
const custombitlinksController = new CustombitlinksController(client);
```

## Class Name

`CustombitlinksController`


# Add Custom Bitlink

Add a keyword (or "custom back-half") to a Bitlink with a Custom Domain (domains must match). This endpoint can also be used for initial redirects to a link.

```ts
async addCustomBitlink(
  accept: string,
  body: AddCustomBitlinkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS40>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`AddCustomBitlinkRequest`](../../doc/models/add-custom-bitlink-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS40`](../../doc/models/success40.md).

## Example Usage

```ts
const accept = 'application/json';

const body: AddCustomBitlinkRequest = {
  bitlinkId: 'chauncey.ly/1234abcd',
  customBitlink: 'chauncey.ly/documentation',
};

try {
  const { result, ...httpResponse } = await customBitlinksController.addCustomBitlink(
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
  "bitlink": {
    "references": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "archived": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "is_deleted": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "tags": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_at": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "title": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "deeplinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_by": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "long_url": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "client_id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "custom_bitlinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "link": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "launchpad_ids": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  },
  "bitlink_history": [
    {
      "hash": "sit dolore commodo Ut qui",
      "uuid": "ex amet dolor",
      "keyword": "aute labore",
      "created": "sed laboris ut occaecat",
      "group_guid": "quis et sit dolor",
      "first_created": "quis dolor dolo",
      "is_active": false,
      "long_url": "ipsum ad aute ullamco",
      "deactivated": "exercitation ipsum ad aute",
      "bsd": "est proident ullamco veniam",
      "login": "cillum veniam reprehenderit Excepteur"
    },
    {
      "hash": "sit est",
      "uuid": "labore minim dolore veniam tempor",
      "keyword": "cillum ut voluptate consectetur Ut",
      "created": "Lorem exercitation sunt aliquip in",
      "group_guid": "nulla in",
      "first_created": "incididunt mollit qui",
      "is_active": true,
      "long_url": "ut mollit",
      "deactivated": "veniam laborum commodo",
      "bsd": "in proident reprehenderit labore",
      "login": "est nostrud dolore cupidatat"
    }
  ],
  "custom_bitlink": "occaecat"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTError`](../../doc/models/badrequest-error.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDError`](../../doc/models/upgraderequired-error.md) |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 409 | Conflict | [`ConflictError`](../../doc/models/conflict-error.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYError`](../../doc/models/unprocessableentity-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |

