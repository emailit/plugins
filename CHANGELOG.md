# Changelog

## 1.3.2

- No file in the plugin carries an install command any more. The `emailit-sdk` skill names Emailit's official SDK packages and the registry each one is on, adds the package to the project's dependency file, and asks you before it runs your package manager. The README lists where to find Emailit in each client and links its guide on emailit.com/docs, which has the steps. The Claude directory sends a plugin for a person's approval when it runs a little-known package or has Claude or the user install another plugin, and it held 1.3.0 and 1.3.1 for that without naming a file. Validation now fails on an install command in any published file.
- The README's security notes say that the skills never read a key from your machine, as since 1.3.0.
- New tool `get-automation-reference` returns the config of every automation trigger and action, the settings and the exit conditions, as the JSON Schema `create-automation` and `update-automation` check. Those two tools now list a short step outline (`key`, `type`, `trigger` or `action`, `config`) instead of the full step schemas, which came to 127 KB nested 28 levels deep, and check every call against the full schemas as before, naming the field that's wrong. The tool list is 210 KB instead of 341 KB, within the Claude directory's limits. The server has 173 tools.
- Tool hints follow OpenAI's latest tool scan: `create-audience`, `update-audience`, `add-audience-subscriber` and `create-verification-list` are marked open-world (they set up or send email to people outside the workspace, or ask other mail servers), and `merge-audiences` (which can delete the merged audiences) and `update-workspace-event` (whose `properties` replace the whole list) are marked destructive.

## 1.3.1

- The `emailit-get-started` skill no longer carries install commands, deeplinks, or config file edits for other clients. It gives the steps in Claude, Claude Code, and ChatGPT, and links each other client's guide on emailit.com/docs, so the user adds the server and signs in themselves. The Claude directory sends a plugin for a person's approval when it has Claude or the user install another plugin or change the machine's setup. The README keeps the install steps, and validation fails on an install command in a skill.

## 1.3.0

- Skills: the skills no longer read `EMAILIT_API_KEY` from your machine or put it in a request. A direct API call is written for you to run, with the placeholder `YOUR_API_KEY`, and without the MCP server the `emailit` skill explains how to connect it, which signs in through the browser. Application code still loads its key from its own configuration. The Claude directory refuses plugins that can send a key from the user's machine to a server.
- The Cursor rule is now `rules/emailit-secrets.md`, because the Claude directory accepts only Markdown, text, JSON, YAML, and PNG, JPEG, GIF, WebP, or ICO images from organizations that aren't Verified. Cursor plugins load `.md` rules; the Cursor guide on emailit.com/docs explains using it as a project rule.
- The SVG sources of the icons stay in the Emailit monorepo, listed in `scripts/monorepo-only.txt` with the validation tooling and evals. Validation checks every published file against the Claude directory's file types and its 500 KiB limit for files other than images.
- `.claude-plugin/plugin.json` links the privacy policy in `privacyPolicyUrl`.
- New tool `validate-automation` checks a saved automation without changing it, as the dashboard does before **Start**: every step's settings, a sender on a verified domain and a published template for each email step, segments, exit conditions and MJML. `start-automation` runs the same checks first and returns `422` with the errors instead of starting while they fail, so an incomplete step shows up now instead of as failed runs. The REST API has the checks at `POST /v2/automations/{id}/validate`, and its start runs them too.
- `update-automation` takes an automation's existing webhook steps back when they come unchanged (same key, same config or none), so automations with webhooks are editable again. Webhook steps still can't be added or changed through MCP.
- The automation step schemas list `emit_events` on contact steps and `mode` on `remove_from_audience`, `update_score` takes placeholders such as `{{payload.points}}`, and `edit_contact` can clear a field or increment it by 1 without a value. The trigger list says `system.schedule` and `contact.visits_url` are reserved.
- `create_contact`, `add_to_suppressions` and `remove_from_suppressions` take `email_field` (and `create_contact` takes `name_field`), the payload paths the dashboard saves for Event steps, such as `payload.email`. Emailit now reads the address from them, and validation asks Event steps for `email` or `email_field`.
- New tool `list-contact-automation-unsubscribes` lists the automations one contact left. The server has 172 tools.
- `get-email` and `list-emails` return `bounce_reason` for a bounced email: why it bounced (`category`, `title`, `description`, `advice`), a `docs_url` to the section of the bounce reasons guide that explains the fix, the receiving server's reply, and whether the address is now suppressed (`suppressed`, and `suppressed_until` for a temporary suppression such as a full mailbox's). The deliverability skill reads it first.
- New tool `get-email-deliveries` lists every delivery attempt of an email: the receiving server's reply as `response`, `smtp_code` and `smtp_enhanced_code`, what a failed reply means as `category`, plus `attempt`, `mx_host` and `next_retry_at`. The REST API has the same at `GET /v2/emails/{id}/deliveries`. The server has 167 tools.
- Gemini CLI: `gemini-extension.json` makes the repository a Gemini CLI extension with the hosted server and the skills. Validation checks its name, version and server URL.

## 1.2.0

