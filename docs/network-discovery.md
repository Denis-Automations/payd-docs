# Network Discovery

Query available payment networks, channels, and transaction limits. **Required** for all Pan-African transactions.

## Endpoint
`GET https://api.payd.money/v2/networks/grouped`
*(Note: No `/api` prefix)*

## Query Parameters
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `transaction_type`| string | Yes | `"receipt"` (payin) or `"withdrawal"` (payout). |
| `dial_code` | string | Yes | Country code (e.g., `+234`, `+256`). |

## Supported Country Dial Codes
Kenya (`+254`) is **excluded** (uses separate v2 endpoints). Use dial codes like `+256` (Uganda), `+234` (Nigeria), `+27` (South Africa), etc.

## Response Structure
The response groups networks into `mobile` and `banks`.

```json
{
  "mobile": [
    {
      "id": "0cca95de-...",
      "name": "MTN Mobile Money",
      "account_number_type": "phone",
      "selected_channel_id": "e573694c-...",
      "min_amount": 15000,
      "max_amount": 3000000
    }
  ]
}
```

## Mapping to Payment Requests
Capture these fields exactly from the discovery response:

| Discovery Field | Payment Request Field |
| :--- | :--- |
| `id` | `network_code` |
| `selected_channel_id` | `channel_id` |
| `name` | `provider_name` (Payouts only) |
| `code` | `provider_code` (Payouts only) |

> [!CAUTION]
> **Do not hardcode** these values. They are dynamic and subject to change.
