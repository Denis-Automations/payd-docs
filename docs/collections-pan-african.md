# Collections: Pan-African

Collect payments via mobile money and bank transfers across Africa.

> [!IMPORTANT]
> **Network Discovery Required:** Call the Network Discovery API first to get dynamic `network_code` and `channel_id` values. Do **not** hardcode these.

## Endpoint
`POST https://api.payd.money/api/v3/payments`
*(Note: Uses v3 API)*

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | string | Yes | Your Payd username. |
| `account_name` | string | Yes | `"bank"` or `"phone"` (must match network type). |
| `amount` | number | Yes | Within network limits. |
| `phone_number` | string | Yes | Payer's phone (e.g., `+234...`). |
| `account_number`| string | Yes | Mobile number (with `+`) or bank account. |
| `network_code` | string | Yes | The `id` from Network Discovery API. |
| `channel_id` | string | Yes | The `selected_channel_id` from Network Discovery. |
| `redirect_url` | string | Optional| Required for South Africa hosted checkouts. |
| `narration` | string | Yes | Description of payment. |
| `currency` | string | Yes | Must match country (e.g., `NGN`, `ZAR`). |
| `callback_url` | string | Yes | Webhook URL for status. |
| `transaction_channel` | string | Yes | `"bank"` or `"phone"`. |

## Example Request (Nigeria Bank)
```bash
curl -X POST https://api.payd.money/api/v3/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "your_payd_username",
    "account_name": "bank",
    "amount": 1800,
    "phone_number": "+2340000000000",
    "account_number": "0000000000",
    "network_code": "344f1324-11fb-4875-bd74-fbb43cd2b32d",
    "channel_id": "af944f0c-ba70-47c7-86dc-1bad5a6ab4e4",
    "redirect_url": "https://your-server.com/redirect",
    "narration": "Payment for goods",
    "currency": "NGN",
    "callback_url": "https://your-server.com/callback",
    "transaction_channel": "bank"
  }'
```

## Response Variants

### 1. Mobile Money
Customer receives a prompt on their phone.
*   **Result:** `SUCCESS` / `processing`.

### 2. Bank Transfer (e.g., Nigeria)
Returns temporary bank details for the customer to pay into.
```json
{
  "bank_account": {
    "name": "PAGA",
    "account_number": "0755758717",
    "account_name": "Dummy Account Name"
  },
  "transaction_reference": "9BD110816195eR",
  "success": true
}
```

### 3. South Africa (Hosted Checkout)
Returns a `checkout_url`. Redirect the user to this URL.
```json
{
  "checkout_url": "https://secure.peachpayments.com/checkout?...",
  "transaction_reference": "9BD111705421eR",
  "success": true
}
```

> [!CAUTION]
> **South Africa:** Always use `checkout_url`, **not** the bank details returned in the object.
