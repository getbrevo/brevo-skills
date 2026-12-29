# Messages in an automation

Rules for the steps that send a message (email, SMS, WhatsApp, push, a notification to the
team, a one-to-one email), use wallet passes, or blocklist senders. Load it when the workflow
has one of them. The step schema (`automation_get_step_schema`) gives each field; this guide
adds what to look up, what to ask and how to read the answers.

## Email templates and senders

| Need | Do |
|---|---|
| An existing template (`send_email.template_id`) | Prefer `automation_get_templates` with `search` (the template's name, or its ID when the user gives a number) and a small `limit` (5 to 10): it lists the templates the automation editor offers, without their HTML. No match: retry with `status` `all`, and if it is found there, tell the user the template is inactive. A number can also match a name, so check that the returned `id` equals it. Copy the `id` as it is; prefer a template with `status` active and `has_sender` true, otherwise the step warns `template_inactive`, or `template_no_sender` unless it sets `send_email.sender`. Only if `automation_get_templates` isn't available or answers 404, use `templates_get_smtp_templates` (the `x-lookup`) with a small `limit` (5 to 10) and the template's name as a filter where the tool takes one: each template comes with its whole HTML, so a large page doesn't fit in your context. Read only `id`, `name`, `subject` and `sender`, and never repeat the HTML |
| A new email | Write it with `email-template-write`, check it with `email-template-check`, and save it with `email_editor_create_template` as an `automation_template` (see `email-template-to-dnd`), preferably with the `senderId` and `senderName` of an active sender from `senders_get_senders`: the automation sends from the template's sender unless the step sets `send_email.sender`, and a template with neither warns `template_no_sender` and cannot send |
| Sender for the template | `senders_get_senders`: an active one, for the template or for `send_email.sender`. The email needs one of them before the automation can send it |
| Sender for the step (`send_email.sender`) | Left out, the email goes out from its template's sender. To send from another sender or under another name, set `send_email.sender`: `email` of an active sender from `senders_get_senders` (`sender_not_found` otherwise), optional `name` (left out, the sender's own). It is written on the automation's copy, never on the source template, and also works for a template without a sender (no `template_no_sender`). In an edit, changing only `sender` keeps the copy. A step that keeps a saved template linked to the template library refuses it (`unsupported_setting`): change it in the Brevo editor, or pick another `template_id` to get a copy |

Each template is copied for the automation: later edits to the source template don't change
it. A saved template that the account's automations can't use is refused with
`not_available`: offer one of its automation templates instead.

UTM tracking, the update profile form, the unsubscribe page and attachments aren't step
settings: they belong to the email template, and the automation's copy keeps the source
template's. If the user asks for one, tell them to set it on the template in Brevo (for a step
already saved, on that email in the Brevo automation editor).

## Optional email settings

Add them only when the user mentions them:

- `tags`: a non-empty array of unique, non-empty strings.
- `frequency_cap: true`: applies the account's email frequency cap to this email.
- `reply_to`: an email address replies go to; left out, replies go to the sender.
- `cc` and `bcc`: exactly one of `contact_attribute` or `emails`.
  `{"contact_attribute": "<name>"}` is the exact name of a **text** attribute from
  `attributes_get_attributes` that holds an email address, matched like any attribute name
  (another case only when a single attribute matches). `{"emails": ["a@example.com"]}` is
  fixed addresses, at most 50, each listed once.
- `send_window: {"best_time": true}`: sends each email at the contact's best time. Email only,
  never with `days` or `exact_date_time`; needs an Enterprise, paid or Pro plan, else
  `restricted_by_plan`. It is read back as `best_time: true`.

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

A template (or SMS text) whose content uses `{{ params.* }}` needs `event_data` unless every
trigger is an event. You know this for a template or SMS text you wrote; for an existing template
you can't see its content, so the signal is validate's warning `event_variables_unset`.
`latest_event_instance` (`source` + `event_name`) works with any trigger: ask the user which
event's data the email shows; don't guess one.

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
  `template_not_found`: that `template_id` isn't one of the account's WhatsApp templates;
  look it up again, never type it.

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

