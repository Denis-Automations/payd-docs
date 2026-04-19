# Transaction Status

Look up the details and current status of any Payd transaction.

## Endpoint
`GET https://api.payd.money/api/v1/status/{transaction_reference}`

## Reference Suffixes
| Suffix | Transaction type | Example |
| :--- | :--- | :--- |
| **eR** | Receipt (payin) | 9BD103350408eR |
| **eW** | Withdrawal (payout)| 9BD090722409eW |
| **eS** | P2P transfer | 9BD12041887.eS |
| **eT** | Top-up | 9BD110045632eT |

## Success Response (200 OK)
```json
{
  "code": "9BD103350408eR",
  "currency": "KES",
  "amount": 10000,
  "type": "receipt",
  "transaction_details": {
    "status": "success",
    "payer": "+254700000000",
    "reason": "Successfully processes m-pesa transaction",
    "channel": "mobile"
  },
  "created_at": "2026-02-12T09:33:40.360254Z"
}
```

## Field Reference
*   **status:** `"success"` or `"failed"`.
*   **type:** `"receipt"`, `"withdrawal"`, `"transfer"`, or `"topup"`.
*   **conversion_rate:** FX rate if applicable (0 if same currency).
