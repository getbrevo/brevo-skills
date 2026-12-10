# CRM steps: deals, tasks, companies and users

Load it when the workflow creates or changes a deal, a task or a company, or assigns a user
(steps the catalog lists under `deals` or `contacts`). Most need the sales CRM on the
account's plan (`restricted_by_plan` otherwise). The step schema gives each field; this guide
says where each ID comes from and what to ask.

## Where the IDs come from

| Field | From |
|---|---|
| `pipeline`, `stage` | `pipelines_get_crm_pipeline_details_all`: the pipeline's id and the id of one of its own stages, matched on the names the user gives |
| `task_type` | `tasks_get_crm_tasktypes`: the `id` of the type the user names (Call, Email, Meeting...) |
| A user (`assign_to_id`, `assign_to_ids`, a user attribute's value) | `users_get_invited_users_list`: the `id` of a user whose `status` is active, matched on the name or email the user gives; never a pending invitation |
| A deal attribute (`attribute`, `type`) | `attributes_get_crm_attributes_deals`: its `internalName` and `attributeTypeName` |
| A company attribute | `attributes_get_crm_attributes_companies`: the same |
| A single-select value | One of that attribute's `attributeOptions`, as the step schema says |
| The `deal_stage` attribute | A stage id of the `pipeline` sent with it |

If several match, ask; if none does, say so. Never type an ID from the user's words.

Brevo doesn't check these IDs: a wrong pipeline, stage, task type, user or attribute is saved
without an error. Take each one from its lookup in this conversation, and the stage from the
chosen pipeline's own stages. A custom deal or company attribute name gets the warning
`reference_not_checked` when its step is new or changed: it is informational. Tell the user
once to double-check the attribute in Brevo; it never blocks activating. Built-in attributes
don't get it (deals: `deal_stage`, `deal_name`, `deal_owner`, `amount`, `close_date`;
companies: `name`, `owner`, `domain`, `phone_number`, `revenue`).

## Ask, don't assume

- Which pipeline and stage, who owns the deal or the task, and the task's type, name and due
  time, when the user didn't say. Left out, an owner or assignee is the editor's default.
- Which deals of the contact an attribute change applies to (`deal_selection`): the deal of a
  deal trigger is only there when a deal event started the automation.
- Multiple-choice attributes can't be set here: say so, and offer the Brevo editor.
- Assigning several users shares the contacts between them in turn: say so.

## In the plan and the read-back

Name the pipeline, stage, task type, users and attributes by their names from the lookups,
not by ID. `automation_get_workflow` returns the IDs: match them with the same lookups.
