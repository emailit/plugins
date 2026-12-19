# Emailit automation reference

## Triggers by context

| Context | Triggers |
| --- | --- |
| `contact` | `contact.added_to_audience`, `contact.removed_from_audience`, `contact.created`, `contact.updated`, `contact.tag_added`, `contact.tag_removed`, `contact.score_changed`, `contact.unsubscribed`, `contact.loaded_email`, `contact.clicked_in_email`, `contact.on_date`, `contact.date_anniversary`, `contact.on_event`, `form.submitted` |
| `email` | `email.received`, `email.delivered`, `email.bounced`, `email.complained`, `email.loaded`, `email.clicked`, `email.failed`, `email.suppressed`, `email.canceled` |
| `event` | Any custom name starting with `event.` (exactly one trigger) |
| Any | `system.manual` (run with `trigger-automation`). `system.schedule` is reserved: nothing fires it yet, so call `trigger-automation` from your own scheduler instead. |

`contact` and `email` automations can have several triggers, but they must all connect to the same first action.

Trigger `config` can narrow when it fires:

- `audience_id`: only for that audience (audience and unsubscribe triggers).
- `tag`: only that tag (`contact.tag_added`, `contact.tag_removed`). Tags are lowercase.
- `threshold` and `direction` (`up` default, or `down`): `contact.score_changed` fires once when the score crosses the value.
- `field`: `contact.updated` only when that field changed, e.g. `custom_fields.purchased`.
- `event_name`: `contact.on_event`, e.g. `purchase` (custom `c:purchase`) or `w:webinar.attended`.
- `date_field`, `offset` (`{ amount, unit: days|weeks, direction: before|after }`), `time` (`HH:MM`), `timezone`, `repeat` (`yearly`): date triggers.
- `automation_id`, `campaign_id`, `link_contains`: opens and clicks.
- `filter`: `{ "match": "all" | "any", "rules": [{ "field", "operator", "value" }] }` on the event payload.

## Actions by context

| Action | contact | email | event | Config |
| --- | --- | --- | --- | --- |
| `send_email` | yes | yes | yes | `type: "template"` with `template_id`, or `type: "mjml"` with `source`, `subject`, `from`; optional `from`, `from_name`, `subject`, `reply_to`, `to`, `text`, `email_type` (`marketing` default in contact context, or `transactional`) |
| `send_notification_email` | yes | yes | yes | `to` (address, comma-separated, or array up to 10), `subject`; `content_type` (`text` default, or `mjml` with `source`), optional `message`, `text`, `include_details` (default `true`; fills `{{notification_details}}` in MJML), `from`, `from_name`, `reply_to` |
| `wait` | yes | yes | yes | `seconds` (up to 2592000, 30 days) |
| `wait_until` | yes | dates only | dates only | `mode` `date` / `event` / `condition` (see below) |
| `condition` | yes | yes | yes | `filter` (see Conditions) |
| `goal` | yes | no | no | `event` matcher or `condition`; `if_not_met` `continue` / `wait` / `end` |
| `add_tag`, `remove_tag` | yes | no | no | `tags: ["customer"]` |
| `update_score` | yes | no | no | `operation` `add` / `subtract` / `set`, `value` (a whole number or a placeholder such as `{{payload.points}}`) |
| `edit_contact` | yes | no | no | `fields: [{ key, value, operation }]`, `operation` `set` / `clear` / `increment` / `decrement` (`clear` takes no value; `increment` and `decrement` go by 1 without one); optional `emit_events` |
| `add_to_audience`, `remove_from_audience` | yes | no | no | `audience_id`; optional `emit_events`. `remove_from_audience` also takes `mode`: `remove` (default) deletes the membership, `unsubscribe` keeps the contact on the audience as unsubscribed |
| `update_subscription` | yes | no | no | `action` `subscribe` / `unsubscribe`, `scope` `audience` / `all_audiences` (unsubscribe only) / `global`, `audience_id` |
| `run_automation` | yes | yes | yes | `automation_id`; `exit_current: true` moves the contact |
| `exit_automation` | yes | no | no | `automation_ids: [...]` or `all: true` |
| `end_run` | yes | yes | yes | none; ends the whole run |
| `experiment` | yes | yes | yes | `variants: [{ key, weight }]`, optional `control` |
| `end` | yes | yes | yes | none; ends this branch |
| `forward_email` | no | yes | yes | `to`; optional `from`, `subject` |
| `add_to_suppressions` | no | yes | yes | `email` or `email_field` in `event` context; optional `type` (default `recipient`), `reason` |
| `remove_from_suppressions` | no | yes | yes | `email` or `email_field` in `event` context |
| `create_contact` | no | yes | yes | `email` or `email_field` in `event` context; optional `first_name` (or `name_field`), `audience_id`, `emit_events` |
| `call_webhook` | dashboard and REST API only | | | not accepted by `create-automation`; ask the user to add it in the dashboard. `update-automation` keeps an automation's existing webhook steps when you send them back with the same key and the config `get-automation` returned (or no config), and refuses new or changed ones |

