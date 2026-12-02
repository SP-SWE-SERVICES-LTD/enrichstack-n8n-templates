# EnrichStack — Production n8n B2B Enrichment & Deliverability Pipelines

Ready-to-import **n8n** workflows built by **EnrichStack ([SP SWE Services Ltd](https://spswe.co.uk))**, powered by flat-rate Pay-Per-Event Apify Actors ([`apify.com/enrichstack`](https://apify.com/enrichstack)).

Every workflow runs on a schedule or manually, reads pending domains from **Google Sheets**, processes in chunked batches of 25 via `SplitInBatches` with `3x` automatic retries and structured **Google Sheets** error logging, upserts structured results back to Sheets, and posts a single run summary to **Slack**.

- Pure HTTP + native DNS (zero headless browser bloat)
- Flat per-domain pricing (`$0` result fees on dead, unreachable, blocked, or non-e-commerce domains; Apify actor-start fee applies per run)
- Standby MCP support (`uk.co.spswe/enrichstack` on the Official MCP Registry)

---

## Included Workflows (`workflows/`)

### 1. B2B Domain Enrichment, DNS MX/DMARC Check & Technical SEO / AI-Crawler Qualifier
File: [`workflows/google-maps-to-agency-outreach.json`](./workflows/google-maps-to-agency-outreach.json)

Reads pending prospect domains from Google Sheets (`Prospects` tab, `status = Pending`) on a weekly schedule or manual run and runs two chunked passes (`25` domains per call):
1. **[Flat-Rate Website Contact, Team & MX-Verified Email Enricher](https://apify.com/enrichstack/flat-rate-contact-mx-enricher)** (`$3.50/1K` live domains + `$1.50/1K` MX/SPF/DMARC)
   - Extracts static-HTML emails, phones, team names, and social links alongside domain-level DNS MX provider, SPF, and DMARC checks (domain-level routing checks, not SMTP mailbox checks).
   - Routes unreachable or invalid-MX rows straight to the `Skipped` sheet with `skipReason` before Pass 2 runs.
2. **[Agency Lead Qualifier: SEO, Ad Pixels & AI-Search (GEO) Scorer](https://apify.com/enrichstack/agency-seo-pixel-geo-qualifier)** (`$8.00/1K` live domains)
   - Audits SEO basics, static ad pixels, XML sitemaps, `robots.txt` AI-crawler rules (`GPTBot`/`ClaudeBot`), `/llms.txt` status, and DNS DMARC enforcement.
   - Merges contact and audit signals, upserts rows meeting `minPitchScore` to `Qualified Leads` (or `Skipped`), logs batch errors to `Errors`, and posts one Slack summary digest.

### 2. Shopify & E-Commerce Store Profiler & Technical Gap Qualifier
File: [`workflows/shopify-agency-qualifier.json`](./workflows/shopify-agency-qualifier.json)

Profiles pending e-commerce domains (`Stores` tab, `status = Pending`) via:
- **[Shopify Deep Store Profiler: Apps, Pixels, Catalog & Contacts](https://apify.com/enrichstack/shopify-deep-store-profiler)** (`$5.00/1K` live e-commerce stores)
  - Detects platform, Shopify theme, installed apps, static ad pixels, `/products.json` catalog stats (preserving `null` medians cleanly without zero-price distortion), contacts, and DNS MX/SPF/DMARC.
  - Upserts stores with deterministic gaps (`WEAK_OR_MISSING_DMARC` or `HIGH_OUT_OF_STOCK_RATIO`) to `Priority Stores`, logs baseline stores to `Baseline Stores`, logs batch errors to `Errors`, and posts one Slack digest.

### 3. Cold Email List Cleaner: Domain DNS MX, SPF & DMARC Router (Google/M365)
File: [`workflows/cold-email-mx-dmarc-deliverability-cleaner.json`](./workflows/cold-email-mx-dmarc-deliverability-cleaner.json)

Runs daily or manually against `Prospects` (`status = Pending`) before outbound campaigns:
- Calls **[Flat-Rate Website Contact, Team & MX-Verified Email Enricher](https://apify.com/enrichstack/flat-rate-contact-mx-enricher)** (`$3.50/1K` live domains + `$1.50/1K` MX/SPF/DMARC; homepage plus up to 4 contact subpages per domain).
- Filters to live domains with valid MX, non-disposable `mxValid === true` emails, allowed mail providers (`Google Workspace` / `Microsoft 365`), and enforced DMARC (`reject` / `quarantine`).
- Upserts clean leads (sorted personal-first) to `Ready for Outreach`, writes failures with exact `riskReason` codes to `Risky or Unreachable`, logs batch errors to `Errors`, and posts one Slack digest.

---

## Setup in n8n

1. **Import JSON:** Download any workflow from `workflows/` and choose **Import from File** in n8n.
2. **Apify Bearer Auth (`httpBearerAuth`):** Copy your `APIFY_TOKEN` from [Apify Console -> Integrations](https://console.apify.com/account/integrations), create a standard **Bearer Auth** (`httpBearerAuth`) credential in n8n, and select it on every EnrichStack HTTP Request node.
3. **Google Sheets & Slack Credentials:** Connect your Google Sheets OAuth2 credential on the Sheet nodes and your Slack credential on the Slack digest node.
4. **Prepare Spreadsheet Tabs:** Create a Google Sheet with an input tab (`Prospects` or `Stores`, with columns `domain` and `status` set to `Pending` on queued rows), the workflow's two output tabs (e.g., `Qualified Leads` + `Skipped`, `Priority Stores` + `Baseline Stores`, or `Ready for Outreach` + `Risky or Unreachable`), and an `Errors` tab.
5. **Configure & Run:** Set `spreadsheetId`, tab names, and `slackChannel` in the workflow's **Configure ...** node, then click **Test workflow** or activate the **Schedule Trigger**.

---

## Support & License

- **Maintainer:** SP SWE Services Ltd ([`https://spswe.co.uk`](https://spswe.co.uk) · `contact@spswe.co.uk`)
- **Free Cost Calculator:** [`https://spswe.co.uk/tools/enrichment-cost-calculator`](https://spswe.co.uk/tools/enrichment-cost-calculator)
- **License:** MIT
