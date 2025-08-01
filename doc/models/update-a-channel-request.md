
# Update a Channel Request

## Structure

`UpdateAChannelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Required | - |
| `guid` | `string` | Required | - |
| `name` | `string` | Required | - |
| `modified` | `string` | Required | - |
| `created` | `string` | Required | - |
| `bitlinks` | [`Bitlink3[]`](../../doc/models/bitlink-3.md) | Required | - |

## Example (as JSON)

```json
{
  "group_guid": "ipsum fugiat consectetur laboris labore",
  "guid": "cupidatat",
  "name": "aliqua",
  "modified": "sed est amet cupidatat",
  "created": "enim commodo ipsum Ut",
  "bitlinks": [
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