In `email` context the suppression and contact actions use the email's recipient. In `event` context there is no contact or email, so set `config.email`, usually from the payload: `{ "email": "{{payload.email}}" }`. Steps made in the dashboard store a payload path in `email_field` (and `name_field`) instead, such as `"payload.email"`; that works too, so keep it when you send the step back. Config strings can use `{{payload.*}}`, `{{meta.*}}`, `{{contact.*}}`, `{{cf.<key>}}`, `{{global.<key>}}` (workspace global values), `{{tags}}` and `{{email.*}}`.

`emit_events` (default `true`) on contact steps sends the contact or subscriber event the change causes, which can start other automations. Steps saved before Automations v2 have `emit_events: false`, and their `remove_from_audience` steps `mode: "unsubscribe"`. `update-automation` keeps both, and a `send_email` step's `email_type` and `tracking`, when a step leaves them out.

Marketing `send_email` steps skip contacts who unsubscribed and add an unsubscribe link (`{{unsubscribe_url}}`) and `List-Unsubscribe` headers. Use `email_type: "transactional"` only for receipts and similar.

## Wait until

- Date: `{ "mode": "date", "date": { "type": "global", "key": "webinar_date" }, "offset": { "amount": 1, "unit": "days", "direction": "before" }, "time": "09:00", "timezone": "Europe/Prague", "if_passed": "continue" }`. `date.type` is `contact` (with `field`, e.g. `custom_fields.renewal_date`), `global` (with `key`), `fixed` (with `value`) or `payload` (with `path`). Branches: `default`, and `passed` when `if_passed` is `branch`.
- Event: `{ "mode": "event", "event": { "event": "contact.clicked_in_email" }, "timeout": { "amount": 2, "unit": "days" } }`. Branches: `matched`, `timeout`.
- Condition: `{ "mode": "condition", "condition": { "match": "all", "rules": [...] }, "timeout": ... }`. Branches: `matched`, `timeout`.

## Conditions

`{ "match": "all" | "any", "rules": [...] }`; a rule is `{ field, operator, value }` or a nested group.

- Contact fields (`email`, `first_name`, `last_name`, `created_at`, `score`, `unsubscribed`), `custom_fields.<key>`, `global.<key>`, `payload.<path>`: `equals`, `not_equals`, `contains`, `not_contains`, `starts_with`, `ends_with`, `in`, `not_in`, `is_set`, `is_not_set`, `greater_than`, `less_than`, `greater_or_equal`, `less_or_equal`, `is_true`, `is_false`, `before`, `after`, `on`, `is_past`, `is_future`, `within_last`, `within_next`, `more_than_ago`, `more_than_from_now` (days).
- `tags`: `contains`, `not_contains`, `in`, `not_in`, `is_set`, `is_not_set`.
- `audience` with an `aud_` ID as value: `is_subscribed`, `is_not_subscribed`, `is_member`, `is_not_member`.
- `engagement`: `opened`, `not_opened`, `clicked`, `not_clicked`; value `"run"`, `"automation"`, `{ "scope": "step", "step": "<key>" }` or `{ "scope": "any", "days": 30 }`.
- `subscribed`: `is_true` when the contact can get marketing email.

## Settings: exits and re-entry

- `exit_conditions`: up to 20 items that cancel a contact's run at once. Event: `{ "event": "contact.on_event", "event_name": "purchase" }`, `{ "event": "contact.tag_added", "tag": "customer" }`. Condition: `{ "condition": { "match": "all", "rules": [{ "field": "custom_fields.purchased", "operator": "is_true" }] } }`.
- `exit_on_audience_removal: true`: runs started by `contact.added_to_audience` end when the contact leaves or unsubscribes from that audience. Set it for sequences tied to an audience (carts, trials).
- `allow_reentry` (default `true`), `cooldown_seconds`, `max_concurrent_runs`, `on_step_failure` (`stop` or `skip`).

## Branches

- `condition` takes `yes` or `no`.
- `wait_until` takes `matched` / `timeout` (events, conditions) or `default` / `passed` (dates).
- `experiment` takes the branch named after the chosen variant key.
- Other steps continue on `default` (the branch can be omitted).
- A `goal` step is also reached out of order: when the contact meets the goal, the run jumps to it.
- Plans: `goal` steps and custom events in exits, goals and waits need Pro or Business; the `contact.on_event` trigger needs Business. Saving otherwise returns `403 plan_required`. What an automation already has keeps working after a downgrade.

