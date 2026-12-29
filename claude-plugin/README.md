# Brevo plugin for Claude

Skills for working with your Brevo account from Claude: writing, checking and testing emails,
creating campaign drafts, sending transactional email, and building automations. The plugin
connects Claude to the Brevo MCP server at `https://mcp.brevo.com/v1/anthropic/mcp`.

## Set up

Install the plugin, then sign in to Brevo when Claude asks you to connect. You need a Brevo
account.

## Skills

- `automation-create`: Create a Brevo automation workflow (triggers and steps) as a draft, validated before it is saved, and edit an existing one.
- `brevo-guide`: Find and load Brevo skills on any agent: from the Brevo MCP server's guides, or install them once.
- `email`: Route an email request to the right email skill, after confirming the account.
- `email-brand-kit`: Read the account's brand kit (logo, colours, fonts, social links) as email styles, and set it up or change it after the user approves.
- `email-campaign-create`: Create a Brevo email campaign as a draft from finished HTML, for a chosen list and a verified sender.
- `email-template-check`: Check email HTML against Brevo's template rules and fix what fails, before it is saved or sent.
- `email-template-to-dnd`: Turn email HTML into a design that opens in Brevo's drag-and-drop editor, and save it as a template.
- `email-template-write`: Write the HTML of a Brevo email (campaign, automation or transactional) with personalization.
- `email-test-preview`: Preview a draft email and send a test of it to addresses the user names.
- `email-transactional-send`: Send one transactional email through the API and check what happened to it.

## Privacy

See the [Brevo Privacy Policy](https://www.brevo.com/legal/privacypolicy/).

## License

Licensed under [MIT](LICENSE).
