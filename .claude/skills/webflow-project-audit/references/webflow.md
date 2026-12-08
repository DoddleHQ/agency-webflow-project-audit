# Webflow

Verified against Webflow developer documentation, December 2026.

## Detection

`dbuilder detect` looks for `assets.website-files.com`, `data-wf-page`, `data-wf-site`,
`webflow.js` or `d3e54v103j8qbb.cloudfront.net`. Webflow sites often use a custom domain.

## MCP

| Server | Endpoint | Notes |
|---|---|---|
| **Webflow MCP** | `https://mcp.webflow.com/mcp` | OAuth; EU workspaces use `https://mcp.eu.webflow.com/mcp` |
| Documentation server | separate docs MCP | Query Webflow's developer docs |
| Beta server | separate | In-development functionality |

One authorization covers **one workspace**. Available on all Site plans; any site role except
Reviewer can connect. Every agent works within the user's existing Webflow permissions, and its
changes appear in the site activity log.

## Capabilities that matter for an audit

- **Pages** - page settings, bulk updates, schema markup and structured data.
- **Sitemap** - control sitemap inclusion for pages and CMS items.
- **SEO** - meta titles, descriptions and Open Graph tags across pages.
- **CMS** - collections, fields, items, publish/unpublish.
- **Assets** - list and inspect assets and folders.
- **Forms** - form schemas and submissions.
- **Content audits** - scan for broken links, missing alt text, outdated information.
- **Analyze** - sessions, users, pageviews, top pages, dimensions, engagement, goals (paid add-on).
- **Optimize** - experiment results (paid add-on).
- **AEO** - answer-engine optimization data: how AI bots and answer engines treat the site.

## Limits

- You cannot create a new website project through MCP - the site must already exist.
- Analyze and Optimize require their paid add-ons; otherwise mark those metrics NOT AVAILABLE.
- Designer-canvas actions (visual snapshots, current selection) need the Webflow Designer open with
  the MCP Bridge App connected. Everything else runs headlessly.
- Classic Interactions are not editable through MCP.

## Rules

- Read tools and sitemap/SEO reads are audit-safe. Creating, updating, publishing or deleting
  pages, CMS items or assets is a **write** - gate it.
- CMS items are live content: treat an update as a production change.