## Example: welcome series

Contact joins the Newsletter audience, gets a welcome email, waits 3 days, then gets a tips email only if their `plan` custom field is still empty.

```json
{
  "name": "Welcome series",
  "context": "contact",
  "settings": { "exit_on_audience_removal": true },
  "steps": [
    { "key": "joined", "type": "trigger", "trigger": "contact.added_to_audience", "config": { "audience_id": "aud_..." } },
    { "key": "welcome", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "tem_welcome" } },
    { "key": "wait3d", "type": "action", "action": "wait", "config": { "seconds": 259200 } },
    { "key": "check", "type": "action", "action": "condition", "config": { "filter": { "match": "all", "rules": [{ "field": "custom_fields.plan", "operator": "is_not_set" }] } } },
    { "key": "tips", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "tem_tips" } },
    { "key": "done", "type": "action", "action": "end" }
  ],
  "connections": [
    { "from": "joined", "to": "welcome" },
    { "from": "welcome", "to": "wait3d" },
    { "from": "wait3d", "to": "check" },
    { "from": "check", "to": "tips", "branch": "yes" },
    { "from": "check", "to": "done", "branch": "no" }
  ]
}
```

## Example: webinar with buyers leaving promotions

Registrants get reminders before `global.webinar_date` (create it with `create-global-value`, type `datetime`). Attendees are tagged `webinar-attended` by the webinar tool through `add-contact-tags`. Buyers get the tag `customer`, which exits this automation, and a separate "Buyers" automation moves them out of every promotion into onboarding. Leads above score 50 enter sales through a third automation on `contact.score_changed` with `threshold: 50`.

```json
{
  "name": "Webinar",
  "context": "contact",
  "settings": { "exit_on_audience_removal": true, "exit_conditions": [{ "event": "contact.tag_added", "tag": "customer" }] },
  "steps": [
    { "key": "registered", "type": "trigger", "trigger": "contact.added_to_audience", "config": { "audience_id": "aud_..." } },
    { "key": "day_before", "type": "action", "action": "wait_until", "config": { "mode": "date", "date": { "type": "global", "key": "webinar_date" }, "offset": { "amount": 1, "unit": "days", "direction": "before" } } },
    { "key": "reminder", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "webinar-reminder" } },
    { "key": "attended", "type": "action", "action": "wait_until", "config": { "mode": "event", "event": { "event": "contact.tag_added", "tag": "webinar-attended" }, "timeout": { "amount": 1, "unit": "days" } } },
    { "key": "offer", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "webinar-offer" } },
    { "key": "score", "type": "action", "action": "update_score", "config": { "operation": "add", "value": 20 } },
    { "key": "follow_up_b", "type": "action", "action": "send_email", "config": { "type": "template", "template_id": "webinar-recording" } }
  ],
  "connections": [
    { "from": "registered", "to": "day_before" },
    { "from": "day_before", "to": "reminder" },
    { "from": "reminder", "to": "attended" },
    { "from": "attended", "to": "offer", "branch": "matched" },
    { "from": "offer", "to": "score" },
    { "from": "attended", "to": "follow_up_b", "branch": "timeout" }
  ]
}
```

"Buyers" automation: trigger `contact.tag_added` with `tag: "customer"`, then `exit_automation` with `all: true`, then `run_automation` with the onboarding automation's ID and `exit_current: true`.

## Example: bounce clean up

```json
{
  "name": "Suppress hard bounces",
  "context": "email",
  "steps": [
    { "key": "bounced", "type": "trigger", "trigger": "email.bounced" },
    { "key": "suppress", "type": "action", "action": "add_to_suppressions" }
  ],
  "connections": [{ "from": "bounced", "to": "suppress" }]
}
```

## Example: manual trigger with a payload

Use `system.manual` and run it with `trigger-automation`, passing `payload` (for example `{ "email": "user@example.com" }`). The automation must be running. Its steps may send real email, so confirm first.

## Runs

Run statuses: `running`, `completed`, `failed`, `canceled`. Filter `list-automation-runs` by `status` or `contact_id` (it pages with `page` and `per_page`, not `limit`), then open one with `get-automation-run` to see each step's outcome, error and what it waits for. `cancel-automation-run` stops one run, `remove-contact-from-automation` stops a contact's runs in one automation (with `unsubscribe: true` the automation also starts no new runs for them), and `list-contact-automation-runs` shows every automation a contact is in. `list-automation-unsubscribes` lists who left one automation, `list-contact-automation-unsubscribes` lists the automations one contact left, and `resubscribe-contact-to-automation` lets them back in.
