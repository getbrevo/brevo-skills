# Messages in an automation

Rules for the steps that send a message (email, SMS, WhatsApp, push, a notification to the
team, a one-to-one email), use wallet passes, or blocklist senders. Load it when the workflow
has one of them. The step schema (`automation_get_step_schema`) gives each field; this guide
adds what to look up, what to ask and how to read the answers.

## Email templates and senders

| Need | Do |
|---|---|
| An existing template (`send_email.template_id`) | `templates_get_smtp_templates`, with a small `limit` (5 to 10) and the template's name from the user as a filter where the tool takes one: each template comes with its whole HTML, so a large page doesn't fit in your context. Read only `id`, `name`, `subject` and `sender`, and never repeat the HTML |
| A new email | Write it with `email-template-write`, check it with `email-template-check`, and save it with `email_editor_create_template` as an `automation_template` (see `email-template-to-dnd`), always with the `senderId` and `senderName` of an active sender from `senders_get_senders`: the automation sends from that sender, and a template without one warns `template_no_sender` and cannot send |
| A sender | `senders_get_senders`. Each email template needs an active sender before the automation can send it |

Each template is copied for the automation: later edits to the source template don't change
it. A saved template that the account's automations can't use is refused with
`not_available`: offer one of its automation templates instead.

## Optional email settings

Add them only when the user mentions them:

- `tags`: a non-empty array of unique, non-empty strings.
- `frequency_cap: true`: applies the account's email frequency cap to this email.
- `cc` and `bcc`: `{"contact_attribute": "<name>"}`, the exact name of a **text** attribute
  from `attributes_get_attributes` that holds an email address, matched like any attribute
  name (another case only when a single attribute matches). Fixed addresses aren't supported:
  say so if the user gives one, and offer a text attribute or leaving it out.

## Send window (email, SMS, WhatsApp, push, one-to-one email)

`{"timezone": "Europe/Paris", "days": [{"day": "monday", "from": "09:00", "to": "18:00"}]}` or
`{"timezone": "Europe/Paris", "exact_date_time": "2026-12-24T09:00:00+01:00"}`, never both.
Times are two-digit `HH:MM` (`09:00`, not `9:00`), `from` before `to`, each day once; outside
them the message waits for the next allowed time. An exact date must be in the future and at
most 2 years ahead. Ask the time zone if the user didn't give it; never assume one. Without a
send window the message goes as soon as the contact reaches the step.

## Event data (email, SMS, team notification)

When a message should show data of an event (`{{ params.* }}` variables, "the deal name",
"the order total"), ask which event: the one that started the automation, or the contact's
latest event of a given kind.

- `{"mode": "event_triggered_automation"}`: the event that started the run.
- `{"mode": "latest_event_instance", "source": "deals", "event_name": "deal_created"}`: the
  contact's latest event of that kind, whatever started the run (`source` and `event_name`
  required, an event the account has, as the catalog lists it).

Without `event_data`, a workflow whose triggers are all events uses the triggering event (it
reads back as `event_triggered_automation`); other workflows get no event data.
`event_triggered_automation`, or a webhook's `include_event_data`, with no event trigger
gives the warning `event_data_unavailable`: the variables stay empty for contacts that didn't
start from an event, so tell the user and offer `latest_event_instance` (or an event trigger).

## SMS

- The text is `content`, or `template_id`: an SMS template from
  `transac_templates_get_sms_templates`, when the user names an existing one. The template is
  copied for the automation and replaces `content` and the US compliance fields; `sender`
  and `sms_type` (`transactional` or `marketing`) are still required. If the catalog lists
  `template_id` in `unavailable_fields`, SMS templates aren't enabled: write `content`, after
  telling the user.
- `link_tracking: true` shortens and tracks the SMS links, as the editor's link shortener does.
- US compliance, text SMS only: `manage_us_compliance`, `organisation_prefix`,
  `unsubscribe_instructions` (the last two only with `manage_us_compliance: true`).

## WhatsApp (`send_whatsapp`, the `whatsapp_reply` trigger)

- First check WhatsApp is set up. If `whatsapp_campaigns_get_whats_app_senders` refuses (400:
  not registered) or lists no number with `allowSending` true, it isn't: don't add
  `send_whatsapp` or a `whatsapp_reply` trigger, and tell the user to set up WhatsApp in Brevo
  first. Brevo doesn't check this.
