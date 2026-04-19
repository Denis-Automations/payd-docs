# Payd-to-Payd Transfers

Send money instantly between Payd accounts with zero fees.

## Features
*   ⚡ **Instant:** Transfers complete immediately.
*   🆓 **Zero fees:** No charges for internal transfers.
*   ✅ **Simple:** No network discovery needed.

## Endpoint
`POST https://api.payd.money/api/v2/p2p`

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `receiver_username` | string | Yes | Payd username of the recipient. |
| `amount` | number | Yes | Amount to transfer. |
| `narration` | string | Yes | Description of the transfer. |
| `phone_number` | string | Yes | Recipient phone (with `+254...`). |
| `wallet_type` | string | Optional | `"local"` or `"USD"`. |

## Example Request
```bash
curl -X POST https://api.payd.money/api/v2/p2p \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "receiver_username": "recipient_username",
    "amount": 10,
    "narration": "Family breakfast",
    "phone_number": "+254700000000"
  }'
```

## Success Response (200 OK)
```json
{
  "transaction_reference": "9BD12041887.eS",
  "success": true,
  "message": "Transaction request sent successfully"
}
```

> [!NOTE]
> P2P transfers also trigger a webhook confirmation similar to payouts.
