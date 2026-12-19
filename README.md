# Emailit plugin for ChatGPT, Codex, Claude, Cursor, Grok, Perplexity, and Gemini CLI

The official [Emailit](https://emailit.com) plugin. It connects your AI assistant to the hosted Emailit MCP server, so it can send transactional email, check delivery, set up and verify sending domains, investigate bounces, manage contacts and audiences, run campaigns and automations, and configure webhooks. It also ships skills that teach the assistant how to integrate the Emailit API and SDKs into your code.

You sign in with your Emailit account through OAuth and choose which workspaces the plugin can use: all of them, or only the ones you select. Change that later under **Account > Connected apps > Edit access**. No API key is stored in the plugin.

## What is included

| Part | Description |
| --- | --- |
| MCP server | `https://api.emailit.com/mcp`, 173 tools across emails, domains, DMARC, templates and MJML, audiences, segments, commerce, contacts, global values, suppressions, campaigns, automations, forms, verification, webhooks, events, API keys, and workspaces |
| `emailit` skill | Choosing MCP or REST, safe sending, IDs, errors, and the full tool list |
| `emailit-get-started` skill | Connect, confirm the workspace, check a domain, send a first test email |
| `emailit-domain-setup` skill | Add a domain, publish DNS records at any provider, verify, and fix failures |
| `emailit-deliverability` skill | Bounces, spam placement, suppressions, DMARC reports, and list verification |
| `emailit-campaigns` skill | Audiences, contacts, campaigns, automations, and signup forms |
| `emailit-webhooks` skill | Events, filters, signature verification, retries, and debugging |
| `emailit-sdk` skill | Node, Python, PHP, Laravel, Go, Ruby, Java, .NET, Rust, and SMTP |
| Cursor rule | Keeps Emailit keys and webhook secrets out of source code |

## Install

Each client's guide on emailit.com has the exact steps. You add the plugin or connector and sign in with your Emailit account yourself.

| Client | Where to find Emailit | Guide |
| --- | --- | --- |
| ChatGPT | **Plugins**, search for **Emailit**, **Connect** | [ChatGPT](https://emailit.com/docs/mcp/chatgpt/) |
| Claude (claude.ai, Desktop, mobile) | **Settings > Connectors > Browse connectors**, search for **Emailit**, **Connect** | [Claude](https://emailit.com/docs/mcp/claude/) |
| Claude Code | the Emailit plugin from the `emailit/plugins` marketplace, then `/mcp` to sign in | [Claude](https://emailit.com/docs/mcp/claude/) |
| Codex | the Emailit plugin from the `emailit/plugins` marketplace, in `/plugins` | [Codex](https://emailit.com/docs/mcp/codex/) |
| Cursor | **Emailit** in the [Cursor Marketplace](https://cursor.com/marketplace), then **Connect** in **Settings > MCP** | [Cursor](https://emailit.com/docs/mcp/cursor/) |
| Grok | the Emailit plugin from the `emailit/plugins` marketplace, or a custom connector on grok.com | [Grok](https://emailit.com/docs/mcp/grok/) |
| Perplexity | **Plugins > Add custom > Import plugin from GitHub** with this repository's URL | [Perplexity](https://emailit.com/docs/mcp/perplexity/) |
| Gemini CLI | this repository as a Gemini CLI extension | [Plugins and skills](https://emailit.com/docs/mcp/plugins-and-skills/) |

Every client signs in through your browser the first time it uses the server. Plugins with skills on Perplexity need a plan that includes Computer.

## Access and security

- **OAuth 2.1 with PKCE.** Your assistant never sees your password. The assistant requests **sending** access (send and manage sent email), **full** access (everything), or both, which is the default. The consent page lists what it will be able to do, and you choose which workspaces it can use.
- **Confirmation before impact.** Tools that send email, delete data, or call external URLs carry MCP annotations that let your client ask you first, and the skills tell the assistant to confirm. The Emailit server does not enforce the confirmation itself; whether you are asked depends on your client and its settings.
- **Revoke at any time** in the Emailit dashboard under **Account > Connected apps**.
- **No key from your machine.** The MCP server signs in with OAuth and needs no key. The skills never read a key from your machine or put one in a request: direct API calls use the placeholder `YOUR_API_KEY` for you to fill in, and code the SDK skill writes into your project reads the key from the project's own configuration.
- **Headless clients** (the xAI API, CI jobs) can send an Emailit API key as `Authorization: Bearer <key>` to the same server. Use a sending scope key where you can.

To expose fewer tools, add `?toolsets=emails,domains` or `?read_only=true` to the server URL, or send the `X-MCP-Toolsets` and `X-MCP-Readonly` headers.

## Endpoints this plugin uses

The plugin talks only to Emailit:

| Endpoint | Purpose |
| --- | --- |
| `https://api.emailit.com/mcp` | Hosted MCP server (Streamable HTTP) |
| `https://api.emailit.com/.well-known/oauth-protected-resource/mcp` | OAuth resource metadata |
| `https://api.emailit.com/.well-known/oauth-authorization-server` | OAuth server metadata |
| `https://api.emailit.com/oauth/register` | Dynamic client registration |
| `https://api.emailit.com/oauth/authorize` | Sign in and consent |
| `https://api.emailit.com/oauth/token` | Token exchange and refresh |
| `https://api.emailit.com/oauth/revoke` | Token revocation |
| `https://api.emailit.com/v2` | REST API, used by code that the SDK skill writes into your project |
| `smtp.emailit.com:587` | SMTP, used only if your project is configured for it |

## Requirements

An Emailit account. Sending needs a verified sending domain; the `emailit-get-started` skill walks you through it.

## Development

This repository is published from Emailit's main repository, where every change is validated against each directory's rules and the skills are tested with evals, and each release replaces its contents. The validation tooling, the evals, and the SVG sources of the icons aren't published: nobody who installs the plugin needs them. `skills/emailit/references/tools.md` is generated from the Emailit MCP server catalog. Please report problems and suggestions as issues rather than pull requests, or to support@emailit.com.

| File | Read by |
| --- | --- |
| `plugin.json`, `mcp.json` | ChatGPT, Codex, Perplexity, and other Agent Plugins clients |
| `.cursor-plugin/`, `rules/` | Cursor |
| `.claude-plugin/`, `.mcp.json` | Claude Code, Claude directory, Grok |
| `.grok-plugin/plugin.json` | Grok |
| `gemini-extension.json` | Gemini CLI |
| `.agents/plugins/marketplace.json` | Codex marketplace |

## Support

[emailit.com/contact](https://emailit.com/contact/) or support@emailit.com. Documentation: [Emailit plugins and skills](https://emailit.com/docs/mcp/plugins-and-skills/) and the [hosted MCP server guide](https://emailit.com/docs/mcp/). Privacy policy: [emailit.com/privacy-policy](https://emailit.com/privacy-policy/).

## License

MIT
