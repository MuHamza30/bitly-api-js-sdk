
# Update a Bitlink Request

## Structure

`UpdateABitlinkRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `references` | [`References7`](../../doc/models/references-7.md) | Required | - |
| `archived` | `boolean` | Required | - |
| `isDeleted` | `boolean` | Required | - |
| `tags` | `string[]` | Required | - |
| `createdAt` | `string` | Required | - |
| `title` | `string` | Required | - |
| `deeplinks` | [`Deeplink[]`](../../doc/models/deeplink.md) | Required | - |
| `createdBy` | `string` | Required | - |
| `longUrl` | `string` | Required | - |
| `clientId` | `string` | Required | - |
| `customBitlinks` | `string[]` | Required | - |
| `link` | `string` | Required | - |
| `launchpadIds` | `string[]` | Required | - |
| `id` | `string` | Required | - |

## Example (as JSON)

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