- Sender: from the same lookup, pick a number with `allowSending` true, as the editor does,
  and copy its `wabaId` and `phoneNo` as they are into `from_number` `waba_id` and `phone_no`
  (its `name` as `label`): no `+`, no country code.
- Template: `whatsapp_campaigns_get_whats_app_templates`, an approved one; send its `id` as
  `template_id` and its `name` as `template_name`. Its variables read the triggering event.

## Push (`send_push`)

- `push_get_templates` lists the templates that have notification content; send the `id` as
  `template_id`. The template is copied for the automation, as for an email.
- `platforms` only when the user names some; left out, every platform.

## Team notification (`notify_by_email`)

An internal email about the contact, to your team. Sender: `sender_email` and `sender_name`
of an active sender from `senders_get_senders`. Recipients: either `contacts` (each `id` and
`email` from `contacts_get_contacts`, searched by the address the user gives) or
`contact_attribute` (an attribute holding the address, or the contact's owner, as the step
schema says). Write the subject and HTML with the user.

## One-to-one email (`send_one_to_one_email`)

- `mailbox_id`: a shared mailbox from `mailboxes_get_shared_mailboxes` (private ones are never
  listed), or the contact owner's default mailbox, as the step schema says. One with
  `reauthRequired` true may fail to send until it is reconnected in Brevo: tell the user.
- The step sends its `subject` and `message` as they are. For a mailbox template, pick it with
  `mailboxes_get_mailbox_templates`, read it with `mailboxes_get_mailbox_template`, and copy
  `subject` into `subject`, `htmlContent` into `message` and `id` into `template_id`, as the
  editor does. Never paste the HTML into the chat.

## Wallet passes (`brevo_wallet_notify`, `brevo_wallet_apply`, `brevo_wallet_apply_notify`)

Pass ids come from `wallet_get_active_passes` (422: wallet isn't enabled for the account).
It lists locked passes too, as the editor does (`locked`: imported with a type Google doesn't
let change).

## Message warnings

Relay each with its `message`, and offer the fix (except `template_already_copied` on a step
left unchanged, below):

| Warning | Means | Offer |
|---|---|---|
| `template_no_sender`, `template_inactive` | The email template has no sender, or is inactive: it can't send | A template with an active sender, before activating |
| `unicode_needed` | The SMS text has characters outside the GSM alphabet while `unicode` is false | `unicode: true`, or plain characters |
| `us_compliance_off` | `organisation_prefix` or `unsubscribe_instructions` were sent without `manage_us_compliance: true`; they are not stored | Turn it on, or drop them |
| `event_data_unavailable` | Not every trigger is an event, so event variables (or a webhook's event data) stay empty for contacts that didn't start from one | `latest_event_instance`, or an event trigger |
| `template_already_copied` | After an edit, an email or SMS step kept its copy of a template: later edits of the source aren't used | Another template ID, if the user wants the current source |

`template_already_copied` on a step the user didn't change is expected and only informs. Don't
relay it step by step: say once in the change summary that those messages keep their template
copies, and offer to copy again only if the user says the source template changed.

## Blocklisting senders

`blocklist_contact` with `scope`: `transactional` (transactional emails from the `senders`
listed; `senders` required), `marketing` (every marketing email; no `senders`) or `both`
(`senders` optional). Take the sender email addresses from `senders_get_senders`: Brevo
doesn't check them, so never type one from the user's words alone. If the user's words don't
make the scope clear, ask.

## Reading back and editing messages

- `automation_get_workflow`: each email step's `message` has the `template_name` and `subject`
  it sends (its copy of the template), and its settings (tags, frequency cap, send window, cc,
  bcc, `event_data`) are in its `send_email` object; an SMS's `event_data` is in its
  `send_sms` object. Describe the emails by name and subject, not by template ID.
- With `format: request`, an email step has its `tags`, `frequency_cap`, `send_window`, `cc`
  and `bcc` only when they can be sent back as stored.
- In an edit, a `send_email.template_id` sent back unchanged keeps the step's copy; another
  template ID is copied again. Changing only `tags`, `frequency_cap`, `send_window`, `cc` or
  `bcc` keeps the copy and updates those settings. This is refused with
  `unsupported_setting` when the step's template is a saved template rather than the
  automation's own copy, or when it would overwrite a stored setting the read doesn't return
  (for example reply-to, preview text, a send-at-best-time window, or a fixed cc address):
  leave that step unchanged, or edit it in the Brevo editor.
- A `send_sms.template_id` sent back unchanged keeps its copy too.
