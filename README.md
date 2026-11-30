# EnrichStack Labs — Free n8n B2B Lead Enrichment & Agency Qualification Templates

Ready-to-import **n8n** workflow templates powered by [EnrichStack Labs](https://apify.com/enrichstack) Pay-Per-Event Apify Actors.

Zero browser bloat, flat per-domain pricing, **$0 charged on dead/unreachable domains**, and Standby MCP support.

## Included Workflows

### 1. B2B Lead Enrichment + AI-Search (GEO) & SEO Pitch Qualifier
File: [`workflows/google-maps-to-agency-outreach.json`](./workflows/google-maps-to-agency-outreach.json)

Takes a list of prospect domains (e.g. from Google Maps, Apollo, or a CRM sheet) and runs two chained enrichment passes:
1. **[Flat-Rate Website Contact, Team & MX-Verified Email Enricher](https://apify.com/enrichstack/flat-rate-contact-mx-enricher)** (`$3.50/1K` domains + `$1.50/1K` MX/SPF/DMARC)
   - Extracts emails, phones, team names, social links, and verifies MX provider (Google Workspace / Microsoft 365), SPF, and DMARC policy.
   - Billed flat per domain (never per subpage), `$0` on unreachable domains.
2. **[Agency Lead Qualifier: SEO, Ad Pixels & AI-Search (GEO) Scorer](https://apify.com/enrichstack/agency-seo-pixel-geo-qualifier)** (`$8.00/1K` domains)
   - Audits SEO basics, active ad pixels (Meta, Google, LinkedIn, TikTok), chat/booking widgets, email auth, and AI-search readiness (`/llms.txt` + `GPTBot`/`ClaudeBot` robots rules).
   - Outputs a `0-100` pitch score + a ready-to-paste personalized outreach hook.

### 2. Shopify & DTC Store Deep Profiler for E-Commerce Agencies
File: [`workflows/shopify-agency-qualifier.json`](./workflows/shopify-agency-qualifier.json)

Takes Shopify/DTC store domains and profiles each store via:
- **[Shopify Deep Store Profiler: Apps, Pixels, Catalog & Contacts](https://apify.com/enrichstack/shopify-deep-store-profiler)** (`$5.00/1K` stores)
  - Detects installed apps (Klaviyo, Gorgias, Judge.me, Recharge, Okendo, Attentive), ad pixels, catalog SKU/price median analytics, contacts, DNS/DMARC, and actionable agency opportunity flags.

## Quick Setup in n8n

1. Download any `.json` file from `workflows/`.
2. In n8n, open a workflow and choose **Import from File**.
3. Set your `APIFY_TOKEN` environment variable (from [Apify Console -> Integrations](https://console.apify.com/account/integrations)) or paste your token in the HTTP Request node header.
4. Click **Test workflow**.

## License

MIT
