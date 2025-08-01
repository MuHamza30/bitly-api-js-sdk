# User

```ts
const userController = new UserController(client);
```

## Class Name

`UserController`

## Methods

* [Update a User](../../doc/controllers/user.md#update-a-user)
* [Retrieve a User](../../doc/controllers/user.md#retrieve-a-user)
* [Get Platform Limits](../../doc/controllers/user.md#get-platform-limits)


# Update a User

Update fields in the user

```ts
async updateAUser(
  accept: string,
  body: UpdateAUserRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS45>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAUserRequest`](../../doc/models/update-a-user-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS45`](../../doc/models/success45.md).

## Example Usage

```ts
const accept = 'application/json';

const body: UpdateAUserRequest = {
  defaultGroupGuid: '',
  name: 'Chauncey McPufferson',
};

try {
  const { result, ...httpResponse } = await userController.updateAUser(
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
  "login": "proident dolore Duis",
  "is_active": true,
  "created": "veniam voluptate ea eu",
  "modified": "aliquip aute ea magna",
  "is_2fa_enabled": false,
  "name": "dolore",
  "emails": [
    {
      "is_primary": true,
      "is_verified": true,
      "email": "est deserunt ea"
    },
    {
      "is_primary": false,
      "is_verified": true,
      "email": "Ut do quis"
    }
  ],
  "is_sso_user": true,
  "default_group_guid": "officia dolore anim exercitation"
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


# Retrieve a User

Returns information for the current authenticated user.

```ts
async retrieveAUser(
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS45>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS45`](../../doc/models/success45.md).

## Example Usage

```ts
const accept = 'application/json';

try {
  const { result, ...httpResponse } = await userController.retrieveAUser(accept);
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
  "login": "fugiat anim ea",
  "is_active": true,
  "created": "Lorem",
  "modified": "aute exercitation eiusmod minim cillum",
  "is_2fa_enabled": false,
  "name": "mollit nostrud nisi",
  "emails": [
    {
      "is_primary": true,
      "is_verified": false,
      "email": "dolor aliqua"
    },
    {
      "is_primary": true,
      "is_verified": false,
      "email": "irure ad"
    }
  ],
  "is_sso_user": false,
  "default_group_guid": "qui Duis commodo"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Get Platform Limits

Fetch all platform limits and counts available for an organization

```ts
async getPlatformLimits(
  path: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS47>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `string` | Query, Required | The specific path for which information is requested |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS47`](../../doc/models/success47.md).

## Example Usage

```ts
const path = '/organizations/{organization_guid}';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await userController.getPlatformLimits(
    path,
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
  "platform_limits": [
    {
      "endpoint": "Ut culpa qui",
      "methods": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ]
    },
    {
      "endpoint": "enim esse dolor",
      "methods": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ]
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

