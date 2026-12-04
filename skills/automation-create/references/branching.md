# Flow steps: splits, waits, jumps, other automations and exits

Load it when the user's automation needs more than one step after another, or contacts must
leave or restart it when something happens, and `automation_get_catalog` lists a type for it.
Use only the types the catalog lists, and call `automation_get_step_schema` for each one: the
rules below add to its fields.

## Paths

- Each step has `next`: the following step's `id`, or `null` to end its path.
- A step follows at most one other step, so paths never join again; every path ends with a
  step whose `next` is `null`.
- A branching step (a split, an if/else, a wait for an event) names the first step of each
  path inside its own object, and its own `next` is `null`.
- A jump back to an earlier step is the only loop.
- If the user asks for a split or a condition that the catalog doesn't list ("if they
  opened, else...", "wait until they buy"), say it isn't supported here and offer the rest,
  with that part added in the Brevo editor.

In the plan, describe each path in plain words ("Path A, 50%: wait 1 day, send 'Offer A'").

## Percentage split (`percentage_split`)

Divides contacts at random between 2 or more paths, for example an A/B test:

```json
{"id": "split", "type": "percentage_split",
 "percentage_split": {"variants": [{"percentage": 50, "next": "a"}, {"percentage": 50, "next": "b"}]},
 "next": null}
```

- Each `percentage` is above 0 with at most one decimal; together they add up to 100. Ask
  the user for the split if they didn't give it.
- A variant's `next` is the first step of its path, or `null` to end that path at the split.
- The most variants the account allows is the catalog's `max_branches` on
  `percentage_split` (10 on Enterprise and Pro plans, more where unlimited branches are
  enabled, 2 otherwise); more are refused with `restricted_by_plan`. Read it from
  `automation_get_catalog`; never assume 10. If `max_branches` is absent, don't guess: 2
  always works; for more, validate answers `restricted_by_plan` with the limit, or 503 if the
  plan can't be read (try again later).
- Reads back as `split.variants`: `[{"variant": "A", "percentage", "next"}, ...]`; with
  `format: request`, as `percentage_split.variants`.

## If/else (`conditional_split`)

Sends each contact down the first branch whose filter it matches; the last branch, the else
branch, takes everyone else:

```json
{"id": "check", "type": "conditional_split", "conditional_split": {"branches": [
  {"name": "Opened", "filter": {"or": [...]}, "next": "thanks"},
  {"name": "Others", "else": true, "next": "reminder"}]}, "next": null}
```

- Every branch but the else one takes a filter from `automation_generate_filter` with
  touchpoint `conditional_split` (see the `filters` reference); the else branch has none.
  Branches are tried in order, so put the narrowest first.
- The most branches (the else included) is the catalog's `max_branches` on
  `conditional_split`, as for a percentage split; more are refused with
  `restricted_by_plan`. Never assume 10.
- Name each branch as the user would ("Opened", "Others"), and describe each filter by its
  words in the plan. It reads back in the same shape, with the filters as stored.

## Wait for an event (`wait_until_event`)

Holds each contact until they do an event, at most `timeout`, then sends them down one of two
paths: `on_event.next` when the event happened, `on_timeout.next` when it didn't in time.

- `source` and `event_name` name the event, as the step schema describes them (a custom
  event: one of the catalog's `event_names`); `timeout` is ISO 8601, such as `P3D`.
  `source` is the catalog category the event is listed under (such as `conversations`,
  `meetings`, `phone` or `deals`), matched without regard to case.
- To wait for one kind of event only ("an order above 100 EUR"), add a filter from
  `automation_generate_filter` with touchpoint `wait_until_event` and the same `source` and
  `event_name` (see the `filters` reference).
- "Remind them if they don't buy within 3 days": `on_timeout.next` is the reminder,
  `on_event.next` is `null` (or a thank-you).

## Exit and restart conditions

Top-level `exit_conditions` (a contact leaves the automation when one happens) and
`restart_conditions` (a contact starts it again from the first step; needs `reentry`
allowed). Each item is `{"type": "<trigger type>", ...}` with that trigger's keys: call
`automation_get_step_schema` with `exit_condition` or `restart_condition` for the types and
keys (lists, a segment or a contact filter on a schedule, an anniversary, or an event).

- "Stop when they buy": `"exit_conditions": [{"type": "order_created"}]`. "Stop when they
  unsubscribe": `email_unsubscribed`. Lists and segments come from their lookups, a custom
  event from the catalog's `event_names`.
- An event condition takes an optional filter on the event's properties (touchpoint
  `exit_restart_event`); `contact_match_custom_filter` takes a contact filter (touchpoint
  `exit_restart_contact`). See the `filters` reference.
- In the plan, list each exit and restart in plain words.
- They read back with an integer `id`. In an edit, a list you send replaces the stored one
  (send the conditions you keep with their `id`; an empty list removes them all, warning
  `conditions_removed`); a list you leave out stays as stored. When `format: request` lists
  them under `preserved`, leave both lists out: the edit keeps them, and they can be changed
  only in the Brevo editor.

## Jump back (`go_to_step`)

- `step` is the id or label of the step to jump to: another step of this automation, not
  itself and not another `go_to_step`. It ends its path: its own `next` is `null`.
- Put a `time_delay` inside the loop. Brevo sends a contact through the same `go_to_step` at
  most 5 times, then the contact leaves; a loop with no delay runs back to back and warns
  `loop_without_delay`: offer to add a delay.
- To go back inside this automation, use it, never `start_another_workflow`.
- Reads back with `next: null` and `go_to_step.step`, the id of the step it jumps to.

## Start another automation (`start_another_workflow`)

- `workflow_id` comes from `automation_list_workflows`, never this automation itself;
  optional `step_id` is a step id of that automation as `automation_get_workflow` returns it
  (left out: its first step).
- The target must be active when contacts reach the step, and a `step_id` complete,
  otherwise they skip it. A paused or inactive target, or an incomplete `step_id`, warns
  `destination_inactive`: tell the user contacts skip this step until the target is active
  (or the step is completed in the editor).
- `workflow_not_found` or `workflow_step_not_found`: the target isn't in the account. Look it
  up again with `automation_list_workflows` (and `automation_get_workflow` for the step);
  never guess an ID.
- Reads back with `workflow_id`, `step_id`, and the target's `workflow_name` and `step_name`.
