# Payouts: Pan-African

Send money to mobile wallets and bank accounts across Africa.

> [!IMPORTANT]
> **Network Discovery Required:** Call the Withdrawal Discovery API first to get `network_code`, `channel_id`, `provider_name`, and `provider_code`.

## Endpoint
`POST https://api.payd.money/api/v2/payments`

## Request Parameters (JSON)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | string | Yes | Your Payd username. |
| `network_code` | string | Yes | From Network Discovery. |
| `account_name` | string | Yes | `"bank"` or `"phone"`. |
| `account_holder_name`| string| Yes | Full name on recipient's account. |
| `account_number` | string | Yes | Mobile number (with `+`) or bank account. |
| `amount` | number | Yes | Within network limits. |
| `phone_number` | string | Yes | Recipient phone (with `+`). |
| `channel_id` | string | Yes | From Network Discovery. |
| `narration` | string | Yes | Reason for payout. |
| `currency` | string | Yes | Matches target country (e.g. `NGN`).|
| `callback_url` | string | Yes | Webhook URL. |
| `transaction_channel`| string | Yes | `"bank"` or `"phone"`. |
| `channel` | string | Yes | `"bank"` or `"phone"`. |
| `provider_name` | string | Yes | From Network Discovery (e.g. `"OPay"`).|
| `provider_code` | string | Yes | From Network Discovery. |
| `wallet_type` | string | Optional | `"local"` or `"USD"`. |

## Example Request (Nigeria Bank)
```bash
curl -X POST https://api.payd.money/api/v2/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "your_payd_username",
    "network_code": "344f1324-11fb-4875-bd74-fbb43cd2b32d",
    "account_name": "bank",
    "account_holder_name": "John Doe",
    "account_number": "0000000000",
    "amount": 1800,
    "phone_number": "+2340000000000",
    "channel_id": "fe8f4989-3bf6-41ca-9621-ffe2bc127569",
    "narration": "Payment for goods",
    "currency": "NGN",
    "callback_url": "https://your-server.com/callback",
    "transaction_channel": "bank",
    "channel": "bank",
    "provider_name": "OPay",
    "provider_code": "100004"
  }'
```

## Success Response (200 OK)
```json
{
  "success": true,
  "correlator_id": "9BD090722409eW",
  "status": "SUCCESS"
}
```

## Wallet Conversion
If `wallet_type` is set to `"USD"`, the amount is still specified in the payout currency (e.g., `NGN`), and Payd handles the conversion from your USD balance automatically.
