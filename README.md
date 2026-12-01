# EnrichStack by SP SWE Services Ltd — Free MIT n8n B2B Lead Enrichment Templates

Ready-to-import, MIT-licensed **n8n workflow templates** powered by **[EnrichStack](https://apify.com/enrichstack)** Pay-Per-Event Apify Actors (built by **[SP SWE Services Ltd](https://spswe.co.uk)**).

- **Flat per-domain billing** — never pay unpredictable 10x per-subpage scraping multipliers.
- **Zero result fees on unreachable or blocked domains** — `isLive: false` emits zero per-domain events (Apify's platform `apify-actor-start` fee still applies once per run).
- **`SplitInBatches` (25 domains/batch) with empty-batch sentinel handling** — safely processes large domain lists against Standby's 50-domain-per-request limit without silent truncation.
- **Pure HTTP + Cheerio + native DNS (256 MB default)** — static-HTML extraction + domain-level DNS checks (no headless browser overhead, and no SMTP mailbox-existence probing).
- **n8n Creators ready** — built-in yellow setup sticky notes, gray stage annotations, native `httpBearerAuth` credential slots (zero hardcoded secrets), and flat CRM-ready outputs.

![EnrichStack n8n Lead Enrichment & Qualification Workflow](./assets/enrichstack-n8n-flow.png)

---

## Included MIT n8n Workflow Templates (3 Ready-to-Import Workflows)

| # | Template File | Use Case & Target ICP | Powered By | Output |
| :--- | :--- | :--- | :--- | :--- |
| **1** | [`workflows/google-maps-to-agency-outreach.json`](./workflows/google-maps-to-agency-outreach.json) | **B2B Lead Enrichment, MX Verification & SEO/GEO Pitch Qualifier** — batches domains (`SplitInBatches`, 25/batch) into a scored agency outreach table with `robots.txt` AI crawler & factual `/llms.txt` checks. | Contact & MX Enricher + SEO/Pixel/GEO Qualifier | Sorted high-`pitchScore` CRM table with `bestEmail`, `emailProvider`, `dmarcPolicy`, `geoAiScore`, `opportunityFlags`, and `topPitchHook` |
| **2** | [`workflows/shopify-agency-qualifier.json`](./workflows/shopify-agency-qualifier.json) | **Shopify & DTC Store Deep Profiler & Agency Lead Qualifier** — batches stores (`SplitInBatches`, 25/batch) to profile Shopify, WooCommerce, BigCommerce & Magento storefronts for 35+ apps, static-HTML pixels, `/products.json` median price & OOS ratio, and DMARC. | Shopify Deep Store Profiler | Splits **Priority Agency Pitch Table** (e.g. Meta Pixel without Klaviyo, weak DMARC, missing reviews) sorted by median SKU price vs **Baseline Store Profile** |
| **3** | [`workflows/cold-email-mx-dmarc-deliverability-cleaner.json`](./workflows/cold-email-mx-dmarc-deliverability-cleaner.json) | **Cold Email List Cleaner (Domain MX, SPF, DMARC & Google/M365 Router)** — batches domains (`SplitInBatches`, 25/batch) and enforces strict `mxValid === true` gating on `bestEmail` to drop dead sites, missing/invalid MX, disposable domains, and risky `p=none` DMARC records. | Flat-Rate Contact & MX Enricher | Splits **`Ready for Outreach (Google/M365 Verified)`** (sorted personal-email first) vs **`Risky / Unreachable`** audit sheet with exact `riskReason` |

---

## Live Dataset Preview

Every EnrichStack Actor emits strict, flat dataset schemas ready for Google Sheets, Airtable, HubSpot, Clay, Smartlead, or Instantly — automatically isolating unreachable/NXDOMAIN records with **$0.00** per-domain result charges:

![EnrichStack Apify Batch Dataset Output](./assets/enrichstack-dataset.png)

---

## Pricing Comparison: Flat Per-Domain vs Per-Page Scrapers

| Cost & Architecture Factor | EnrichStack (SP SWE Services Ltd) | Typical Per-Page / Browser Scrapers |
| :--- | :--- | :--- |
| **Contact + MX/SPF/DMARC (1,000 live companies)** | **`$3.50`** contacts + **`$1.50`** MX/DMARC = **`$5.00` flat** (crawls up to 10 subpages per domain) | `$25–$60+` (5–15 subpages billed per domain) + separate MX verification API |
| **Shopify Store + 35+ Apps + Pixels + `/products.json` + DMARC (1,000 live stores)** | **`$5.00` flat** (plus optional `$0.50/1K` individual product rows when `includeFullProductList` is enabled) | `$99–$499/mo` SaaS subscriptions or slow headless browser runs |
| **SEO + Ad Pixels + DMARC + AI-Search GEO (`/llms.txt` & AI Bots) (1,000 live domains)** | **`$8.00` flat** (strict HTML soft-404 rejection + factual `topPitchHook`) | Multiple chained APIs + custom LLM scoring |
| **Dead / parked / unreachable domains** | **Zero result fees** (`isLive: false` emits zero per-domain events; platform `apify-actor-start` still applies once per run) | Billed full browser compute & failed page events |
| **Runtime & compute footprint** | **Pure HTTP + Cheerio + native DNS** (`256 MB` default container memory) | Heavy Chromium/Playwright overhead |

> **Scope Note:** EnrichStack Actors inspect **static initial HTML**, public JSON/XML/text endpoints (`/products.json`, `/robots.txt`, `/llms.txt`, `/sitemap.xml`), and **domain-level DNS records** (`MX`, `SPF`, `DMARC`). Client-side scripts injected exclusively via GTM/tag managers may not appear in static HTML, and domain-level MX/DMARC checks do not perform SMTP mailbox-existence probing.

---

## Direct Apify Store Actors & MCP Server

Run any Actor directly on Apify Store, via REST API, or through **Apify MCP Server** (`mcp.apify.com`) from Claude Desktop, Cursor, or n8n AI Agents:

1. **[Website Contact Scraper & Email Extractor (Flat-Rate MX/DMARC)](https://apify.com/enrichstack/flat-rate-contact-mx-enricher)** — `$3.50/1K` live domains + `$1.50/1K` MX/SPF/DMARC (zero result fees on unreachable domains)
2. **[Shopify Store Scraper, App Detector & Tech Stack Profiler](https://apify.com/enrichstack/shopify-deep-store-profiler)** — `$5.00/1K` live stores + `$0.50/1K` optional product rows (zero result fees on unreachable domains)
3. **[SEO Audit, Ad Pixel & AI Search GEO (`llms.txt`) Qualifier](https://apify.com/enrichstack/agency-seo-pixel-geo-qualifier)** — `$8.00/1K` live domains (zero result fees on unreachable domains)

### Connect All 3 Actors via Apify MCP Server

```json
{
  "mcpServers": {
    "enrichstack": {
      "url": "https://mcp.apify.com/?tools=enrichstack/flat-rate-contact-mx-enricher,enrichstack/shopify-deep-store-profiler,enrichstack/agency-seo-pixel-geo-qualifier",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## Quick Setup in n8n (Under 2 Minutes)

1. Download any `.json` workflow from [`workflows/`](./workflows/).
2. In n8n, open a workflow canvas and select **Import from File**.
3. Copy your `APIFY_TOKEN` from [Apify Console -> Integrations](https://console.apify.com/account/integrations).
4. In n8n, create a **Bearer Auth** (`httpBearerAuth`) credential using your `APIFY_TOKEN` and attach it to the Apify HTTP Request node(s).
5. Edit the **Configure ...** `Edit Fields (Set)` node with your target domains (or connect an upstream Google Sheets / CSV / Webhook trigger) and click **Test workflow**.

---

## License & Maintainer

Released under the **[MIT License](./LICENSE)**.  
Maintained by **[SP SWE Services Ltd](https://spswe.co.uk)** (`contact@spswe.co.uk`) · [Apify Publisher Profile](https://apify.com/enrichstack).
