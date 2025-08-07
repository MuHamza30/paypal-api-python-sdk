
# Vault Instruction

Base vaulting specification. The object can be extended for specific use cases within each payment_source that supports vaulting.

## Structure

`VaultInstruction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `store_in_vault` | `str` | Required, Constant | Defines how and when the payment source gets vaulted.<br><br>**Value**: `'ON_SUCCESS'` |

## Example (as JSON)

```json
{
  "store_in_vault": "ON_SUCCESS"
}
```

