# Slipway CMS MCP server

[![mcptry](https://mcptry.com/badge/site.slipway/cms)](https://mcptry.com/servers/site.slipway/cms)
[![Slipway CMS MCP connector](https://glama.ai/mcp/connectors/site.slipway/cms/badges/score.svg)](https://glama.ai/mcp/connectors/site.slipway/cms)

Slipway is a CMS built for AI agents. Connect your agent to one MCP endpoint and it can build a whole website: pages, layouts, components, theme, collections, texts, forms and redirects. Its edits are saved as drafts you can review. The site goes live as static files on a CDN when you say so.

- Website: https://www.slipway.site
- Docs: https://www.slipway.site/docs
- Endpoint: `https://app.slipway.site/mcp` (streamable HTTP, OAuth 2.1 with dynamic client registration)
- MCP Registry: `site.slipway/cms`
- Config generator for your client: https://www.slipway.site/mcp-config-generator

## Connect

### Claude Code

    claude mcp add --transport http slipway https://app.slipway.site/mcp

### Codex

    codex mcp add slipway --url https://app.slipway.site/mcp
    codex mcp login slipway

### Cursor (`~/.cursor/mcp.json`)

    { "mcpServers": { "slipway": { "url": "https://app.slipway.site/mcp" } } }

### Claude.ai, ChatGPT, Grok, Le Chat and others

Add a custom connector with the endpoint above and sign in. Step-by-step guides: https://www.slipway.site/docs

## Tools

| Group | Tools |
|---|---|
| Find its way around | list-teams, list-sites, get-design-brief, explore, read |
| Create a site | list-starters, create-site |
| Build | save-page, save-partial, save-theme, save-style-preset, save-collection, save-entry, prepare-import, save-translations, save-site-variable, save-form, save-redirect, save-asset, search-stock-photos, delete-entity |
| Check and show | preview, present-variants, check-site, review-changes, content-history, restore-version |
| Publish and go back | publish-site, schedule-publish, deployment-status, list-published-versions, restore-published-version, unpublish-site, delete-site |
| Settings, domains, languages | update-site, save-domain, verify-domain, remove-domain, save-language, remove-language |
| Clients, forms, people | share-draft, list-feedback, list-submissions, delete-submissions, invite-member, cancel-invitation |
| Search and visitors | query-search-console, query-traffic |

The agent can publish if you allow it when you connect. Slipway tells it to ask you first, unless you have already asked it to go live. That is an instruction to the agent, not a technical block. You can always review the changes and publish in Slipway yourself, and restore the last 5 published versions. More: https://www.slipway.site/docs/review-and-publish

## Example prompt

> Open my Slipway site [site name]. Read the design brief, then build an About page with a short history, three values and a contact call to action. Save it as a draft and show me the preview.

## Sites built with Slipway

https://www.slipway.site/showcase

## Pricing

Free for 1 site. Solo €15, Growth €49 and Agency €199 a month, excluding VAT. Growth and Agency have unlimited seats. https://www.slipway.site/pricing

## Privacy

See https://www.slipway.site/privacy
