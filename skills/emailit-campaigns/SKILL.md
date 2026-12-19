---
name: emailit-campaigns
description: This skill should be used when the user asks to "create a campaign", "send a newsletter", "schedule a campaign", "A/B test a subject", "build an audience", "import contacts", "create a welcome series", "set up an automation", "add a signup form", or "see campaign results" in Emailit. Covers audiences, contacts, campaigns, automations, and signup forms, with safe sending.
---

# Emailit campaigns, automations, and audiences

Marketing email in Emailit is built from audiences (lists of subscribers), campaigns (one send to one or more audiences), automations (event driven flows), and forms (signup capture). Every recipient must have opted in.

## Before anything sends

- Confirm the workspace with `get-current-workspace`.
- Confirm a verified sending domain with `list-domains`. The campaign `from_email` must use it.
- Confirm consent: never send to purchased, rented, or scraped lists. If the user mentions one, decline and explain why.
- Show a summary and wait for an explicit yes before `send-campaign`, `trigger-automation`, or `start-automation`.

## Audiences and contacts

- Create a list: `create-audience` with `name`. Settings go on `create-audience` or `update-audience`: `visibility` (`public` lists show on the recipient's manage subscriptions page; new lists are `private`), `public_name` and `public_description` (what subscribers see), `double_opt_in: { "enabled": true }` (people confirm by email before they join; needs a verified sending domain), `confirmation_email: { "enabled": true }` (a "you're subscribed" email), and `unengaged: { "exclude": true, "days": 365 }`.
- Add someone: `add-audience-subscriber` with the audience `id`, `email`, and optional `first_name`, `last_name`, `custom_fields`. It creates the contact if needed. With double opt-in on, the person gets the double opt-in email and joins once they confirm.
- Clean up lists: `merge-audiences` copies other audiences' subscribers into one (people already in it keep their status, unsubscribed people stay unsubscribed); `delete_sources: true` also deletes the merged audiences. `update-audience` with `archived: true` hides a list from pickers and stops its subscribe URL without deleting anything. Confirm merges with deletion first.
- Many subscribers of one audience: `bulk-update-audience-subscribers` (subscribe or unsubscribe) and `bulk-remove-audience-subscribers`, by subscriber ids or every subscriber matching a filter such as `engagement: "unengaged"`.
- Contacts across all audiences: `list-contacts`, `get-contact`, `create-contact` (can join `audiences` directly), `update-contact`.
- Many at once, up to 100 contact IDs per call: `bulk-add-contacts-to-audience`, `bulk-remove-contacts-from-audience`, `bulk-unsubscribe-contacts`, `bulk-resubscribe-contacts`, `bulk-delete-contacts`. Confirm deletes and unsubscribes, and only resubscribe people who asked for email again.
- Segments (every plan; Pay as you go 3, Pro 10, Business 100): `list-segment-fields` for the fields and operators, `preview-segment` to count a definition, then `create-segment` with optional `audience_ids` and `conditions`. Campaigns send to segments or exclude them.
- Commerce (Pro, Business and Contract; `403 plan_required` on Pay as you go): `upsert-products`, `upsert-order` and `upsert-cart` record shop data, so campaigns report revenue and automations can start on `contact.on_purchase` or `contact.abandoned_cart`.
- Export: `export-contacts` returns CSV for the matching contacts.

For large imports (thousands of rows) point the user to CSV import in the dashboard; tool calls one at a time are slow and rate limited.

## Campaigns

Flow: **create draft, set recipients, review, test, send or schedule.**

1. `create-campaign` with `name`, `subject`, `from_email`, `from_name`, `preview_text`, `content`, and `content_type` (use `html`, `mjml` for a responsive design Emailit compiles, or `text` for plain text). It returns a draft (`cmp_...`).
2. `update-campaign` with `recipients: [{ "audience_id": "aud_..." }]` or `{ "segment_id": "seg_..." }`. Add `"exclude": true` to leave out an audience or segment. Passing `recipients` replaces the whole list, and at least one included audience or segment is required.
3. Review: `get-campaign`. Read back the subject, from, and `recipients` (audiences and exclusions); it has no recipient count. For a rough size, `get-audience` shows each audience's `subscribers_count`, before exclusions, unsubscribes, and suppressions. Show the content summary.
4. Test: offer to `send-email` the same subject and HTML to the user's own address first.
5. Send: after a clear yes, `send-campaign` with the `id`. Add `scheduled_at` (ISO 8601) to schedule it instead. `send_strategy` spreads the send: `throttled` (`send_options.per_hour`), `local_time` (`send_options.local_time` as `YYYY-MM-DDTHH:mm` in each contact's time zone), or `smart_time` (each contact at the hour they usually engage, within `send_options.window_hours`).
6. Stop it: `cancel-campaign` works on draft and sending campaigns. A scheduled campaign cannot be canceled; `delete-campaign` removes it so it never sends. Confirm either one first.

Personalize with `{{first_name}}`, `{{last_name}}`, `{{email}}`, `{{cf.<field>}}` for custom fields, and `{{unsubscribe_url}}`. Campaigns render with Temple, so add a fallback for empty values (`{{first_name|"there"}}`) and show blocks conditionally (`{{#if cf.plan}}...{{else}}...{{/if}}`). Any other `{{...}}` renders as empty. Emailit adds List-Unsubscribe headers but no unsubscribe link or footer to the body, so every campaign body must contain `{{unsubscribe_url}}`.

Campaign writing guidance and an HTML starter are in `references/campaigns.md`.

### Settings and A/B tests

`create-campaign` and `update-campaign` also take:

- `smart_sending_hours`: skip contacts another campaign emailed within that many hours (16 is common; `null` turns it off).
- `exclude_unengaged`: skip contacts sent 3 or more campaigns in 90 days who opened or clicked none. Separately, an audience with `unengaged.exclude` on skips its subscribers with no open, click or join in its `unengaged.days`, in every campaign that includes it.
- `utm_tracking` and `utm_params`: add UTM parameters to links. Values can use `{campaign_name}`, `{campaign_id}`, `{subject}`, `{variant}`, `{send_date}`.
- `tags`: labels for filtering and the calendar.
- `ab_test`: `{ "enabled": true, "winner_metric": "opened" | "clicked", "test_size_percent": 20, "duration_hours": 4, "variants": [{ "name": "A", "subject": "..." }, { "name": "B", "subject": "..." }] }`. Each version can override the subject, preview text, from name, and HTML. The winner goes to the rest of the audience after `duration_hours`.

### Results

`get-campaign` returns the status, `sent_at`, and the recipients. `get-campaign-stats` returns sent, delivered, opened, clicked, bounced, and unsubscribed counts, and per-version A/B results. Opens are approximate (Apple Mail loads every image), so prefer clicks when comparing.

## Automations

An automation is a graph of steps. A trigger step starts a run; action steps run in order along connections.

1. Pick the `context`:
   - `contact`: runs per contact (audience joins, updates, dates, clicks).
   - `email`: runs per email event (delivered, bounced, received).
   - `event`: runs on a custom `event.*` trigger.
2. Read `get-automation-reference` for the config of each trigger and action you need, then call `create-automation` with `name`, `context`, `steps`, and `connections`. It is created as a draft.
3. Check it with `get-automation`. Explain the flow in plain words. `create-automation` only checks the structure: run `validate-automation` and fix what it reports with `update-automation` (a missing template, a sender on an unverified domain, an incomplete step).
4. `start-automation` after the user confirms. It runs the same checks and doesn't start while they fail: it returns `422` with `errors` to fix with `update-automation`. `pause-automation` and `stop-automation` stop new runs.
5. Monitor with `list-automation-runs` (`page` and `per_page`, optional `status`), `get-automation-run`, `get-automation-stats`, and `get-automation-step-stats`.

Step shape:

```json
{ "key": "welcome", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "tem_..." } }
```

Connections join step keys: `{ "from": "trigger", "to": "welcome" }`. After a `condition` step use `"branch": "yes"` or `"branch": "no"`. After a `wait_until` step use `matched` / `timeout` (events, conditions) or `default` / `passed` (dates). After an `experiment` step use the variant key as the branch.

For sequences that should stop when the contact buys or leaves the list, set `settings.exit_conditions` (for example `{ "event": "contact.tag_added", "tag": "customer" }`) and `settings.exit_on_audience_removal: true`. Use `goal` steps to jump a run forward when the contact converts, `add_tag` / `update_score` steps to label and score contacts, and global values (`create-global-value`, `{{global.<key>}}`) for shared dates and links.

Valid triggers and actions for each context, config fields, and full examples are in `references/automations.md`. `send_email` steps send a published template, so create and publish the template first (`create-template`, `publish-template`).

## Forms

- `create-form` with `name` and `type` (`popup`, `full_page`, `flyout`, `embed`, or `banner`). The form `definition` and `settings` are easiest to design in the dashboard editor; offer to create a draft and let the user style it there.
- `publish-form` starts collecting signups; `unpublish-form` stops it.
- `reset-form-token` invalidates the old embed token. Embedded forms stop working until the snippet is updated, so confirm first.

## Common requests

| Request | Tools |
| --- | --- |
| "Send our April newsletter to Customers" | `list-audiences`, `create-campaign`, `update-campaign`, `get-campaign`, then confirm and `send-campaign` |
| "Welcome new subscribers" | `create-template`, `publish-template`, `create-automation` (trigger `contact.added_to_audience` with `audience_id`), `start-automation` |
| "Stop reminders when they buy" | `update-automation` with `settings.exit_conditions`, or `remove-contact-from-automation` from the user's app |
| "Remind webinar registrants the day before" | `create-global-value` (`webinar_date`), `create-automation` with a `wait_until` date step on `global.webinar_date` |
| "Tag buyers and score leads" | `add-contact-tags`, `update-contact-score`, or `add_tag` / `update_score` steps |
| "How did last week's campaign do?" | `list-campaigns`, `get-campaign-stats` |
| "Remove everyone who bounced from this list" | `list-suppressions` (type bounce), `list-audience-subscribers`, `remove-audience-subscriber` after confirming |
