# Card Payments

Accept Visa and Mastercard via a hosted checkout page (Pesapal).

> [!IMPORTANT]
> **Approval Required:** Card payments are not enabled by default. Contact `hi@payd.money` (cc `compliance@payd.money`) to request access.

## Endpoint
`POST https://api.payd.money/api/v2/payments`

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | string | Yes | Your Payd username. |
| `channel` | string | Yes | Must be `"card"`. |
| `payment_method` | string | Yes | Must be `"card"`. |
| `amount` | number | Yes | Min KES 100. |
| `phone_number` | string | Yes | Customer phone (10 digits). |
| `narration` | string | Yes | Reason for payment. |
| `currency` | string | Yes | Must be `"KES"`. |
| `callback_url` | string | Yes | Webhook URL. |

## Example Request
```bash
curl -X POST https://api.payd.money/api/v2/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "your_payd_username",
    "channel": "card",
    "payment_method": "card",
    "amount": 101,
    "phone_number": "0700000000",
    "narration": "Payment for goods",
    "currency": "KES",
    "callback_url": "https://your-server.com/callback"
  }'
```

## Success Response (200 OK)
Returns a `checkout_url`. Redirect the customer to this page to enter card details.
```json
{
  "checkout_url": "https://pay.pesapal.com/...",
  "transaction_reference": "9BD114038965eR",
  "success": true
}
```

## Important Notes
*   **Settlement:** Funds settle to your balance after **48 working hours**.
*   **Minimum Amount:** KES 100.
*   **Countries:** Supports international cards, but currency must be KES.
