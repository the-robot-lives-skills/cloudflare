# CLI, MCP, and Project Setup

Manage Cloudflare Email Service from the command line and coding agents.

For full CLI reference, run `npx wrangler email --help`. For Dashboard setup, see the [getting started docs](https://developers.cloudflare.com/email-service/get-started/).

## Wrangler Email Commands

```
wrangler email routing
├── enable/disable   <domain>          # Toggle email routing
├── dns get          <domain>          # Show required DNS records
├── rules list/create/update/delete    # Manage routing rules
└── addresses list/create/delete       # Destination addresses (account-scoped)

wrangler email sending
├── enable/disable   <domain>          # Toggle email sending
├── dns get          <domain>          # Show sending DNS records (SPF, DKIM)
├── send             --from --to ...   # Send an email (builder flags)
└── send-raw         --from --to ...   # Send a raw MIME email
```

## Domain Setup

### Via Dashboard

1. Navigate to **Compute & AI** > **Email Service** > **Email Sending** (or **Email Routing**)
2. Select **Onboard Domain** > choose domain > **Add records and onboard**

This auto-adds SPF (TXT) and DKIM (CNAME/TXT) records. DNS usually propagates within 5-15 minutes.

### Via CLI

```bash
npx wrangler email sending enable yourdomain.com
npx wrangler email sending dns get yourdomain.com   # Verify records
```

## Local Development

Add `"remote": true` to send real emails during `wrangler dev`:

```jsonc
{ "send_email": [{ "name": "EMAIL", "remote": true }] }
```

```bash
npx wrangler dev
```

Emails are actually sent — use test addresses you control. Remove `"remote": true` before deploying.

## Cloudflare MCP Server (Code Mode)

If you have the Cloudflare [Code Mode MCP server](https://github.com/cloudflare/mcp) (`https://mcp.cloudflare.com/mcp`) configured, it exposes exactly three tools: `docs` (search Cloudflare developer docs), `search`, and `execute`. Instead of registering every REST endpoint as its own tool, the server keeps the OpenAPI spec server-side and runs JavaScript — you pass code in the `code` parameter, and it executes in an isolated Cloudflare Worker with only the results returned to you. Authentication uses your Cloudflare API token, handled by the server; generated code never touches the token.

**Step 1 — `search`**: find email sending endpoints in the spec:

```javascript
search({
  code: `async () => {
    const results = [];
    for (const [path, methods] of Object.entries(spec.paths)) {
      if (path.includes('email/sending')) {
        for (const [method, op] of Object.entries(methods)) {
          results.push({ method: method.toUpperCase(), path, summary: op.summary });
        }
      }
    }
    return results;
  }`,
});
```

**Step 2 — `execute`**: call the endpoint via the `cloudflare.request()` function the server injects. Pass `account_id` explicitly for user tokens (account tokens auto-detect it):

```javascript
execute({
  code: `async () => {
    const response = await cloudflare.request({
      method: "POST",
      path: \`/accounts/\${accountId}/email/sending/send\`,
      body: {
        to: "user@example.com",
        from: { address: "notifications@yourdomain.com", name: "My App" },
        subject: "Deployment Complete",
        html: "<h1>Deployed!</h1>",
        text: "Deployed!"
      }
    });
    return response;
  }`,
  account_id: "your-account-id",
});
```

What `execute` actually performs on your behalf (the underlying HTTP call):

```bash
curl "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/email/sending/send" \
  --header "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}" \
  --header "Content-Type: application/json" \
  --data '{
    "to": "user@example.com",
    "from": {"address": "notifications@yourdomain.com", "name": "My App"},
    "subject": "Deployment Complete",
    "text": "Deployed!"
  }'
```

```json
{
  "success": true,
  "errors": [],
  "messages": [],
  "result": {
    "delivered": ["user@example.com"],
    "message_id": "<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>",
    "permanent_bounces": [],
    "queued": []
  }
}
```

Tip: appending `?codemode=false` to the server URL switches to traditional MCP — one tool per endpoint (e.g. `post_accounts_email_sending_send`), at the cost of a much larger token footprint.

GraphQL analytics queries also work through `execute` — see [deliverability.md](deliverability.md#graphql-analytics-api) for query examples. Note that email analytics are **zone-level** datasets (`emailSendingAdaptiveGroups`, `emailSendingAdaptive`) queried under `viewer > zones`, and require the **Analytics Read** token permission.

## Sending from CLI / Agents

```bash
npx wrangler email sending send \
  --from "agent@yourdomain.com" \
  --to "developer@company.com" \
  --subject "Deployment Complete" \
  --text "Your Worker was deployed successfully."
```

Or via REST API:

```bash
curl "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/email/sending/send" \
  --header "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}" \
  --header "Content-Type: application/json" \
  --data '{
    "to": "developer@company.com",
    "from": {"address": "agent@yourdomain.com", "name": "Build Agent"},
    "subject": "Deployment Complete",
    "text": "Your Worker was deployed successfully."
  }'
```
