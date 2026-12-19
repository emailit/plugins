# Emailit MCP tools

Every tool on the hosted server at `https://api.emailit.com/mcp`, grouped by toolset. This file is generated from the server catalog.

Tools with scope `sending` or `events` also work with `full`, and a connection can hold both `sending` and `full`. `events` is an API key scope only: on OAuth connections those tools need `full`. OAuth connections list every tool, and a tool outside the granted scope returns an insufficient scope error. API key connections only list the tools their scope allows.

Trim the list with the `X-MCP-Toolsets` header or the `?toolsets=` query (comma separated toolset names from the headings). The `workspace` toolset is always included. Hide write tools with `X-MCP-Readonly: true` or `?read_only=true`; `switch-workspace` stays, because it only changes the default workspace of the connection.

`list-workspaces`, `switch-workspace`, and `create-workspace` exist only on OAuth connections. API key connections are bound to one workspace; of the workspace tools they get only `get-current-workspace`.

Kinds: read (no changes), create, update, action (changes state), delete, destructive (cannot be undone), external (calls a URL you own), send (reaches real recipients).

On OAuth connections every tool outside the workspace toolset also takes an optional `workspace` argument (a workspace ID or exact name from `list-workspaces`). It runs that one call in that workspace without changing the default. Tools marked "Requires the Admin role" are refused with `admin_role_required` when the signed-in user is a Member of the workspace. API key connections have no `workspace` argument and no role limits.

## Workspace (`workspace`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `get-current-workspace` | read | sending | Return the Emailit workspace this connection acts on by default, your role in it, and the granted scope. Call it to confirm which account changes apply to. |
| `list-workspaces` | read | sending | List the workspaces this connection may use, with your role in each. Pass a workspace ID or name as `workspace` to any tool to act in it. |
| `switch-workspace` | update | sending | Change the default workspace for later tool calls on this connection. To act in another workspace for a single call, pass `workspace` to that tool instead. |
| `create-workspace` | create | full | Create a new workspace, give this connection access to it, and switch to it. |

## Emails (`emails`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `send-email` | send | sending | Send a transactional email from a verified sending domain. Supports HTML, plain text, templates with variables, attachments, CC/BCC, scheduling, and open/click tracking. Delivers to real recipients, so confirm recipients and content with the user first. |
| `list-emails` | read | full | List sent and received emails with pagination, status, recipient, sender, subject, domain, API key, and date filters. |
| `get-email` | read | full | Retrieve a single email with its status and delivery details. A bounced email has bounce_reason: why it bounced, what to do and the receiving server reply. For every delivery attempt with the receiving server reply, use get-email-deliveries. |
| `get-email-raw` | read | full | Return the full raw MIME message of an email. |
| `get-email-body` | read | full | Return the parsed text and HTML body of an email. |
| `get-email-attachments` | read | full | Return the attachments of an email. |
| `get-email-deliveries` | read | full | List every delivery attempt of an email, oldest first: the receiving server reply on one line (response), its smtp_code and smtp_enhanced_code, what a failed reply means (category, the same keys as bounce_reason.category), the mx_host and the next retry. |
| `get-email-meta` | read | full | Return email metadata and headers without attachment content. |
| `update-email` | update | sending | Change the send time of a scheduled email. |
| `cancel-email` | destructive | sending | Best-effort cancel of a scheduled, accepted, or attempted email. Pulls it from the send queue; not guaranteed if delivery already started. |
| `retry-email` | send | sending | Retry delivery of a failed, errored, or held email to its original recipients. |
| `forward-email` | send | sending | Forward an outgoing email to a new recipient. Default is a plain resend. Set include_headers to add forwarded headers and an optional comment. Limited to 3 forwards per hour per workspace. |

## Domains (`domains`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-domain` | create | full | Add a sending domain. Returns the SPF, DKIM, return-path, and DMARC DNS records to publish before verifying. |
| `get-domain` | read | full | Retrieve a domain with its DNS records and per-record verification status. |
| `list-domains` | read | full | List sending domains in the workspace. |
| `update-domain` | update | full | Update domain settings such as open/click tracking, inbound, or DMARC report collection. |
| `delete-domain` | delete | full | Permanently delete a domain. Sending from it stops immediately. Requires the Admin role in the workspace. |
| `verify-domain` | external | full | Look up the domain's DNS records now and update the verification status of each record. |

