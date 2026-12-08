# Platform MCP surfaces - Webflow

Verified against each vendor's documentation, December 2026. This repo uses **read-only** tool sets;
create, update, publish and delete are gated (and out of scope for an audit).

## Webflow

| | |
|---|---|
| Server | `https://mcp.webflow.com/mcp` (EU: `https://mcp.eu.webflow.com/mcp`) |
| Auth | OAuth; one authorization = one workspace |
| Read capabilities | Pages and settings, CMS collections/items, assets, forms and submissions, sitemap inclusion, SEO meta/OG, content audits (broken links, missing alt text), Analyze traffic, Optimize results, AEO data, activity log |
| Write capabilities | Create/update pages, elements, styles, components, CMS items, assets, fonts; publish; update SEO fields; delete items |
| Limits | Cannot create new sites. Analyze/Optimize require paid add-ons. Designer-canvas actions need the Bridge App with the Designer open. Classic interactions are not editable. |
| Docs | `https://developers.webflow.com/mcp/reference/overview` |

## How the audit uses them

| Source available | Behaviour |
|---|---|
| Platform MCP configured | Use the read tools listed above for live platform truth (pages, products, SEO fields, sitemap, AEO) |
| Not configured | Fall back to the public site (`dbuilder detect/pages`, `dseo audit/schema/robots`) and mark MCP-only fields `⚠️ NOT AVAILABLE` |
| Admin/analytics exports supplied | Read them via `dbuilder check`; tag them `third-party` |
| Nothing but the public site | Crawl-only audit - still useful, and the headline says what was not measured |

Tool IDs in the blueprint are logical (`doddle.tool.v1.shopify.searchCatalog` style is Shopify's;
this repo binds only the `doddle.tool.cli.*` entries). Map MCP tools at run time to whatever the host
exposes.
