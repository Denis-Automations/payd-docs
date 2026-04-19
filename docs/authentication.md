# Authentication

Payd uses HTTP Basic Authentication for all API requests. You'll need to generate API credentials from your Payd dashboard before making any calls.

## Generating API Keys
To get your API credentials, follow these steps in the Payd web app:

1.  **Log in to the Payd Web App:** Go to [app.payd.money](https://app.payd.money) and sign in. Your account must be activated and KYC verified.
2.  **Navigate to API Keys:** On desktop, open the **Profile** dropdown (top-right); on mobile, go to **My Account**, then select **API Keys**.
3.  **Create a new API key:** Give it a descriptive name (e.g., "Production" or "My App") and click generate.
4.  **Save your credentials:** Payd will display a **Username** and **Password**. Copy and store them securely - these are shown only once and cannot be retrieved later.

> [!IMPORTANT]
> Your API credentials are shown only once. If you lose them, you'll need to generate a new API key.

## How Authentication Works
Every API request must include an **Authorization** header with your credentials encoded in Base64:

```http
Authorization: Basic base64(username:password)
```

**Example:**
If your API username is `my_api_user` and password is `my_api_pass`, the header would be:
`Authorization: Basic bXlfYXBpX3VzZXI6bXlfYXBpX3Bhc3M=`

Most HTTP libraries handle Basic Auth natively.

## Request Examples

### cURL
```bash
curl -X POST https://api.payd.money/api/v2/payments \
  -u 'YOUR_API_USERNAME:YOUR_API_PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '{ ... }'
```

## Security Best Practices
*   **🔒 Never expose credentials in client-side code:** Always make API calls from your server.
*   **🗝️ Use environment variables:** Store credentials in environment variables or a secrets manager.
*   **🔄 Rotate keys regularly:** Generate new API keys periodically and revoke compromised ones.
