# Filters from the user's words

Load it when a field's `x-lookup` is `automation_generate_filter`: an if/else branch, a
trigger's `filter` (the event's properties) or `contact_filter`, the custom filter trigger, a
wait for an event, or an exit or restart condition. The field's schema says which touchpoint
it takes.

## Generate it, never write it

Call `automation_generate_filter` once per filter, with:

- `description`: one condition in plain words, 10 to 250 characters, written about contacts,
  as Brevo's segments read it: "contacts who opened an email in the last 30 days", "contacts
  who placed an order above 100 EUR", "contacts whose CITY is Paris". Use the account's
  attribute names (`attributes_get_attributes`) and the user's values; add nothing they
  didn't say. If the condition is vague ("good customers"), ask what it means first.
- `touchpoint`: the one the field's schema names.
- For `trigger_event`, `wait_until_event` and `exit_restart_event`, also `event_source` and
  `event_name`: the event the filter is on. For a trigger or a condition, its catalog
  `category` and its type (`ecommerce` and `order_created`); for a wait, its own `source` and
  `event_name`. Only that event's properties are kept, so name the event in the description.

| Touchpoint | Where | Takes |
|---|---|---|
| `conditional_split` | A branch's `filter` | Contacts and their past events |
| `trigger_event` | A trigger's `filter` | The triggering event's properties |
| `trigger_contact` | A trigger's `contact_filter` | Contact attributes, lists, segments |
| `custom_filter_trigger` | `contact_match_custom_filter`'s `filter` | Contacts and their past events |
| `wait_until_event` | A wait's `filter` | The awaited event's properties |
| `exit_restart_event` | An event condition's `filter` | The event's properties |
| `exit_restart_contact` | A `contact_match_custom_filter` condition's `filter` | Contacts and their past events |

## Send it

- Put the returned `filter` in the node's `filter` (or `contact_filter`) as it is, or
  `filter_ref` in its `filter_ref` (or `contact_filter_ref`), never both. A `filter_ref` lasts
  24 hours and only for the touchpoint and event it was made for; after that, generate it
  again. With the warning `filter_ref_unavailable` there is none: send `filter`.
- Never change a returned filter. To change the condition, generate a new one from new words.
- In the plan, describe each filter by the words it came from ("Branch 'Big spenders':
  contacts who placed an order above 100 EUR").
- A workflow read back with `automation_get_workflow` has each filter as stored; sending it
  back unchanged keeps it.

## Warnings and refusals

| Answer | Do |
|---|---|
| Warning `owner_not_resolved` | The words are about "me" (an owner, an assignee), which matches nobody here: ask which user, and name them (by email) |
| Validate warning `loyalty_program_unscoped` | A loyalty trigger has no program field and `automation_generate_filter` can't scope it to one program, so without a filter it starts for every loyalty program. Tell the user to set the program in the trigger's filter in the Brevo editor |
| Warning `email_scope_any` | The words limit an email event to marketing emails; the workflow's email filter applies to every email. Tell the user |
| 422 `filter_not_generated` | The message says why (such as an attribute the account doesn't have): fix the words once from it, then ask the user |
| 422 `unsupported_source` | No filter for this event yet (such as a page visit's URL): leave the filter out, so every such event counts. Put it in the plan's "Not added" line and the result, and say to set it in the Brevo editor; never save the trigger as if the filter were there |
| 422 `mixed_filter` | The words don't fit the touchpoint: an event's properties only, or contacts only. Rephrase, or use the other field (`filter` or `contact_filter`) |
| 400 | A parameter is wrong; the message says which |
| 429 | The account's hourly limit of generated filters: stop, tell the user, try later. Never loop |
| 503, 504 | Try again once a little later; then tell the user |
| Validate: `invalid_filter`, `filter_ref_not_found` | Generate it again, with the field's touchpoint and event |
| Validate: `mixed_filter` | Send `filter` or `filter_ref`, not both, or regenerate for the right touchpoint |
| Validate: `list_not_found` at a filter's path | The filter names a list the account doesn't have: find it with `lists_get_lists`, then generate the filter again with its exact name; ask if nothing matches |
