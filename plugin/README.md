# Outreach Engine plugin

Outreach Engine helps sellers at sponsorship agencies, properties and brands run outreach that is pre-checked and on-brand. A seller names a prospect; the assistant checks whether a teammate already owns that contact, pulls the organization's approved proof points and house voice, drafts the sequence, checks every draft against the house copy rules, plans the steps with due dates, and suggests who to contact next.

It never sends email or messages. Sellers review and send everything themselves.

## What's in this plugin

- **Skill `new-campaign`**: start or continue a campaign, one offering aimed at one account, with its thesis, people and checked copy for every touch.
- **Skill `outreach-sequence`**: the step-by-step workflow for one contact.
- **Connector `outreach-engine`**: a remote MCP server at the URL in `.mcp.json` (Claude) and `mcp.json` (ChatGPT and Codex). Nothing runs on your machine.

## What it sends, fetches and stores

- The assistant sends tool arguments to the Outreach Engine server: a contact's email or name and company, draft text to check, an offering name, and sequence details. Drafts and reply text are checked and not stored; for replies only a classification is kept.
- The server reads your organization's own data (proof points, copy rules, contacts, sequences) and, for contact search and enrichment, calls the organization's contact data provider.
- It never connects to HubSpot, Gmail or your calendar. If you use those, they stay on your own connectors in your assistant.

## Install

In Claude Code, from the repository that holds this plugin's marketplace (replace `Signet-Partnerships/outreach-engine-plugin`):

```
/plugin install outreach-engine --marketplace Signet-Partnerships/outreach-engine-plugin
```

In Claude for Teams or Enterprise, an Owner adds the repository under Organization settings > Plugins & skills. In ChatGPT, a workspace admin imports it under Admin > Plugins > Add > Import marketplace.

## Requirements and sign-in

You need an Outreach Engine account set up by your organization's admin. When the assistant first uses the connector it asks you to sign in; the connection then acts as you, so ownership checks know who is reaching out.

## Links

Documentation, support, privacy policy and terms: see `homepage`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` in `.claude-plugin/plugin.json`.
