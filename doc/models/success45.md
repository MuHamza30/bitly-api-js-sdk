
# SUCCESS45

## Structure

`SUCCESS45`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `login` | `string` | Required | - |
| `isActive` | `boolean` | Required | - |
| `created` | `string` | Required | - |
| `modified` | `string` | Required | - |
| `is2faEnabled` | `boolean` | Required | - |
| `name` | `string` | Required | - |
| `emails` | [`Email[]`](../../doc/models/email.md) | Required | - |
| `isSsoUser` | `boolean` | Required | - |
| `defaultGroupGuid` | `string` | Required | - |

## Example (as JSON)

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

