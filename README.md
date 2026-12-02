# GenieSeo: Search Console, Bing Webmaster, GA4 and PageSpeed MCP Server

> **Quick answer:** [GenieSeo](https://seo.geniedial.in) is a hosted [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server. It gives Claude, ChatGPT, Cursor, Codex and other AI clients live access to **Google Search Console, Bing Webmaster Tools, Google Analytics 4 and PageSpeed Insights**: 100 tools behind one URL, `https://seo.geniedial.in/mcp`. Sign in once with OAuth. Nothing to install.
>
> **Start free:** [seo.geniedial.in/signup](https://seo.geniedial.in/signup). The free plan covers one property, with no credit card.

<div align="center">
  <a href="https://seo.geniedial.in/signup">
    <img src="assets/mcp-banner-new.jpg" alt="GenieSeo MCP: connect Google Search Console, Bing Webmaster Tools and GA4 to Claude, ChatGPT, Cursor and Codex" width="800" style="max-width: 100%; border-radius: 12px; margin: 16px 0;">
  </a>
</div>

<div align="center">
  <a href="https://www.canva.com/design/DAHKHC_Qoc8/KHo05lC_MV9ODlrpQZfX8Q/watch?utm_content=DAHKHC_Qoc8&utm_campaign=designshare&utm_medium=embeds&utm_source=link">
    <img src="assets/genieseo-readme-poster.jpg" alt="Watch the setup video: connect GenieSeo to Claude in about a minute" width="800" style="max-width: 100%; border-radius: 12px;">
  </a>
  <p><strong><a href="https://www.canva.com/design/DAHKHC_Qoc8/KHo05lC_MV9ODlrpQZfX8Q/watch?utm_content=DAHKHC_Qoc8&utm_campaign=designshare&utm_medium=embeds&utm_source=link">▶ Watch the setup video</a></strong>: sign up, connect Google, add GenieSeo to Claude.</p>
</div>

**Last updated:** December 2, 2026

This repository is the public setup guide for GenieSeo. GenieSeo is a hosted service, so there is nothing here to build or run. Everything below works with the URL `https://seo.geniedial.in/mcp`.

---

## Table of contents

1. [What GenieSeo does](#what-genieseo-does)
2. [Setup in about a minute](#setup-in-about-a-minute)
3. [Connect your AI client](#connect-your-ai-client)
4. [All 100 tools](#all-100-tools)
5. [Example prompts](#example-prompts)
6. [Plans and limits](#plans-and-limits)
7. [Security and permissions](#security-and-permissions)
8. [FAQ](#faq)
9. [Links](#links)

---

## What GenieSeo does

You ask a question in your AI client, such as *"Which pages lost clicks this month, and are they indexed?"*. The AI calls GenieSeo's tools, GenieSeo calls the Google and Microsoft APIs with your permission, and the AI answers from your real data instead of guessing.

```mermaid
flowchart LR
  A[You in Claude, ChatGPT, Cursor or Codex] --> B["seo.geniedial.in/mcp"]
  B --> C[Google Search Console]
  B --> D[Bing Webmaster Tools]
  B --> E[Google Analytics 4]
  B --> F[PageSpeed Insights]
```

| Without MCP | With GenieSeo |
|---|---|
| Export a CSV from Search Console and paste it into chat | Ask *"Top 20 queries last 28 days with CTR under 2%"* |
| Check Google and Bing in two dashboards | Compare Google and Bing performance in one conversation |
| Inspect URLs one at a time | Inspect a batch of URLs in one call |
| Switch tabs to see what happened after the click | Join Search Console clicks with GA4 sessions and conversions |

GenieSeo is a connector, not a chatbot. The conversation stays in the AI client you already use.

---

## Setup in about a minute

1. **Sign up** at [seo.geniedial.in/signup](https://seo.geniedial.in/signup).
2. **Connect Google.** One consent screen covers Search Console and GA4.
3. **Connect Bing (optional).** Sign in with Microsoft, or paste your Bing Webmaster API key in the dashboard.
4. **Add the MCP URL** to your AI client: `https://seo.geniedial.in/mcp`
5. **Sign in** when the client opens the GenieSeo page, then ask: *"List my Search Console properties."*

The URL is the same for every user. You sign in with OAuth, so there is no secret token to paste or protect.

---

## Connect your AI client

| Client | URL | Guide |
|---|---|---|
| Claude (web and Desktop) | `https://seo.geniedial.in/mcp` | [Claude](https://seo.geniedial.in/integrations/claude) |
| Claude Code | `https://seo.geniedial.in/mcp` | [Claude Code](https://seo.geniedial.in/integrations/claude-code) |
| ChatGPT | `https://seo.geniedial.in/openai/mcp` | [ChatGPT](https://seo.geniedial.in/integrations/chatgpt) |
| Cursor | `https://seo.geniedial.in/mcp` | [Cursor](https://seo.geniedial.in/integrations/cursor) |
| Codex | `https://seo.geniedial.in/mcp` | [Codex](https://seo.geniedial.in/integrations/codex) |
| Windsurf | `https://seo.geniedial.in/mcp` | [Windsurf](https://seo.geniedial.in/integrations/windsurf) |
| Antigravity | `https://seo.geniedial.in/mcp` | [Antigravity](https://seo.geniedial.in/integrations/antigravity) |
| LobeHub | `https://seo.geniedial.in/mcp` | [LobeHub listing](https://lobehub.com/mcp/genieseo-google-search-console-mcp) |

### Claude

Settings → Connectors → **Add custom connector** → name `GenieSeo`, URL `https://seo.geniedial.in/mcp` → **Connect**, then sign in.

### Claude Code

```bash
claude mcp add --transport http --scope user genieseo https://seo.geniedial.in/mcp
```

Then run `/mcp` inside Claude Code, pick `genieseo`, and sign in in your browser.

### Cursor, Windsurf and other JSON-config clients

```json
{
  "mcpServers": {
    "genieseo": {
      "url": "https://seo.geniedial.in/mcp"
    }
  }
}
```

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.genieseo]
url = "https://seo.geniedial.in/mcp"
```

See the [Codex guide](https://seo.geniedial.in/integrations/codex) for the sign-in step.

### Personal token URL

The dashboard also shows a personal URL in the form `https://seo.geniedial.in/mcp/u/<token>`, for clients that can't do OAuth. It works without signing in, so treat it like a password and never commit it to a repository.

---

## All 100 tools

Ask the AI to call `get_capabilities` first. It lists every tool and shows which accounts are connected.

| Group | Tools | Examples |
|---|---|---|
| Google Search Console | 23 | `get_search_analytics`, `get_keyword_opportunities`, `compare_search_periods`, `inspect_url_enhanced`, `batch_url_inspection`, `check_indexing_issues`, `submit_sitemap` |
| Bing Webmaster Tools | 60 | `bing_get_query_stats`, `bing_get_page_stats`, `bing_get_rank_and_traffic_stats`, `bing_get_crawl_issues`, `bing_submit_url_batch`, `bing_submit_sitemap`, `bing_get_related_keywords` |
| Google Analytics 4 | 12 | `run_ga4_report`, `get_ga4_performance_overview`, `compare_ga4_periods`, `get_ga4_ai_referral_traffic`, `run_ga4_realtime_report`, `run_ga4_funnel_report` |
| PageSpeed Insights | 2 | `run_pagespeed_insights`, `compare_pagespeed_insights` |
| SEO task tracker (Pro and Team) | 3 | `register_seo_task`, `list_seo_tasks`, `update_seo_task` |

### Google Search Console (23)

| Area | Tools |
|---|---|
| Properties | `list_properties`, `get_site_details`, `add_site`, `delete_site` |
| Search analytics | `get_search_analytics`, `get_advanced_search_analytics`, `get_performance_overview`, `compare_search_periods`, `get_search_by_page_query`, `get_keyword_opportunities`, `compare_property_keywords` |
| Indexing | `inspect_url_enhanced`, `batch_url_inspection`, `check_indexing_issues` |
| Sitemaps | `get_sitemaps`, `list_sitemaps_enhanced`, `get_sitemap_details`, `submit_sitemap`, `manage_sitemaps`, `delete_sitemap` |
| Session | `get_capabilities`, `get_creator_info`, `reauthenticate` |

### Google Analytics 4 (12)

`list_ga4_properties`, `get_ga4_property_details`, `get_ga4_metadata`, `get_ga4_custom_dimensions_and_metrics`, `list_ga4_ads_links`, `list_ga4_property_annotations`, `run_ga4_report`, `get_ga4_performance_overview`, `compare_ga4_periods`, `get_ga4_ai_referral_traffic`, `run_ga4_realtime_report`, `run_ga4_funnel_report`

### Bing Webmaster Tools (60)

Covers the Bing Webmaster API: sites and roles, query, page and traffic stats, keyword research, crawl stats, crawl issues and crawl settings, URL and batch submission with quotas, sitemaps and feeds, inbound links, blocked URLs, URL parameters, page previews, deep links, country targeting and site moves.

---

## Example prompts

**Search performance**

```
Show the top 20 queries for [site] in the last 28 days.
Flag any with CTR under 2% and suggest better title tags.
```

**Google vs Bing**

```
Compare my top 20 pages on Google Search Console and Bing for the last 28 days.
Which pages do well on one engine but not the other?
```

**Indexing**

```
Inspect my top 20 pages by clicks. Return a table with URL, index status,
canonical, last crawl and the recommended fix.
```

**Bing submission**

```
Check my Bing URL submission quota, then submit the 10 newest URLs from my sitemap.
```

**Clicks to conversions**

```
For my top 15 organic landing pages by Search Console clicks, pull GA4 engaged
sessions and conversion rate. Flag high-click, low-conversion pages.
```

**Speed**

```
Run PageSpeed Insights on my homepage and my top competitor's homepage.
Compare Core Web Vitals and list the three biggest fixes.
```

More copy-paste prompts: [seo.geniedial.in/recipes](https://seo.geniedial.in/recipes)

---

## Plans and limits

| Plan | Price | Properties (each of Search Console, GA4 and Bing) | Tool calls per month |
|---|---|---|---|
| Free | $0 | 1 | 200; GA4 and PageSpeed reports capped at 15 |
| Starter | $9/month | 5 | 2,000 |
| Pro | $19/month | 10 | 6,000, plus the SEO task tracker |
| Team | $49/month | Up to 30 | 20,000 |

Pro and Team include a 7-day free trial. Current prices and details: [seo.geniedial.in/pricing](https://seo.geniedial.in/pricing)

Your AI client (Claude, ChatGPT and so on) is billed separately by its own provider.

---

## Security and permissions

| Account | Permission | Why |
|---|---|---|
| Google Search Console | `webmasters` (read and write) | Read search data, and submit sitemaps when you ask |
| Google Analytics 4 | `analytics.readonly` | Read reports only |
| Bing Webmaster Tools | Microsoft sign-in or your Bing API key | Read data, and submit URLs and sitemaps when you ask |

- Tokens and API keys are encrypted at rest.
- Each user's data is separate; your MCP sign-in only reaches your own connected accounts.
- Revoke access any time from the GenieSeo dashboard or from your Google or Microsoft account settings.
- GenieSeo doesn't sell or share your data. Details: [privacy policy](https://seo.geniedial.in/privacy).

---

## FAQ

### What is an MCP server?

[Model Context Protocol](https://modelcontextprotocol.io/) is an open standard that lets AI clients call outside tools and data. An MCP server like GenieSeo exposes those tools at one URL.

### Do I need to install anything?

No. GenieSeo is hosted. Add the URL to your AI client and sign in.

### Does it work with Bing as well as Google?

Yes. 60 Bing Webmaster Tools tools sit next to the Google tools on the same URL. Connect Bing with Microsoft sign-in or a Bing Webmaster API key.

### Does it work with Claude on the web?

Yes. Add `https://seo.geniedial.in/mcp` under Settings → Connectors.

### Why does ChatGPT use a different URL?

ChatGPT uses `https://seo.geniedial.in/openai/mcp`. It's the same account and the same sign-in; only the URL differs.

### Is there a free plan?

Yes: one property of each kind and 200 tool calls a month, with no credit card.

### Can agencies use it for clients?

Yes. Connect a Google or Bing account that has access to client properties, and name the site in your prompt. Paid plans cover more properties.

### How do I disconnect?

Remove the connector from your AI client, then revoke access in the GenieSeo dashboard or in your Google and Microsoft account settings.

---

## Links

| | |
|---|---|
| Sign up | https://seo.geniedial.in/signup |
| Homepage | https://seo.geniedial.in |
| Pricing | https://seo.geniedial.in/pricing |
| All integration guides | https://seo.geniedial.in/integrations |
| Prompt recipes | https://seo.geniedial.in/recipes |
| Blog | https://seo.geniedial.in/blog |
| Setup video | [Watch on Canva](https://www.canva.com/design/DAHKHC_Qoc8/KHo05lC_MV9ODlrpQZfX8Q/watch?utm_content=DAHKHC_Qoc8&utm_campaign=designshare&utm_medium=embeds&utm_source=link) |
| Support | support@geniedial.in |

---

*Built by [Peakenza Software Services](https://seo.geniedial.in/about). Questions: support@geniedial.in*