- `mailbox_id`: the id of a shared mailbox from `mailboxes_get_shared_mailboxes` (private
  ones are never listed), unless the user asks to send from the contact owner's mailbox. When
  none is listed (or none matches the user's words), say so and ask before using the contact
  owner's mailbox; never switch on your own. The
  value for that, as the step schema names it (`contact_owner_default_mailbox`), stores no
  shared mailbox and warns `mailbox_contact_owner`: each email goes from the contact owner's
  default mailbox (the account's fallback one for a contact without an owner); tell the user.
  A mailbox with `reauthRequired` true may fail to send until it is reconnected in Brevo:
  tell the user.
- The step sends its `subject` and `message` as they are. For a mailbox template, pick it with
  `mailboxes_get_mailbox_templates`, read it with `mailboxes_get_mailbox_template`, and copy
  `subject` into `subject`, `htmlContent` into `message` and `id` into `template_id`, as the
  editor does. Never paste the HTML into the chat.

## Wallet passes (`brevo_wallet_notify`, `brevo_wallet_apply`, `brevo_wallet_apply_notify`)

Pass ids come from `wallet_get_active_passes` (422: wallet isn't enabled for the account).
It lists locked passes too, as the editor does (`locked`: imported with a type Google doesn't
let change).

Brevo doesn't check a pass id, so a new or changed wallet step gets the warning
`reference_not_checked` (an unchanged step in an edit doesn't repeat it). It is informational:
tell the user once to double-check the pass in Brevo; it never blocks activating.

## Message warnings

Relay each with its `message`, and offer the fix (except `template_already_copied` on a step
left unchanged, below):

| Warning | Means | Offer |
|---|---|---|
| `template_no_sender`, `template_inactive` | The email template has no sender, or is inactive: it can't send | A template with an active sender, or (`template_no_sender`) `send_email.sender`, before activating |
| `template_default_sender_name` | The email template has no sender name of its own: it goes out under the account sender's name. It doesn't appear once the step sets `sender` | Keep it, or `send_email.sender` with the name the user wants and an active sender from `senders_get_senders` (see "Sender for the step" above) |
| `mailbox_contact_owner` | The one-to-one email sends from each contact owner's default mailbox, not a shared one | Keep it, or a shared mailbox from `mailboxes_get_shared_mailboxes` |
| `unicode_needed` | The SMS text has characters outside the GSM alphabet while `unicode` is false | `unicode: true`, or plain characters |
| `us_compliance_off` | `organisation_prefix` or `unsubscribe_instructions` were sent without `manage_us_compliance: true`; they are not stored | Turn it on, or drop them |
| `event_data_unavailable` | Not every trigger is an event, so event variables (or a webhook's event data) stay empty for contacts that didn't start from one | `latest_event_instance`, or an event trigger |
| `event_variables_unset` | The template (or SMS text) uses `{{ params.* }}` but the step has no `event_data` and not every trigger is an event: the variables will be empty | Ask which event's data the message shows and set `event_data` `latest_event_instance` with its `source` and `event_name`; or tell the user the variables will be empty |
| `whatsapp_template_preview_unavailable` | The WhatsApp step was saved, but its template's preview picture couldn't be read, so the Brevo editor shows a generic preview | Nothing to fix: the message sends as usual |
| `template_already_copied` | After an edit, an email or SMS step kept its copy of a template: later edits of the source aren't used | Another template ID, if the user wants the current source |
| `template_sender_applied` | After an edit that changed `template_id`, the email now sends from the new template's sender, not the one sent back | Keep it, or `send_email.sender` with the old sender in a second edit |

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
  it sends (its copy of the template), and its settings (sender, reply-to, tags, frequency cap,
  send window, cc, bcc, `event_data`) are in its `send_email` object; an SMS's `event_data` is
  in its `send_sms` object. Describe the emails by name and subject, not by template ID.
- With `format: request`, an email step has its `sender`, `reply_to`, `tags`,
  `frequency_cap`, `send_window`, `cc` and `bcc` only when they can be sent back as stored. A
  `sender` sent back as read changes nothing while `template_id` stays the same.
- In an edit, a `send_email.template_id` sent back unchanged keeps the step's copy; another
  template ID is copied again. When changing `template_id`, the new template's sender applies
  even if `sender` is sent back as read; when it differs, the result has the warning
  `template_sender_applied` with both senders: tell the user, and to keep the old sender send
  `sender` again in a second edit. A new template without a sender keeps the `sender` sent back.
  Only a different `sender` overrides the template's. Changing only `sender`, `reply_to`,
  `tags`, `frequency_cap`, `send_window`, `cc` or `bcc` keeps the copy and updates those
  settings. This is refused with `unsupported_setting` when the step's template is a saved
  template rather than the automation's own copy, or when it would overwrite a stored setting
  the read doesn't return (for example preview text, or best time stored together with days
  or a date): leave that step unchanged, or edit it in the Brevo editor.
- A `send_sms.template_id` sent back unchanged keeps its copy too.
