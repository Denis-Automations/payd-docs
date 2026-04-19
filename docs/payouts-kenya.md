# Payouts: Kenya M-Pesa

Send money instantly to M-Pesa users in Kenya.

## Endpoint
`POST https://api.payd.money/api/v2/withdrawal`
*(Note: Distinct `/withdrawal` endpoint)*

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `phone_number` | string | Yes | Recipient Kenyan phone (10 digits). |
| `amount` | number | Yes | Min 10, Max 250,000 (KES). |
| `narration` | string | Yes | Reason for disbursement. |
| `callback_url` | string | Yes | Webhook URL for status. |
| `channel` | string | Yes | Must be `"MPESA"`. |
| `currency` | string | Yes | Must be `"KES"`. |
| `wallet_type` | string | Optional | `"local"` (default) or `"USD"`. |

## Example Request
```bash
curl -X POST https://api.payd.money/api/v2/withdrawal \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "phone_number": "0700000000",
    "amount": 100,
    "narration": "Withdrawal request",
    "callback_url": "https://your-server.com/callback",
    "channel": "MPESA",
    "currency": "KES"
  }'
```

## Success Response (200 OK)
```json
{
  "success": true,
  "correlator_id": "9BD141203407eW",
  "message": "Transaction request sent successfully",
  "status": "SUCCESS"
}
```
> [!NOTE]
> The `correlator_id` is the transaction reference. The final status is sent via webhook.

## Webhook Success
On success, you'll receive `result_code: 0`. The `third_party_trans_id` is the Safaricom receipt ID.

## Limits
*   **Min:** KES 10
*   **Max:** KES 250,000
