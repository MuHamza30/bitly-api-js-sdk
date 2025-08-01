
# Update Webhook Request

## Structure

`UpdateWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `string` | Required | - |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `groupGuid` | `string` | Required | - |
| `isActive` | `boolean` | Required | - |
| `organizationGuid` | `string` | Required | - |
| `clientId` | `string` | Required | - |
| `clientSecret` | `string` | Required | - |
| `oauthUrl` | `string` | Required | - |
| `event` | `string` | Required | - |

## Example (as JSON)

```json
{
  "guid": "webhookGUID",
  "name": "My Webhook",
  "url": "your-webhook-url",
  "group_guid": "",
  "is_active": true,
  "organization_guid": "",
  "client_id": "your-oauth-id",
  "client_secret": "your-oauth-secret",
  "oauth_url": "your-oauth-url",
  "event": "decodes"
}
```

