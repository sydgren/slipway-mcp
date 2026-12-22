# Slipway CMS MCP server

[![mcptry](https://mcptry.com/badge/site.slipway/cms)](https://mcptry.com/servers/site.slipway/cms)
[![Slipway CMS MCP connector](https://glama.ai/mcp/connectors/site.slipway/cms/badges/score.svg)](https://glama.ai/mcp/connectors/site.slipway/cms)

Slipway is a CMS built for AI agents. Connect your agent to one MCP endpoint and it can build a whole website: pages, layouts, components, theme, collections, texts, forms and redirects. Every change is a draft. A person reviews it and publishes a static site to a CDN.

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

### Claude.ai, ChatGPT, Le Chat, Gemini and others

Add a custom connector with the endpoint above and sign in. Step-by-step guides: https://www.slipway.site/docs

## Tools

| Group | Tools |
|---|---|
| Orient | list-sites, get-design-brief, explore, read |
| Build | save-page, save-partial, save-theme, save-style-preset, save-collection, save-entry, prepare-import, save-translations, save-site-variable, save-form, save-redirect, save-asset, search-stock-photos, delete-entity |
| Check and show | preview, present-variants, check-site, review-changes |
| Clients and search | share-draft, list-feedback, query-search-console |

No tool publishes. Publishing is done by a person in the Slipway app.

## Example prompt

> List my Slipway sites. On the first one, read the design brief, then build an About page with a short history, three values and a contact call to action. Save it as a draft and show me the preview.

## Sites built with Slipway

https://www.slipway.site/showcase

## Pricing

Free for 1 site. Solo €15, Growth €49 and Agency €199 a month, excluding VAT. Growth and Agency have unlimited seats. https://www.slipway.site/pricing

## Privacy

See https://www.slipway.site/privacy
