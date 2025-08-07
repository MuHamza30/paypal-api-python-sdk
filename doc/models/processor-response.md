
# Processor Response

The processor response information for payment requests, such as direct credit card transactions.

## Structure

`ProcessorResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `avs_code` | [`AVSCodeEnum`](../../doc/models/avs-code-enum.md) | Optional | The address verification code for Visa, Discover, Mastercard, or American Express transactions. |
| `cvv_code` | [`CVVCodeEnum`](../../doc/models/cvv-code-enum.md) | Optional | The card verification value code for for Visa, Discover, Mastercard, or American Express. |
| `response_code` | [`ProcessorResponseCodeEnum`](../../doc/models/processor-response-code-enum.md) | Optional | Processor response code for the non-PayPal payment processor errors. |
| `payment_advice_code` | [`PaymentAdviceCodeEnum`](../../doc/models/payment-advice-code-enum.md) | Optional | The declined payment transactions might have payment advice codes. The card networks, like Visa and Mastercard, return payment advice codes. |

## Example (as JSON)

```json
{
  "avs_code": "M",
  "cvv_code": "U",
  "response_code": "PPII",
  "payment_advice_code": "03"
}
```

