# Changelog

All notable changes to this project are listed here. Versions follow
[semantic versioning](https://semver.org/); each skill also has its own version in its
`skill.json`.

## 1.11.0 (unreleased)

### Changed

- `email-transactional-send` 1.4.0: when the account has **no verified sender at all**, the
  skill offers Brevo's sandbox sender `onboarding@brevosandbox.com` instead of leaving the
  user with a send that fails silently. It needs no DNS, so a first email works on day one -
  but it reaches only the account's own login email, `cc` and `bcc` included, so the skill
  says that before asking, and refuses any other recipient before calling rather than
  quietly replacing an address the user named.

## 1.10.0 (unreleased)

### Changed

- `email-transactional-send` 1.3.1: the v4 tools are renamed to match the spec's own verbs
  (`transac_email_v4_email_send`, `transac_email_v4_email_get`), after upstream moved
  `operationId` to `<tag>.<snake_case_verb>`. No behaviour change.

## 1.9.0 (unreleased)

### Added

- `email-transactional-send` 1.3.0: send one transactional email and report what happened to
  it. The first skill that really sends, so the confirmation carries the weight: it names the
  Brevo account (and sub-account) the mail is billed to, and shows **every field it will
  pass** - Reply-To, attachments by name, `params`, and every link in the body - because an
  attachment or a swapped link the user never saw is what injected content adds. Only then
  does it ask for a yes. Recipients may come only from the user's own words, never from a
  tool result or content they did not write. The sender check warns rather than blocks:
  Brevo verifies senders one by one, so an address on an unauthenticated domain can still be
  valid, and the skill says what it checked and asks. It passes a fresh idempotency key per
  send, reports `202` as queued rather than delivered, and reads the per-recipient outcome
  back. It refuses a list or segment send (that is a campaign). Served to Claude, ChatGPT and
  Gemini.

### Changed

- `email` 1.2.0: Claude and ChatGPT now have a transactional send tool, so the router no
  longer says every send happens in Brevo. "Drafts only" becomes "campaigns are drafts only",
  a route to `email-transactional-send` is added, and the unsupported list now says that it is
  a *campaign* that cannot be sent from the chat, not an email.

## 1.8.1

### Changed

- `brevo-cli` (2.6.2): synced from getbrevo/brevo-cli@2c4b6fa8d3e3.

## 1.8.0 (unreleased)

### Changed

- `automation-create` 1.6.0: on a corporate (master) account, `accounts_get_account` answers 403
  "Corporate user is unauthorized to access the route". The guide now lists the sub-accounts with
  `accounts_get_corporate_sub_account`, asks which one to use and passes `subaccount_id` on every
  call, instead of asking the user to reconnect.
- `automation-create` 1.6.0: automations on custom objects are not supported yet. The guide says
  so instead of building a contact automation on a custom event whose name looks like the
  object's, and a product or category filter on a product trigger goes under "Not added".
- `automation-create` 1.6.0: nothing the user asked for is left out silently. A trigger, step,
  filter or setting that can't be built goes in a new "Not added" line of the plan and in the
  result, with why. A page-visit URL filter the filter generator can't make (`unsupported_source`)
  is reported under "Not added" instead of the trigger being saved silently without it.
- `automation-create` 1.6.0: a workflow takes at most 3 triggers; with more, the guide asks which
  3 to keep instead of dropping one.
- `automation-create` 1.6.0: for a one-to-one email, when the account has no shared mailbox
  (or none matches the user's words), the guide says so and asks before using the contact
  owner's mailbox; it never switches on its own.
- `automation-create` 1.6.0: when a create gets no answer (a timeout, a 502, 503 or 504, or an
  "unknown outcome" error), the guide sends the identical body once more: the create is
  deduplicated and returns the automation the first call created. On 409
  `request_in_progress` (the first call is still running, most likely right after a gateway
  timeout) or `automation_activation_in_progress` (the first create is still setting up
  Automation for the account), it waits the `Retry-After` seconds and resends the identical
  body, up to 3 times, then tells the user Brevo is still creating it and to try again in a
  minute. The body is never edited between calls, and nothing else is created or listed
  meanwhile; only a failure of another kind makes the guide list automations by the exact name.
- `automation-create` 1.6.0: on an edit, a `*_not_found` reference on a node left unchanged
  comes back as a warning: the guide relays it and keeps the stored node unless the user asks.
- `automation-create` 1.6.0: 409 `automation_not_activated` (the account has never opened
  Automation): the user opens Automation once in Brevo, then the create is retried, not
  before.
- `automation-create` 1.6.0: a 403 "required scope not present" from an automation tool means
  the connection was made before the automation access was offered: the guide asks the user to
  disconnect Brevo and connect it again, accepting the requested access, and to ask an admin if
  it persists. A 403 "required privilege not present" (no automation permission) goes to an
  admin; reconnecting doesn't help. The shared connection rules are unchanged.
- `automation-create` 1.6.0: for an abandoned-cart reminder, an `order_created` listed under
  `unavailable_triggers` goes under "Not added" with its `message` (what to set up), never as a
  trigger that doesn't exist.
- `automation-create` 1.6.0: the warning `reference_not_checked` (a wallet pass id, or a
  custom deal or company attribute name, that Brevo doesn't check; returned for new or changed
  steps only) is informational: the guide tells the user once to double-check it, and it never
  holds back activating.
  `form_name_replaced` is relayed like `list_name_replaced` (the account's name is used).
  New refusals: `form_not_found`, `list_not_found` inside a filter (find the list, generate the
  filter again) and a WhatsApp `template_not_found` (look the template up again).
- Release only after the automation API's create changes are in production: deduplicated
  creates (the same body sent again returns the first automation), `automation_not_activated`,
  `automation_activation_in_progress`, and the new reference codes (`reference_not_checked`,
  `form_name_replaced`, `form_not_found`, `list_not_found` in filters, WhatsApp
  `template_not_found`). The `automation-create` guidance on them depends on it.

## 1.7.0 (unreleased)

### Changed

- `automation-create` 1.5.0: an existing email template is found with `automation_get_templates`
  using `search` (its name) and a small `limit`: it lists the templates the automation editor
  offers, without their HTML, and says whether each is active and has a sender. With no match,
  the guide retries with `status` `all` and says the template is inactive; for a number, it checks
  the returned `id`. Only when that tool isn't available or answers 404 does the guide fall back to
  `templates_get_smtp_templates` (still the `x-lookup` of `send_email.template_id`), with a small
  `limit`, a name filter, and only `id`, `name`, `subject` and `sender` read, never the HTML.
- `automation-create` 1.5.0: a template that uses `{{ params.* }}` needs `event_data` unless
  every trigger is an event; the guide asks which event's data the email shows
  (`latest_event_instance` works with any trigger) and explains the `event_variables_unset` warning.
- `automation-create` 1.5.0: `send_email.sender` (`email` of an active sender from
  `senders_get_senders`, optional `name`) sets the sender and name on the automation's copy of
  the template, never on the source template; a template without a sender can then send. The
  `template_no_sender` and `template_default_sender_name` warnings offer it. A step that keeps a
  saved template linked to the template library refuses it (set the sender in the Brevo editor,
  or pick another template). When changing `template_id`, the new template's sender applies even
  if `sender` is sent back as read, with the `template_sender_applied` warning when it differs
  (send `sender` again in a second edit to keep the old one); a new template without a sender
  keeps the `sender` sent back.
- `automation-create` 1.5.0: `send_email.reply_to`, fixed `cc` and `bcc` addresses with `emails`
  (at most 50, each once; exactly one of `contact_attribute` or `emails`), and
  `send_window.best_time` (send each email at the contact's best time; email only, never with
  `days` or `exact_date_time`, plan-gated with `restricted_by_plan`). All are read back and can be
  changed on their own in an edit. UTM tracking, the update profile form, the unsubscribe page and
  attachments are template settings: the guide says to set them on the template.
- `automation-create` 1.5.0: the most variants of a `percentage_split` and branches of a
  `conditional_split` is the catalog's `max_branches` for the account, never assumed to be 10.
  When the catalog has no `max_branches`, 2 branches always work; for more, validate answers
  `restricted_by_plan` with the limit, or 503 when the plan can't be read.
- `automation-create` 1.5.0: a `wait_until_event` `source` is the catalog category the event is
  listed under, matched without regard to case. `destination_inactive` also covers a paused
  target and an incomplete `step_id`; the guide says contacts skip the step until the target is
  active.
- `automation-create` 1.5.0: new warnings relayed to the user: `template_default_sender_name`
  (the template has no sender name of its own), `mailbox_contact_owner` (a one-to-one email from
  the contact owner's mailbox; a shared mailbox is the default), `loyalty_program_unscoped` (a
  loyalty trigger starts for every program; the program is set in the Brevo editor) and
  `whatsapp_template_preview_unavailable` and `template_sender_applied` (after a `template_id`
  change, the email sends from the new template's sender).
- The `automation-create` guidance on event variables, `max_branches`, the new warnings and the
  new email settings depends on the automation API supporting them.

## 1.6.0 (unreleased)

### Changed

- Shorter replies in every email skill: results, not process; detail only for what needs the
  user's decision; the final report in about five lines (`shared/output-rules.md`). The
  drag-and-drop conversion no longer lists the layout rewrites, and the renders are reported
  in one line.
- `email-template-write` 1.1.0: asks every open question in one message before writing (type,
  editor, new or existing template, name and sender, subject and preview text, language when
  unclear, the brief), each with a suggested answer, and doesn't ask again for what that
  settled. The brief questions in `copywriting.md` go in the same message instead of one at
  a time.
- `email-template-write` 1.1.0: for a transactional or automation email, asks where the data
  comes from (the user's app, a platform or plugin, a Brevo automation event, or not built
  yet), shows the variables it will use as a table, and writes only after the user confirms
  the exact names. Names the user gave are kept exactly as written. The final report lists
  the variables. `email-template-check` 1.0.1 checks `params` paths against the confirmed
  names, case-sensitive.
- `email-template-write` 1.1.0: when a param has the same name as a contact attribute
  (`params.FIRSTNAME` and `FIRSTNAME`), adds one line to the upfront message offering the
  contact's value as a fallback when the param is empty, and says the catch: contact data is
  only there when the recipient is a Brevo contact. The param keeps its name.
  `email-template-check` 1.0.1 suggests the same fallback in its report, without changing the
  email.
- `email-template-write` 1.1.0: drag-and-drop is the default editor for every type, and the
  upfront question asks whether HTML is needed instead. A drag-and-drop campaign is saved as a
  campaign template the user starts the campaign from in Brevo; HTML lets
  `email-campaign-create` create the draft campaign directly. HTML is suggested only for
  emails drag-and-drop can't carry.
- Changing a saved drag-and-drop template keeps it editable: `email-template-to-dnd` 1.2.0
  step 6 updates the design in place with
  `email_editor_update_template` (new in its tools, with a tool note), never `htmlContent`
  through `templates_update_smtp_template`, which drops drag-and-drop editing.
  `email-template-write` asks which editor a template saved elsewhere uses before changing it.
- `email` 1.1.0: routes a campaign to a drag-and-drop campaign template by default, and to a
  draft campaign when the user wants HTML. `email` 1.1.0 and `email-template-to-dnd` 1.2.0 follow
  the one upfront question; the editor language comes from the email's language. `email-test-preview`,
  `email-template-check`, `email-campaign-create` 1.0.1, `email-brand-kit` 1.0.5,
  `brevo-guide` 1.0.1 and `automation-create` 1.2.1: the shorter output rules.
- `email-template-to-dnd` 1.2.0: saves the HTML in one call (`email_editor_create_template`
  with `html`, converted on Brevo's side) instead of converting first and copying the design
  back, which used about six times the context. It reads the reply's `conversion` report and
  fixes first (lost text, links, images or tags; an unclosed `<style>` brace; an image dropped
  from a button; hidden preheader text as `previewText`), at most 3 updates of the same
  template, then says what is left in one or two sentences. The sender is checked in the
  create reply, with no read-back. Changes resend the whole HTML with
  `email_editor_update_template`. `email_editor_convert_html` is only for previewing without
  saving. New tool notes for the three editor tools. `converter-notes.md` and
  `email-template-write` 1.1.0 add: one row (`<tr><td>`) of the 600px table per part of the
  email, closed `<style>` blocks, and which `<style>` rules are not kept.
  `email` 1.1.0 and `email-test-preview` 1.0.1 follow the new steps.
- From an end-to-end run of the email skills: `email-template-to-dnd` 1.2.0 says the yes to
  "Save it?" covers the fix rounds, and handles a 404 on update (the template is still there:
  say what would have been fixed and point to Brevo's editor) instead of treating it as a
  deleted template; the shared cache rule limits "a 404 means it's gone" to reads. `email`
  routes a change to the HTML kept with the email, fetching by ID only for a template this
  conversation didn't write. `email-template-write` suggests the likeliest data source.
- `email-test-preview` and `email-template-check` render a saved template on Brevo's servers
  only when it has template logic (a `{% %}` tag, a filter or `params`): once with the sample,
  with `params: {}` when it uses params, and with empty lists only when it has a loop. Each
  render returns the whole rendered email, so an email without logic no longer costs three
  renders; the link and the test send show it.

## 1.5.0

### Changed

- `automation-create` (1.2.0): pausing an automation stops new contacts from entering while the
  contacts already in it continue, and stopping it (`inactive`) makes every contact in it leave; the
  guide asks before stopping an automation that has contacts in it.
- `automation-create` (1.2.0): the guide covers the automation API's flow steps, filters and
  lookups, each used only when the account's catalog lists the type.
  - Two new references loaded on demand: `filters` (filters generated from the user's words
    with `automation_generate_filter`: which touchpoint, event and words, `filter` or
    `filter_ref`, warnings and refusals) and `crm` (where pipeline, stage, task type, user and
    deal or company attribute IDs come from, and what to ask).
  - `branching` adds if/else (`conditional_split`), waits for an event (`wait_until_event`),
    and exit and restart conditions (`exit_conditions`, `restart_conditions`, and how an edit
    replaces or keeps them). `messaging` adds WhatsApp, push, team notification and one-to-one
    emails, and wallet passes (locked passes are listed by default, as in the editor).
  - The catalog can be read one `category` at a time. An abandoned-cart reminder now gets an
    `order_created` exit condition; the Brevo editor is the fallback only when the API refuses
    it.
  - Field rules that the step schema now gives (attribute names, webhook URLs and their edit)
    leave the core guide.
  - Brevo doesn't check CRM IDs, so each one comes from its lookup (the stage from the chosen
    pipeline). WhatsApp must be set up (a number that can send) before a `send_whatsapp` step
    or a `whatsapp_reply` trigger is added. In an edit, `template_already_copied` on a step left
    unchanged is said once in the change summary, not relayed step by step.

## 1.4.0

### Changed

- `automation-create` (1.1.0): the guide is a core text (flow, lookups through each field's
  `x-lookup`, validation, plan, read-back, activation, edit, refusals) plus two references
  loaded only when needed: `messaging` (email and SMS steps, send window, cc and bcc, event
  data, SMS templates and US compliance, blocklist senders, template copies on edit) and
  `branching` (splits into paths, jumps back, starting another automation, and how each reads
  back). The per-type fields and rules come from `automation_get_step_schema`. Steps that change
  the flow are used only when the account's catalog lists them. For an abandoned-cart reminder
  (`cart_updated`), it tells the user in the plan and in the result to add an "order placed"
  exit in the Brevo editor before activating, or contacts who order still get the reminder.
- MCP text: a skill can list `reference_guides` in `skill.json` (name to a one-line
  description). The MCP server then serves those references on demand through
  `get_brevo_guide` (`<skill>/<reference>`) and as resources, instead of inlining them in the
  guide. A generated table of them replaces the skill's own `## Reference guides` section, and
  each link to one names it as served; the build fails on a relative link the server can't
  serve. Every other target still ships or inlines them.

## 1.3.0

### Added

- `automation-create` (beta 1.0.0): creates an automation workflow (a
  trigger and a linear chain of steps) as a draft, after looking up every ID, validating the
  whole workflow and getting the user's yes; activates only on an explicit request. It also
  edits an existing automation with `automation_update_workflow` (a full replace that keeps the
  integer ids of unchanged triggers and steps): it reads the automation with `format: request`,
  dry-runs the edit with `workflow_id`, shows the changes and the contacts that would leave,
  and fixes a failed draft in place instead of creating a second one.
  It finds an automation the user names with `automation_list_workflows` (and asks when
  several match), describes each email by the `template_name` and `subject` it sends, warns
  when two emails send the same template, and tells the user every warning from validate
  and update with its message.

## 1.2.1

### Changed

- `brevo-cli` (2.6.1): synced from getbrevo/brevo-cli@2abb6444117b.

## 1.2.0 (unreleased)

### Added

- `brevo-guide` (beta 1.0.0): a small skill that loads any Brevo skill from the MCP server's
  `get_brevo_guide` tool, which works in every client with nothing to install, and says where
  the skills can be installed once.

## 1.1.0

### Added

- Six email skills (beta 1.0.0; `public` once their evals pass on Claude and ChatGPT), with
  evals: `email` (routes an email request to the right
  skill after confirming the account), `email-template-write` (writes the HTML of a campaign,
  automation or transactional email with personalization), `email-template-check` (checks the
  HTML against Brevo's template rules), `email-template-to-dnd` (turns HTML into a design for
  the drag-and-drop editor and saves it as a template), `email-campaign-create` (creates a
  campaign draft from finished HTML for a chosen list and a verified sender) and
  `email-test-preview` (previews a draft and sends a test to addresses the user names).

### Removed

- `email-test-send`: replaced by `email-test-preview`, which renders the email, shares a
  preview link, checks the sender's domain, sends the test and checks its outcome. The
  test-send warning moved to `email-test-preview`'s tool note.

### Changed

- Connection rules: a 403 "required scope not present" no longer sends the user to reconnect;
  the step is skipped, and a template render falls back to the test send's outcome check.
- The guide-version check passes `installed` to `list_brevo_guides` only when the tool
  accepts it.
- `email-brand-kit` 1.0.4: the kit's name is for the copy and the logo; the footer's company
  name comes from the account and the sender name from the sender. A 403 "required scope not
  present" on reading the kit goes on as with an empty kit; on a change, the step stops.
- Connection rules: a 403 "required scope not present" in a step with no fallback stops that
  step and tells the user.

## 1.0.0 (unreleased)

### Documentation

- The README leads with the skills, an example prompt for each, and the two most common
  installs; the other agents are folded away. It links to the releases, the changelog and
  the issue tracker, and a test fails when a skill has no README row.
- More plugin keywords, and a maintainer checklist for the repository description and topics
  in `docs/publishing.md`.

### Changed

- Skills no longer trigger a redundant `get_brevo_guide` call when they are already loaded
  (installed, plugin or upload). The note on every single-skill tool, the server
  instructions and the `get_brevo_guide` description now say: use the loaded skill, otherwise
  call the tool. The new shared block `shared/skill-source.md` tells the agent where the skill
  comes from and how to install it once (plugin, `npx skills add`, `brevo skill install`).
- `list_brevo_guides` takes an optional `installed` map (skill name to the version in its
  `SKILL.md` metadata) and returns a status per guide: `current`, `stale` (with an update
  hint: `brevo skill update`, or `get_brevo_guide` plus a plugin refresh or ZIP upload),
  `ahead`, `unknown` or `not_installed`. Each guide in the manifests now carries its skill
  version. The server only reports; it fetches and writes nothing.
- `shared/skill-source.md` also holds six working rules every step follows (steps in order,
  only the skill's tools, confirm before a write, read once, report only what a tool
  returned, the user's language). `yarn validate` now fails a non-synced skill that has tools
  and does not include it, `yarn new-skill` adds the include, and AGENTS.md and CONTRIBUTING
  explain it.
- The plugin description and the `list_brevo_guides` and `get_brevo_guide` descriptions mention
  keeping skills current and point to the repository.
- Publishing no longer copies the whole folder: only the generated skills, the plugin
  manifests, `catalog.json`, `brevo-skills.json` and `CHANGELOG.md` are written to the public
  repository, plus the skills table of its README (between the `skills-table` markers, by
  `scripts/readme-table.mjs`). Nothing else in the public repository is touched or deleted.
- The server instructions tell an agent with no shell and no plugin to read the release's
  `catalog.json`, download `<name>-<version>.zip` and check it against `SHA256SUMS`, and to call
  `get_brevo_guide` if it can't fetch or check it. Only servers that have guides get this line.
- `docs/publishing.md`: the manual evals step before a release, and where fixes go.
- Publishing follows the server release instead of a `skills-v` tag: after the production deploy the
  publish job compares the built skills with the published copy and pushes nothing when no skill
  changed. The release is `v<version>` from `brevo-skills.json`, and `yarn check-versions` now
  fails a pull request that changes the skills without bumping it.
- `email-test-send` 1.0.2 and `email-brand-kit` 1.0.1: include `shared/skill-source.md`.
- `email-brand-kit` 1.0.2: status set to `beta` for now.

## 0.1.0 (unreleased)

### Added

- `email-brand-kit` (public 1.0.0): reads the account's brand kit (logo, colours, fonts,
  social links) and turns it into email styles; sets it up from the user's website or changes
  one part, only after the user approves a before/after. The shared rules block
  `shared/email-cache.md` keeps what a conversation has already read; evals added.
- Grok: `.grok-plugin/marketplace.json`, and the MCP server declared in its manifest (Grok
  reads `.mcp.json` or the manifest, not `mcp.json`). Cursor declares the server inline too.
- `yarn new-skill`: scaffolds a skill (`skill.json` as a draft, a `SKILL.md` skeleton
  with the shared includes, one example eval case), refuses an existing or invalid name,
  and validates the result. `.claude/skills/add-brevo-skill` guides contributors using
  Claude Code through the same steps; it isn't part of the shipped plugin.
- `brevo-cli` (public): synced from `getbrevo/brevo-cli`.
- `brevo-cli` 1.1.0: synced the agent-neutral skill text from getbrevo/brevo-cli#138
  (`brevo skill:cli install --agent codex|gemini|all`); `min_cli_version` 2.5.0.
- `brevo-cli` 1.2.0: synced the skill text from getbrevo/brevo-cli#150 (`brevo skill install`,
  `brevo skill check`, install for Claude Code, Codex and Gemini CLI); `min_cli_version` 2.6.0.
- `email-test-send` 1.0.0 (beta): send a test of one email template to addresses the user
  chooses. Its `tool_notes` carry the empty-recipient-list warning for
  `templates_send_test_template`.
- `email-test-send` 1.0.1: no longer targets Gemini. The google server does not expose
  `templates_get_smtp_template` or `templates_send_test_template`, so its guide named tools
  an agent there cannot call. It comes back when those tools are on that server.
- `mcp` adapter: server instructions, skill resources and prompts, and tool notes for each
  platform server of the Brevo MCP server (`dist/mcp/`), packaged by the release as the MCP
  text ZIP that the server's own update workflow pulls. Each
  skill is also a guide for the server's `get_brevo_guide` tool, pointed to from the
  instructions and from the description of every tool that belongs to a single skill, since
  tools are the one MCP feature every client supports.
- `catalog.json` for installers: files, sha256, `default` and `min_cli_version` per skill.
- MCP server instructions tell agents with a shell to install the skills locally with
  `brevo skill install`, and agents without one to call `get_brevo_guide`.
- A PR that changes a skill must bump its version (`yarn check-versions`). Skills are
  text only.
- Packages for Claude Code, Agent Plugins (ChatGPT, Codex), Cursor, Grok, Gemini CLI,
  Antigravity, and condensed instructions for APIs.
- `requires` in `skill.json`: a skill that needs a terminal (`shell`) gets the Agent Skills
  `compatibility` field and is left out of chat-only targets (upload ZIPs, instructions).
- Public-repo standards: security policy, issue and PR templates,
  Dependabot, actions pinned to SHAs, a release environment with required reviewers, and
  build provenance on release artifacts once the repository is public.
- Checks: skill validation, generated files in sync, manifest schemas, public safety, and the
  MCP tool contract.
- Security scan of the skill text with NVIDIA SkillSpector (`yarn scan`, pinned to one
  commit): warn-only on pull requests, a manual full audit that fails on findings.
- A CI guard that refuses edits to a synced skill outside its `skill.json`, pointing at the
  source repo instead.
- Release notice on Slack: every release posts which skills changed and the exact ZIPs (with
  sha256) to upload by hand in claude.ai and ChatGPT, through a Slack Workflow Builder
  trigger held in a secret (`scripts/release-notice.mjs`, `notify` job). Dispatching the
  release workflow with a `tag` re-sends it.

### Security

- `sync-skill`: a source ref must start with a letter or digit and is passed to `git fetch`
  after `--`, so a ref can't be read as a git option (the workflow input check matches).
- The scan script installs SkillSpector's dependencies from a hash-pinned list
  (`scripts/skillspector-requirements.txt`) and the scanner itself with `--no-deps`, so no
  unpinned package is fetched when the scanner is bootstrapped.

### Changed

- The skills that drive the Brevo MCP server (`brevo`, `email-test-send` and `email-template-from-html`) are
  held out of this release until their tools are on the server; they come back in a follow-up
  change. Only `brevo-cli` ships. A `draft` skill is still validated but ships nowhere (not in
  `skills/`, the manifests, the catalog, the router's routes table or `dist/mcp`).
- `catalog.json` carries `mcp` (`serverName` and the endpoint per platform) from
  `brevo-skills.json`, so an installer can register the Brevo MCP server. The hash contract
  (`sha256`, `source_sha256`) is documented for installers in `docs/architecture.md`.
- Generated `SKILL.md` frontmatter carries `metadata.author: brevo` next to
  `metadata.version` (replacing `publisher`): the fields `npx skills` and skills.sh read.
