
# Deeplink 3

## Structure

`Deeplink3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `appUriPath` | `string` | Required | - |
| `installType` | `string` | Required | - |
| `installUrl` | `string` | Required | - |
| `appId` | `string` | Required | - |

## Example (as JSON)

```json
{
  "app_uri_path": "/store?id=123456",
  "install_type": "promote_install",
  "install_url": "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
  "app_id": "com.bitly.app"
}
```