## DMARC (`dmarc`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-dmarc-reports` | read | full | List DMARC aggregate or forensic reports received for a domain. |
| `get-dmarc-report` | read | full | Retrieve one DMARC aggregate report with its records. |
| `list-dmarc-forensic-reports` | read | full | List DMARC forensic (failure) reports for a domain. |
| `get-dmarc-forensic-report` | read | full | Retrieve one DMARC forensic report. |
| `get-dmarc-stats` | read | full | DMARC pass/fail totals and alignment rates for a domain over a date range. |
| `list-dmarc-sources` | read | full | Sending sources (IPs and hostnames) seen in DMARC reports, with pass/fail counts. |
| `list-dmarc-countries` | read | full | DMARC message volume by sending country. |
| `list-dmarc-asns` | read | full | DMARC message volume by sending network (ASN). |
| `list-dmarc-reporters` | read | full | Organizations that sent DMARC reports for the domain. |
| `upload-dmarc-report` | create | full | Import a DMARC aggregate report (XML, or base64 of a .xml/.gz/.zip file) for a domain. |

## Templates (`templates`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-template` | create | full | Create an email template. Reference it from send-email by ID or alias; publish it before use. For an MJML template set editor to mjml and pass the MJML as source; read get-mjml-reference and run validate-mjml first. |
| `get-template` | read | full | Retrieve a template with its content. |
| `list-templates` | read | full | List templates in the workspace. |
| `update-template` | update | full | Update a template draft. Publish it to make the change live. For an MJML template send the full MJML as source; the HTML is recompiled from it. |
| `delete-template` | delete | full | Permanently delete a template. |
| `publish-template` | action | full | Publish the current template draft so new sends use it. |
| `get-mjml-reference` | read | full | MJML components, attributes and defaults for the MJML version Emailit compiles with, the Temple variable guide ({{first_name}}, {{#if}}) and authoring rules. Read it before writing an MJML template or campaign. |
| `validate-mjml` | read | full | Check MJML before saving it with create-template or update-template (editor mjml) or as campaign content. Returns valid and diagnostics (severity, code, message, line, tag, attribute); fix every error and validate again. |
| `render-mjml` | read | full | Compile MJML to the HTML Emailit sends. Pass variables, e.g. {"first_name":"Ada","cf":{"plan":"Pro"}}, to also get rendered_html with Temple applied as one recipient would see it. |

## API keys (`api_keys`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-api-key` | create | full | Create an API key. The secret is returned only once; tell the user to store it securely. Requires the Admin role in the workspace. |
| `get-api-key` | read | full | Retrieve an API key (without its secret). |
| `list-api-keys` | read | full | List API keys in the workspace. |
| `update-api-key` | update | full | Rename an API key. Requires the Admin role in the workspace. |
| `delete-api-key` | delete | full | Permanently revoke an API key. Apps using it stop working immediately. Requires the Admin role in the workspace. |
| `regenerate-api-key` | destructive | full | Issue a new secret for an API key and invalidate the old one immediately. The new secret is returned only once. Requires the Admin role in the workspace. |

## Audiences and subscribers (`audiences`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-audience` | external | full | Create an audience (mailing list) for campaigns and automations, optionally with its settings, including the double opt-in and confirmation emails sent to people who join. |
| `get-audience` | read | full | Retrieve an audience with its settings, subscriber, unengaged and pending double opt-in counts. |
| `list-audiences` | read | full | List audiences in the workspace. Archived audiences are hidden unless archived is "true" or "all". |
| `update-audience` | external | full | Rename an audience or change its settings: visibility, public name, double opt-in, confirmation email, unengaged filter, archived. Email settings apply to the next people who join. |
| `merge-audiences` | destructive | full | Copy the subscribers of other audiences into this one. People already in it keep their status. With delete_sources the merged audiences are permanently deleted. |
| `delete-audience` | delete | full | Permanently delete an audience and its subscriber records. Contacts are kept. |
| `list-audience-subscribers` | read | full | List subscribers of an audience, optionally only subscribed or unsubscribed. |
| `get-audience-subscriber` | read | full | Retrieve one subscriber of an audience. |
| `add-audience-subscriber` | external | full | Add an email address to an audience. Creates the contact if it does not exist. With double_opt_in or send_confirmation_email, Emailit emails the person. |
| `update-audience-subscriber` | update | full | Update a subscriber, including subscribing or unsubscribing them from the audience. |
| `remove-audience-subscriber` | delete | full | Remove a subscriber from an audience. The contact is kept. |
| `bulk-update-audience-subscribers` | update | full | Subscribe or unsubscribe many subscribers of an audience: by subscriber ids, or every subscriber matching a filter (for example all unengaged ones). |
| `bulk-remove-audience-subscribers` | delete | full | Remove many subscribers from an audience by subscriber ids, or every subscriber matching a filter. Contacts are kept. |
| `export-audience-subscribers` | read | full | Export subscribers of an audience matching the filters as CSV text (email, names, subscription, tags, score, custom fields). |

## Contacts (`contacts`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-contact` | create | full | Create a contact, optionally subscribing it to audiences and setting custom fields, tags and a lead score. |
| `get-contact` | read | full | Retrieve a contact by ID or email address. |
| `list-contacts` | read | full | List contacts with search, audience, subscription, and custom-field filters. |
| `update-contact` | destructive | full | Update a contact. Passing audiences replaces its audience memberships, tags replaces its tags (add_tags / remove_tags change them), score sets the lead score, and unsubscribed: true stops all marketing email to it. Changes start "contact updated", "tag added" and "score changed" automations. |
| `add-contact-tags` | update | full | Add tags to a contact. Starts "tag added" automations and resumes automations waiting for the tag. |
| `remove-contact-tags` | update | full | Remove tags from a contact. Starts "tag removed" automations. |
| `list-contact-tags` | read | full | List the tags used in the workspace with how many contacts have each. |
| `update-contact-score` | action | full | Add to, subtract from or set a contact's lead score. Starts "score changed" automations (e.g. leads above 50 enter a sales workflow). |
| `delete-contact` | delete | full | Permanently delete a contact and its audience memberships. |
| `bulk-delete-contacts` | delete | full | Permanently delete up to 100 contacts and their audience memberships. |
| `bulk-add-contacts-to-audience` | update | full | Subscribe up to 100 contacts to an audience. |
| `bulk-remove-contacts-from-audience` | delete | full | Remove up to 100 contacts from an audience. |
| `bulk-unsubscribe-contacts` | destructive | full | Unsubscribe up to 100 contacts from all marketing email. They stop receiving campaigns and automations. |
| `bulk-resubscribe-contacts` | update | full | Resubscribe up to 100 contacts. Only do this when they asked to receive email again. |
| `export-contacts` | read | full | Export contacts matching the filters as CSV text (email, names, subscription, audiences, tags, score, custom fields). |

## Segments (`segments`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-segment-fields` | read | full | List the fields, operators, and values that segment rules can use, including custom fields and audiences. |
| `preview-segment` | read | full | Count and sample the contacts a segment definition would hold, without saving it. |
| `create-segment` | create | full | Create a segment: a dynamic list of contacts from all contacts or chosen audiences, narrowed by filter rules. Campaigns can send to segments. Plans limit the number of segments (Pay as you go 3, Pro 10, Business 100). |
| `get-segment` | read | full | Retrieve a segment with its current contact counts. |
| `list-segments` | read | full | List segments in the workspace. |
| `update-segment` | destructive | full | Update a segment. Sending audience_ids or conditions replaces them; the previous values can't be restored. |
| `delete-segment` | delete | full | Delete a segment. Fails while a scheduled or sending campaign uses it; draft campaigns lose it. |
| `get-segment-growth` | read | full | Daily members, joins and leaves of a tracked segment. |
| `list-segment-contacts` | read | full | List the contacts currently in a segment. Tracked segments include when each contact joined. |

## Suppressions (`suppressions`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-suppression` | create | full | Add an email address to the suppression list so Emailit never sends to it. |
| `get-suppression` | read | full | Retrieve a suppression by ID or email address. |
| `list-suppressions` | read | full | List suppressed addresses with search, type, reason, and expiry filters. |
| `update-suppression` | update | full | Change the type, reason, or expiry of a suppression. |
| `delete-suppression` | delete | full | Remove an address from the suppression list so it can receive email again. |

## Webhooks (`webhooks`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `create-webhook` | external | full | Create a webhook: Emailit will send email, domain, contact, and campaign events to this URL. The response includes the signing secret. |
| `get-webhook` | read | full | Retrieve a webhook with its subscribed events and filter. |
| `list-webhooks` | read | full | List webhooks in the workspace. |
| `update-webhook` | external | full | Update a webhook URL, name, events, filter, or enable it again. Events then go to the new URL. |
| `delete-webhook` | delete | full | Permanently delete a webhook. Pending deliveries are dropped. |
| `test-webhook` | external | full | Send a sample event of the given type to the webhook URL and return the response. Limited to 5 per minute. |
| `reset-webhook-secret` | destructive | full | Rotate the webhook signing secret. The old secret stops working immediately; the new one is returned once. |
| `retry-failed-webhook-requests` | external | full | Send every failed delivery of a webhook to its URL again and re-enable the webhook. |
| `retry-webhook-request` | external | full | Send one webhook delivery to its URL again. |

## Campaigns (`campaigns`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-campaigns` | read | full | List marketing campaigns, optionally by status. |
| `get-campaign` | read | full | Retrieve a campaign with its content, recipients, and stats. |
| `create-campaign` | create | full | Create a draft campaign. Add recipients with update-campaign, then send with send-campaign. |
| `update-campaign` | destructive | full | Update a draft campaign. Passing content replaces its body and passing recipients replaces the audience and segment list (at least one must be included); the previous values can't be restored. With eCommerce (Pro, Business or Contract), content can use commerce tags: {{products source="best_sellers" limit="4"}}, {{coupon "key"}}, {{cart}}, {{customer.total_spent}}. |
| `delete-campaign` | delete | full | Permanently delete a campaign that has not been sent. |
| `send-campaign` | send | full | Send a campaign to its audiences now, or schedule it with scheduled_at, optionally spread out (throttled, recipient local time, best time per contact). Delivers to real subscribers, so confirm with the user first. |
| `get-campaign-stats` | read | full | Results of a sent campaign: delivered, opens, clicks, bounces, unsubscribes, mailbox providers, A/B variant results with the leader and its significance, and with eCommerce attributed orders and revenue (conversion rate, revenue per recipient). |
| `cancel-campaign` | destructive | full | Cancel a draft or sending campaign. Scheduled campaigns cannot be canceled; delete them to stop the send. Emails already delivered are not recalled. |

## Commerce: products, orders, carts and coupons (`commerce`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-products` | read | full | List the product catalog used by product blocks ({{products ...}}), recommendations and order items. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `get-product` | read | full | Retrieve one product by Emailit id (prd_xxx) or your shop id. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `upsert-product` | update | full | Create a product, or update it when the shop id exists. Only the fields sent are changed. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `upsert-products` | update | full | Sync up to 1,000 products at once. Invalid ones are reported and skipped. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `delete-product` | delete | full | Delete a product from the catalog. Orders keep their item details. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `list-orders` | read | full | List orders, optionally by contact, status, or the campaign or automation they are attributed to. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `get-order` | read | full | Retrieve an order with its items and attribution. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `upsert-order` | update | full | Record an order from your shop. New orders are credited to the campaign or automation email the buyer last clicked (or opened) and update the buyer's purchase metrics. Sending the same id again updates it. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `update-order-status` | update | full | Mark an order paid, fulfilled, partially refunded, canceled or refunded. Canceled orders stop counting as revenue; refunds are subtracted. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `list-carts` | read | full | List shopping carts: active, abandoned (idle past the commerce settings delay) or converted. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `upsert-cart` | update | full | Record the buyer's current cart. Idle carts of known contacts become abandoned and emit cart.abandoned. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `list-coupons` | read | full | List coupons with how many codes are available, assigned and redeemed. Content uses them as {{coupon "key"}}. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `get-coupon` | read | full | Retrieve a coupon by id (cpn_xxx) or key. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `create-coupon` | create | full | Create a coupon. unique: a pool of single-use codes, one per recipient (add codes from your shop with add-coupon-codes); static: one code for everyone (static_code). static_code is also the fallback when a unique pool runs out. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `add-coupon-codes` | create | full | Add codes to a unique coupon, or generate random ones (then create the same codes in your shop). Duplicates are skipped. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `get-commerce-settings` | read | full | Currency, attribution windows (days after a click or an open) and the cart abandonment delay. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `update-commerce-settings` | update | full | Change the commerce currency, attribution windows or cart abandonment delay. Attribution changes apply to new orders. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). Requires the Admin role in the workspace. |
| `get-commerce-overview` | read | full | Revenue, revenue credited to campaigns and automations, new vs returning customers, carts, top products and top campaigns for a date range (default last 30 days). eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |
| `get-contact-commerce` | read | full | A contact's purchase metrics (orders, spend, AOV, expected next order, churn risk), recent orders, open cart and recently viewed products. eCommerce: Pro, Business and Contract plans (403 plan_required on Pay as you go). |

## Automations (`automations`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-automations` | read | full | List automations with context, status, and name filters. |
| `get-automation` | read | full | Retrieve an automation with its steps and connections. |
| `get-automation-reference` | read | full | The config of every automation trigger and action (send_email, wait_until, condition, goal and the rest), settings and exit conditions, as the JSON Schema create-automation and update-automation check. Read it before writing or changing automation steps. |
| `create-automation` | create | full | Save a new automation as a draft: a trigger step, action steps, and connections between step keys. Read get-automation-reference first for the config of every trigger and action. Saving runs nothing; steps run only after start-automation (for each matching event) or trigger-automation (one run). Each action does the same as one tool: send_email = send-email with a template or inline MJML (type "mjml", source, subject, from), send_notification_email = send an internal notification email to yourself or your team in plain text or inline MJML (content_type "mjml", source), forward_email = forward-email, add_to_audience = add-audience-subscriber, remove_from_audience = remove-audience-subscriber, update_subscription = bulk-unsubscribe/resubscribe, edit_contact = update-contact, add_tag/remove_tag = add/remove-contact-tags, update_score = update-contact-score, create_contact = create-contact, add_to_suppressions = create-suppression, remove_from_suppressions = delete-suppression, exit_automation = remove-contact-from-automation. Steps that call webhooks (call_webhook) can only be added in the dashboard or the REST API. Create checks only the structure; start-automation runs the full checks and doesn't start while they fail (validate-automation runs them without starting). Flow steps: wait, wait_until (date / event / condition, with timeout), condition, goal (runs jump to it when the contact meets it), experiment, run_automation (enter or move to another automation), end_run, end. settings.exit_conditions cancels a contact's run when an event or condition matches (e.g. a purchase). Plans: goal steps and custom events (contact.on_event in exits, goals and waits) need Pro or Business; the contact.on_event trigger needs Business; segment triggers need a tracked segment (Pro and up); commerce triggers and events (contact.on_purchase, contact.abandoned_cart, contact.viewed_product, contact.back_in_stock) and commerce.* rules need eCommerce on Pro, Business or Contract (403 plan_required otherwise). Example "webinar": trigger contact.added_to_audience (registrants) -> wait_until date {type: "global", key: "webinar_date"} 1 day before -> send_email reminder -> wait_until date 1 hour before -> send_email; a goal on contact.on_event c:purchase -> add_tag customer -> exit_automation all -> run_automation onboarding; a separate automation on contact.score_changed threshold 50 starts the sales sequence. |
| `update-automation` | destructive | full | Change an automation's name, description or settings, or replace its steps and connections (same step types as create-automation, see get-automation-reference, checked in full). Passing steps or connections replaces the whole graph; the previous steps can't be restored. Send the automation's webhook (call_webhook) steps back as get-automation returned them, or without config, to keep them: they can't be added or changed here. Settings a step leaves out that older steps have (emit_events, remove_from_audience mode, send_email email_type and tracking) keep their saved values. |
| `delete-automation` | delete | full | Delete an automation. New events no longer start runs; runs already in progress finish. |
| `validate-automation` | read | full | Check a saved automation without changing it, as the dashboard does before Start: every step's settings (create-automation only checks the structure), a sender on a verified domain and a published template for each email step, segments, exit conditions and MJML. Returns { valid, errors }, with errors keyed by field (e.g. "steps.2.config.template_id" or "steps.welcome.config.from"). |
| `start-automation` | send | full | Start or resume an automation. It runs the validate-automation checks first and doesn't start while they fail: it returns 422 with errors keyed by field, which you fix with update-automation before starting again. From then on every event that matches its trigger starts a run that executes its steps for real, including sending emails and changing contacts (see get-automation for the steps). Each run uses 3 credits. |
| `pause-automation` | action | full | Pause an automation so new events don't start runs. Runs already in progress keep going. |
| `stop-automation` | destructive | full | Stop an automation and cancel every run in progress. Canceled runs can't be resumed, even if the automation is started again. |
| `trigger-automation` | send | full | Start one run of a running automation now. The run executes the automation's steps right away (see get-automation), including sending real emails. The automation needs a system.manual trigger step; in contact automations pass the contact as payload.contact_id. |
| `list-automation-runs` | read | full | List runs of an automation, optionally by status or contact. |
| `get-automation-run` | read | full | Retrieve one automation run with its step history. |
| `cancel-automation-run` | destructive | full | Cancel one running run: its waiting steps are canceled and no further steps run. Can't be undone. |
| `remove-contact-from-automation` | destructive | full | Cancel every running run of this automation for one contact (by contact_id or email), e.g. when they bought and must leave a sales sequence. With unsubscribe: true the automation also starts no new runs for them (like {{automation_unsubscribe_url}}) until resubscribe-contact-to-automation; their audiences and marketing status stay. |
| `list-automation-unsubscribes` | read | full | List contacts who left one automation ({{automation_unsubscribe_url}}, the dashboard, or remove-contact-from-automation with unsubscribe), newest first. The automation starts no runs for them. |
| `resubscribe-contact-to-automation` | update | full | Let an automation start runs again for a contact who left it. Runs canceled when they left stay canceled; the next trigger starts a new one. |
| `list-contact-automation-unsubscribes` | read | full | List the automations one contact left (up to 100, newest first), with each automation's name. Those automations start no runs for them until resubscribe-contact-to-automation. |
| `list-contact-automation-runs` | read | full | List one contact's runs across all automations (latest 100), e.g. to see which workflows they are in. |
| `get-automation-stats` | read | full | Return run totals by status and outcome for an automation. |
| `get-automation-step-stats` | read | full | Return totals for one step, including the delivery funnel for send_email steps. |

## Global values (`global_values`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-global-values` | read | full | List the workspace's global values: reusable values like a webinar date, booking link or offer URL, used as {{global.<key>}} in templates, automation steps and conditions. |
| `get-global-value` | read | full | Retrieve one global value by ID or key. |
| `create-global-value` | create | full | Create a global value, used as {{global.<key>}}. Automations can wait until a date value ("1 day before global.webinar_date"). |
| `update-global-value` | update | full | Change a global value. Emails sent from then on use the new value, and so do runs that reach a Wait until step afterwards; runs already waiting keep the date they read. |
| `delete-global-value` | delete | full | Delete a global value. Templates using it render it empty. |

## Forms (`forms`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-forms` | read | full | List signup forms with name, type, and status filters. |
| `get-form` | read | full | Retrieve a signup form with its definition and settings. |
| `create-form` | create | full | Create a draft signup form (popup, full page, flyout, embed, or banner). |
| `update-form` | update | full | Update a form name, type, definition, or settings. |
| `delete-form` | delete | full | Permanently delete a form. Embedded copies stop working. |
| `publish-form` | external | full | Publish a form so it starts collecting signups from anyone with its link or embed. |
| `unpublish-form` | action | full | Take a form offline. It stops collecting signups. |
| `reset-form-token` | destructive | full | Rotate the public form token. Existing embed codes stop working until updated. |

## Email verification (`verification`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `verify-email` | external | full | Check whether one address is deliverable. Result is safe, role, catch_all, unknown, inbox_full, disabled, disposable or invalid. Uses verification credits. |
| `create-verification-list` | external | full | Verify up to 10,000 addresses in the background with the full mailbox check, which asks each address's mail server. Uses verification credits for each address; poll get-verification-list for progress and result counts. |
| `list-verification-lists` | read | full | List bulk verification lists with their progress. |
| `get-verification-list` | read | full | Retrieve a verification list with progress and result counts. |
| `get-verification-list-results` | read | full | Return per-address results of a verification list, optionally by status or result. |

## Events (`events`)

| Tool | Kind | Scope | Description |
| --- | --- | --- | --- |
| `list-events` | read | full | List workspace events (email delivered, bounced, clicked, contact created, and more), newest first. |
| `get-event` | read | full | Retrieve one event with its full payload. |
| `send-event` | create | events | Record a workspace-defined event (type "w:<name>", validated against its definition) or a custom event (type "c:<name>", any JSON properties). Optionally attribute it to a contact by email or contact_id. Pro and Business plans (up to 100 / 1,000 event types); Pay as you go gets 403 plan_required. |
| `list-workspace-events` | read | full | List the workspace-defined event types (sent as w:<name>) with their typed properties. |
| `get-workspace-event` | read | full | Retrieve one workspace event definition. |
| `create-workspace-event` | create | full | Define a workspace event and its typed properties (string, number, date, boolean). Send it afterwards as w:<name>. Pro and Business plans. |
| `update-workspace-event` | destructive | full | Update a workspace event definition. `properties`, when given, replaces the whole list; properties left out are removed and can't be restored. Stored events are not changed. |
| `delete-workspace-event` | delete | full | Delete a workspace event definition. Stored events are kept; new events of this type are rejected. |
