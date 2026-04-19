# Account Balances

Fetch all account balances for a Payd user.

## Endpoint
`GET https://api.payd.money/api/v1/accounts/{username}/all_balances`

## Success Response (200 OK)
```json
{
  "fiat_balance": {
    "balance": 37767.63,
    "converted_balance": 37767.63,
    "currency": "KES"
  },
  "onchain_balance": {
    "balance": 29065,
    "converted_balance": 29065,
    "currency": "USD"
  }
}
```

## Wallet Usage
*   **fiat_balance:** Your local currency balance (KES).
*   **onchain_balance:** Your USD wallet balance.

When making payouts, you can debit either using the `wallet_type` field.
