# CarbonInsights MCP — Client Setup

How to authenticate the MCP server per client. The LLM should guide users here on auth failures — never ask them to paste API keys into chat.

---

## Authentication options

| Client | Method | API key in chat? |
|--------|--------|------------------|
| **Claude (web)** | OAuth connector | No |
| **ChatGPT** | OAuth connector | No |
| **Cursor (remote)** | OAuth Sign In **or** `X-API-Key` in mcp.json headers | No |
| **Cursor / other (local stdio)** | `CARBONINSIGHT_API_TOKEN` in env | No |

The CarbonInsights data API uses API keys internally. With OAuth, the MCP server looks up the user's key after sign-in — the LLM never sees it.

---

## Get API token (dashboard)

1. Sign in at [carboninsights.net](https://carboninsights.net)
2. Go to **Dashboard → API Keys**
3. Select endpoints and click **Generate API Key**

OAuth users must have at least one API key stored for their account.

---

## Claude / ChatGPT (OAuth) — recommended

1. **Settings → Connectors → Add custom connector**
2. **Name:** CarbonInsights
3. **Remote MCP server URL:** `https://mcp.carboninsights.net/mcp`
4. **OAuth Client ID / Secret:** leave empty (Dynamic Client Registration)
5. Save → browser login with your CarbonInsights account
6. Call `verify_api_token` or `list_endpoints` — no API key in chat

If a tool reports an auth error instead of showing a Connect card: **Settings → Connectors → CarbonInsights → Connect**.

**Do not** paste the CarbonInsights API key into OAuth Client Secret.

---

## Cursor (remote, OAuth)

```json
{
  "mcpServers": {
    "carboninsights": {
      "url": "https://mcp.carboninsights.net/mcp"
    }
  }
}
```

Settings → MCP → **carboninsights** → **Sign In**. After Sign Out, fully quit and reopen Cursor.

## Cursor (remote, API key)

```json
{
  "mcpServers": {
    "carboninsights": {
      "url": "https://mcp.carboninsights.net/mcp",
      "headers": {
        "X-API-Key": "${env:CARBONINSIGHT_API_TOKEN}"
      }
    }
  }
}
```

---

## Local stdio

```json
{
  "mcpServers": {
    "carboninsights": {
      "command": "node",
      "args": ["<path-to-mcp-server>/index.js"],
      "env": {
        "CARBONINSIGHT_API_TOKEN": "<your token>"
      }
    }
  }
}
```

---

## Verify setup

| Check | How |
|-------|-----|
| Health | `GET /health` |
| OAuth metadata | `GET /.well-known/oauth-protected-resource/mcp` |
| MCP tools | Call `verify_api_token` or `list_endpoints` |
| Agent docs | `get_docs({ doc: "client-setup" })` |

---

## LLM behavior on auth errors

| Situation | Tell user |
|-----------|-----------|
| 401 | Reconnect the OAuth connector or update the token in MCP config |
| No endpoints | Enable endpoints in Dashboard → API Keys, then retry `list_endpoints` |
| 403 on table | Use only names from `list_endpoints` output |
| 403 PRICE_DATA_NOT_LICENSED | Price and futures data are out of scope for this server — not an auth problem |

Never log, repeat, or display the user's API token in chat.
