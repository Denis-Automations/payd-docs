# Collections: Kenya M-Pesa

Collect payments from M-Pesa users in Kenya using **STK Push**.

## How it Works
1.  **Initiation:** POST recipient phone (07...) and amount.
2.  **STK Push:** Customer receives a prompt on their phone.
3.  **Authorization:** Customer enters PIN.
4.  **Outcome:** Payd sends a webhook to your `callback_url`.

## Endpoint
`POST https://api.payd.money/api/v2/payments`

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | string | Yes | Your Payd account username. |
| `channel` | string | Yes | Must be `"MPESA"`. |
| `amount` | number | Yes | Min 10, Max 250,000 (KES). |
| `phone_number`| string | Yes | 10 digits starting with 0 (e.g., `0700000000`). |
| `narration` | string | Yes | Reason shown to customer. |
| `currency` | string | Yes | Must be `"KES"`. |
| `callback_url` | string | Yes | URL for transaction status webhook. |

## Example Request
```bash
curl -X POST https://api.payd.money/api/v2/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "your_payd_username",
    "channel": "MPESA",
    "amount": 10,
    "phone_number": "0700000000",
    "narration": "Payment for goods",
    "currency": "KES",
    "callback_url": "https://your-server.com/callback"
  }'
```

## Success Response (200 OK)
```json
{
  "payment_method": "mobile",
  "status": "SUCCESS",
  "transaction_reference": "9BD103350408eR",
  "success": true,
  "message": "Processed successfully"
}
```
> [!WARNING]
> This response only confirms the STK push was sent. **Wait for the webhook** for the final outcome.

## Limits
| Limit | Value |
| :--- | :--- |
| Minimum Amount | KES 10 |
| Maximum Amount | KES 250,000 |
| Currency | KES only |
