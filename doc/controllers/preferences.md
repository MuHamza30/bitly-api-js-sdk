# Preferences

```ts
const preferencesController = new PreferencesController(client);
```

## Class Name

`PreferencesController`

## Methods

* [Retrieve Group Preferences](../../doc/controllers/preferences.md#retrieve-group-preferences)
* [Update Group Preferences](../../doc/controllers/preferences.md#update-group-preferences)


# Retrieve Group Preferences

Returns preferences for the specified group.

```ts
async retrieveGroupPreferences(
  groupGuid: string,
  accept: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS9>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS9`](../../doc/models/success9.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

try {
  const { result, ...httpResponse } = await preferencesController.retrieveGroupPreferences(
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENError`](../../doc/models/forbidden-error.md) |
| 404 | Not Found | [`NOTFOUNDError`](../../doc/models/notfound-error.md) |
| 500 | Internal Server Error | [`INTERNALERROR`](../../doc/models/internalerror.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEError`](../../doc/models/temporarilyunavailable-error.md) |


# Update Group Preferences

Updates preferences for a group.

```ts
async updateGroupPreferences(
  groupGuid: string,
  accept: string,
  body: UpdateGroupPreferencesRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SUCCESS9>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateGroupPreferencesRequest`](../../doc/models/update-group-preferences-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SUCCESS9`](../../doc/models/success9.md).

## Example Usage

```ts
const groupGuid = 'group_guid6';

const accept = 'application/json';

const body: UpdateGroupPreferencesRequest = {
  groupGuid: 'reprehenderi',
  domainPreference: 'enim nisi quis mollit',
};

try {
  const { result, ...httpResponse } = await preferencesController.updateGroupPreferences(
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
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

