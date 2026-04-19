# Core Concepts

Before integrating with Payd, it's important to understand the fundamental concepts that underpin every transaction.

## Transaction Reference
Every Payd transaction generates a unique `transaction_reference`. This is the primary identifier used across the entire lifecycle:
*   **API responses:** Returned when a transaction is initiated.
*   **Webhooks:** Included in every callback notification.
*   **Reconciliation:** Used to match and verify transactions.
*   **Support:** Required when contacting Payd about a transaction.

### Reference Suffixes
The suffix of the reference indicates the transaction type:

| Suffix | Type |
| :--- | :--- |
| **eR** | Receipt (payin/collection) |
| **eW** | Withdrawal (payout) |
| **eS** | Payd-to-Payd transfer |
| **eT** | Top-up |

> [!IMPORTANT]
> **Always store the transaction reference.** You'll need it to correlate webhooks, handle support queries, and reconcile payments.

## Source of Truth for Status
Payd API flows are **asynchronous**. A successful API response does **not** mean the transaction is complete.

| Context | Source of Truth |
| :--- | :--- |
| Was the API request accepted? | `success` boolean in API response |
| Did the transaction actually complete? | `result_code` + `status` in **webhook** |

**Outcome Mapping:**
*   **Transaction Succeeded:** `result_code` = 0 and `status` = "success"
*   **Transaction Failed:** `result_code` ≠ 0 and `status` = "failed"

## Transaction Flow
1.  **Initiation:** Your server sends an API request.
2.  **Validation:** Payd returns `transaction_reference` and `success: true`.
3.  **User Action:** Customer enters M-Pesa PIN, etc.
4.  **Finalization:** Webhook delivered to your `callback_url` with the `result_code`.

## Key Integration Principles
*   **📦 Store references:** Your primary key for tracking.
*   **🔔 Wait for webhooks:** Don't mark orders as complete based on the API response alone.
*   **🔍 Use Network Discovery:** Required for all Pan-African (non-Kenya) flows.
*   **🔀 Handle hosted checkouts:** Card and South African bank payments require user redirection.
