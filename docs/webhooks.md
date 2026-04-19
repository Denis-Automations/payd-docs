# Webhooks

Payd uses webhooks (callbacks) to notify your application about the final outcome of a transaction.

## How Webhooks Work
When you initiate a payment, you include a `callback_url`. Once the transaction reaches its final state, Payd sends an **HTTP POST** request with a JSON body to that URL.

> [!IMPORTANT]
> Callback URLs must be publicly reachable and respond with an **HTTP 200** status code.

## Kenya M-Pesa Webhooks

### Successful Transaction
```json
{
  "transaction_reference": "9BD103739849eR",
  "result_code": 0,
  "remarks": "Successfully processes m-pesa transaction",
  "third_party_trans_id": "UB9C46DH3Q",
  "amount": 10,
  "transaction_date": "2026-02-09 10:37:50.286784611 +0000 UTC",
  "forward_url": "https://your-server.com/callback",
  "order_id": "",
  "user_id": "0de616fc-61f7-46e2-aa36-4c9eda58ed37",
  "success": true,
  "web3_transaction_reference": ""
}
```

### Failed Transaction
```json
{
  "transaction_reference": "9BD104311505eR",
  "result_code": 1,
  "remarks": "Transaction failed with message: [Request Cancelled by user.]",
  "transaction_date": "November",
  "forward_url": "https://your-server.com/callback",
  "order_id": "",
  "success": false,
  "status": ""
}
```

## Pan-African Webhooks

### Successful Transaction
```json
{
  "transaction_reference": "9BD113419309eW",
  "result_code": 0,
  "remarks": "complete",
  "third_party_trans_id": "9BD113419309eW",
  "amount": 132.61,
  "transaction_date": "2026-02-09 11:34:42.692858332 +0000 UTC",
  "forward_url": "https://your-server.com/callback",
  "order_id": "",
  "user_id": "0de616fc-61f7-46e2-aa36-4c9eda58ed37",
  "customer_name": "+250700000000",
  "success": true,
  "web3_transaction_reference": ""
}
```

## Field Reference

| Field | Type | Description |
| :--- | :--- | :--- |
| `transaction_reference` | string | Unique Payd identifier. |
| `result_code` | integer | `0` = success. Non-zero = failure (`1` for M-Pesa, `3000` for Pan-African). |
| `remarks` | string | Human-readable outcome or failure reason. |
| `third_party_trans_id` | string | External ID (e.g., M-Pesa receipt). |
| `amount` | number | Transaction amount (Pan-African is computed in KES). |
| `success` | boolean | `true` if succeeded. |

## Result Codes Summary
| Code | Scope | Meaning |
| :--- | :--- | :--- |
| **0** | All | Success |
| **1** | M-Pesa | Failed (Cancelled, Timeout, etc.) |
| **3000** | Pan-African | Generic Network Failure |

## Handling Webhooks (Node.js/Express)
```javascript
app.post('/webhook/payd', (req, res) => {
  const { transaction_reference, result_code, success, amount } = req.body;

  // 1. Respond 200 immediately
  res.status(200).json({ received: true });

  if (result_code === 0 && success) {
    // 2. Fulfill order (Idempotently)
    console.log('Payment success:', transaction_reference);
  } else {
    // 3. Handle failure
    console.log('Payment failed:', req.body.remarks);
  }
});
```

## Best Practices
*   **200:** Respond with HTTP 200 immediately.
*   **# Idempotency:** Use `transaction_reference` to avoid duplicate processing.
*   **S:** Use HTTPS for callback URLs.
*   **L:** Log all incoming webhook payloads.
*   **A:** Process heavy tasks asynchronously (queue them).
