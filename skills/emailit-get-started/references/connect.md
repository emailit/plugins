# Connect the Emailit MCP server

Server URL: `https://api.emailit.com/mcp` (Streamable HTTP). Sign in uses OAuth 2.1 with PKCE. Clients discover it from `https://api.emailit.com/.well-known/oauth-protected-resource/mcp`, so most only need the URL.

Give the user the steps for their client. They add the server and sign in themselves: don't run install commands or edit a client's configuration for them.

## Claude Code

The Emailit plugin brings the server. If its tools are missing, run `/mcp`, select **emailit**, and choose **Authenticate**. If emailit isn't listed, check that the Emailit plugin is enabled in `/plugin`. Without the plugin, see https://emailit.com/docs/mcp/claude/.

## Claude (claude.ai, Desktop, and mobile)

1. Go to **Settings > Connectors** and choose **Browse connectors**, then search for **Emailit**. Before the listing is live, choose **Add custom connector** and enter the server URL.
2. Choose **Connect**, sign in, choose the workspaces to allow, and approve access.
3. In a chat, turn on Emailit from the tools menu.

On Team and Enterprise plans an owner adds the connector for the organization first.

## ChatGPT

1. Open **Plugins** in ChatGPT and search for **Emailit**, then choose **Connect**.
2. Sign in to Emailit, choose the workspaces to allow (all, or only the ones you select), and approve access.
3. In a chat, ask "Which Emailit workspace am I connected to?"

Before the listing is live, a workspace admin can add it as a custom plugin: turn on developer mode, choose **+** in Plugins, and enter the server URL.

## Other clients

Most clients only need the server URL, added as a remote (HTTP) MCP server, and open a browser to sign in. Each client's guide is in the Emailit docs:

| Client | Guide |
| --- | --- |
| Codex | https://emailit.com/docs/mcp/codex/ |
| Cursor | https://emailit.com/docs/mcp/cursor/ |
| Grok | https://emailit.com/docs/mcp/grok/ |
| Perplexity | https://emailit.com/docs/mcp/perplexity/ |
| Gemini CLI and the plugin in other clients | https://emailit.com/docs/mcp/plugins-and-skills/ |
| Any other MCP client | https://emailit.com/docs/mcp/other-clients/ |

## Headless clients

Headless clients cannot run a browser sign in. Create an API key in the Emailit dashboard and pass it as the bearer token:

```json
{
  "type": "mcp",
  "server_url": "https://api.emailit.com/mcp",
  "server_label": "emailit",
  "authorization": "YOUR_API_KEY"
}
```

Any MCP client can do the same with the header `Authorization: Bearer <key>`.

## Trim the tool list

Add these to the server URL or as headers to expose fewer tools:

| Option | Query | Header | Example |
| --- | --- | --- | --- |
| Only some toolsets | `?toolsets=` | `X-MCP-Toolsets` | `emails,domains,events` |
| Hide write tools | `?read_only=true` | `X-MCP-Readonly` | `true` |

Toolsets: `emails`, `domains`, `dmarc`, `templates`, `api_keys`, `audiences`, `segments`, `contacts`, `suppressions`, `webhooks`, `campaigns`, `automations`, `commerce`, `forms`, `verification`, `events`. The `workspace` toolset is always included, whatever toolsets you pick.

## Disconnect

In the Emailit dashboard, open **Account > Connected apps** and choose **Revoke access** next to the client. The client loses access at once.