- The `segments` and `commerce` toolsets are listed for every connection and API key, and `update-campaign` and the automation tools take segment recipients, segment and commerce triggers, and commerce rules. Segments work on every plan; commerce tools need Pro, Business or Contract and return `403 plan_required` on Pay as you go. The skills cover both. The server has 166 tools.
- MJML is in beta for every workspace, so `get-mjml-reference`, `validate-mjml` and `render-mjml` are listed for every connection and API key, `create-template` and `update-template` take `editor: "mjml"` with the MJML in `source`, and `create-campaign` and `update-campaign` take `content_type: "mjml"`. Emailit validates the MJML and compiles the HTML. The campaigns skill says when to write MJML and the server instructions explain the steps.
- Skills: a Pay as you go domain's manual review starts once SPF, DKIM and the return path pass, and a domain Emailit doesn't approve has `verification_status: "denied"` with the reason in `denial_reason`. The domain setup and get-started skills explain both.
- `server.json` describes the hosted server for the official MCP Registry, where it's listed as `com.emailit/emailit`.
- Perplexity can import the plugin from GitHub (**Plugins > Add custom > Import plugin from GitHub**). The README says how, and validation checks Perplexity's limits on skills, bundle size and description length.

## 1.1.0

- Six event tools: `send-event` records a workspace-defined (`w:<name>`) or custom (`c:<name>`) event, and `list-workspace-events`, `get-workspace-event`, `create-workspace-event`, `update-workspace-event` and `delete-workspace-event` manage the definitions. `list-events` takes a `scope` filter (`system`, `workspace`, `custom`). The server has 119 tools.
- API keys can have the `events` scope, which only allows `send-event`. On OAuth, `send-event` needs `full`.
- Skills: free Pay as you go workspaces can send 100 emails a day until their first credit purchase, which raises the limit to 5,000. The skills now say so when they explain sending limits and `429` responses.
- `get-campaign-stats` returns a sent campaign's results: delivered, opens, clicks, bounces, unsubscribes, mailbox providers and A/B results. `create-campaign` and `update-campaign` take campaign settings (smart sending, skip unengaged contacts, UTM parameters, tags) and an `ab_test`, and `send-campaign` takes a `send_strategy` (throttled, recipient local time, best time per contact). The campaigns skill covers them. The server has 120 tools.
- Skills: campaigns render with Temple, so the campaigns skill now explains fallbacks (`{{first_name|"there"}}`) and `{{#if}}` blocks, and that unknown `{{...}}` text renders as empty.
- Audience tools: `merge-audiences` merges lists (optionally deleting the merged ones), and `bulk-update-audience-subscribers` and `bulk-remove-audience-subscribers` change many subscribers of one audience at once. `create-audience`, `update-audience` and `get-audience` cover the new settings: visibility, public name and description, double opt-in, confirmation email, the unengaged filter and archiving. `list-audiences` hides archived audiences unless asked. The campaigns skill explains them and the `{{manage_subscriptions_url}}` merge tag. The server has 123 tools.
- Automations: the campaigns skill covers exit conditions, goals, **Wait until** steps, tags, lead score, subscription changes and moving contacts between automations, with a webinar example.
- New tools: `add-contact-tags`, `remove-contact-tags`, `list-contact-tags`, `update-contact-score`, `cancel-automation-run`, `remove-contact-from-automation`, `list-contact-automation-runs`, and the `global_values` toolset. The server has 135 tools.
- Webhook tools accept workspace and custom events (`w:<name>`, `c:<name>`, `w:*`, `c:*`) and `subscriber.resubscribed`, and their descriptions say which events **All events** leaves out.
- Workspace and custom events, website tracking and automation goal steps are on Pro and Business, and the custom event trigger on Business, as on the pricing page. The skills say so, and the tools return `403 plan_required` on other plans.

## 1.0.4

- Release notes reworded. No changes to the skills or the MCP server.

## 1.0.3

- The public repository no longer includes the validation tooling (`scripts/`) or the skill evals (`skill-evals/`). They aren't needed to use the plugin.
- The README says where the skills send an Emailit API key: only to Emailit's REST API, and only when the MCP server isn't connected.
- SDK skill: the attachment examples no longer use a file name or URL that the Claude directory's scan mistook for something the plugin sends.

## 1.0.2

- The validation tooling's `package.json` and lockfile moved to `scripts/`. With them at the root, Claude Code installed the tooling's packages for everyone who installed the plugin.

## 1.0.1

- `bulk-update-contacts` is now five tools, one per action: `bulk-add-contacts-to-audience`, `bulk-remove-contacts-from-audience`, `bulk-unsubscribe-contacts`, `bulk-resubscribe-contacts`, and `bulk-delete-contacts`. The server has 113 tools.
- Tools that overwrite data (`update-contact`, `update-campaign`, `update-automation`) and `stop-automation` are marked destructive. Webhook, domain and email verification, and form publishing tools are marked open-world. `start-automation` is marked as a send.
- `create-automation` and `update-automation` describe each step type and its settings, and no longer accept webhook steps; add those in the dashboard.
- `trigger-automation` starts only the automation you name.

## 1.0.0

First release.

- Hosted Emailit MCP server at `https://api.emailit.com/mcp` with OAuth sign in, 109 tools, tool annotations, and sending or full scopes.
- Skills: `emailit`, `emailit-get-started`, `emailit-domain-setup`, `emailit-deliverability`, `emailit-campaigns`, `emailit-webhooks`, `emailit-sdk`.
- Skill evals for every skill.
- Manifests for ChatGPT and Codex (Agent Plugins), Cursor, Claude Code, and Grok.
- Cursor rule that keeps Emailit keys and webhook secrets out of code.
