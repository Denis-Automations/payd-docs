# Payouts: Merchant (Kenya)

Pay to M-Pesa **Paybill** and **Till** numbers in Kenya.

## Supported Types
*   **Paybill:** Pay with an account reference (e.g., Paybill 247247).
*   **Till Number:** Pay to a Buy Goods number (e.g., Till 5432100).

## Endpoint
`POST https://api.payd.money/api/v2/payments`

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | string | Yes | Your Payd username. |
| `amount` | number | Yes | Amount in KES. |
| `currency` | string | Yes | Must be `"KES"`. |
| `phone_number` | string | Yes| Sender's phone (e.g., `+2547...`). |
| `narration` | string | Yes | Description. |
| `transaction_channel`| string | Yes | Must be `"bank"`. |
| `channel` | string | Yes | Must be `"bank"`. |
| `business_account` | string | Yes | Paybill or Till number. |
| `business_number` | string | Yes | Account number (required for Paybill). |
| `callback_url` | string | Yes | Webhook URL. |
| `wallet_type` | string | Optional | `"local"` or `"USD"`. |

## Example Request (Paybill)
```bash
curl -X POST https://api.payd.money/api/v2/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "your_payd_username",
    "amount": 12,
    "currency": "KES",
    "phone_number": "+254700000000",
    "narration": "Utility bill",
    "transaction_channel": "bank",
    "channel": "bank",
    "business_account": "247247",
    "business_number": "0000000000000",
    "callback_url": "https://your-server.com/callback"
  }'
```

> [!TIP]
> **Paybill vs Till:** For Till payments, pass any value for `business_number`. Both `transaction_channel` and `channel` must be `"bank"`.
