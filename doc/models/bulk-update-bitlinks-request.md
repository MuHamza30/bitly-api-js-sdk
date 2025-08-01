
# Bulk Update Bitlinks Request

## Structure

`BulkUpdateBitlinksRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | `string` | Required | - |
| `links` | `string[]` | Required | - |
| `addTags` | `string[]` | Required | - |

## Example (as JSON)

```json
{
  "action": "edit_tags",
  "links": [
    "bit.ly/1234abcd",
    "bit.ly/5678efgh"
  ],
  "add_tags": [
    "tag1",
    "tag2"
  ]
}
```

