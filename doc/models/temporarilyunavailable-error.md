
# TEMPORARILYUNAVAILABLE Error

## Structure

`TEMPORARILYUNAVAILABLEError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string` | Required | - |
| `errors` | [`Error[]`](../../doc/models/error.md) | Required | - |
| `resource` | `string` | Required | - |
| `description` | `string` | Required | - |

## Example (as JSON)

```json
{
  "message": "Lorem eu sit et",
  "errors": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "resource": "velit",
  "description": "dolor quis sit reprehenderit Lorem"
}
```

