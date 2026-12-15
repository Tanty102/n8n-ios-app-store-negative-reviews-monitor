# Weekly iOS App Store Negative Reviews Monitor (n8n + Apify)

A free, ready-to-import **n8n workflow** that automatically scrapes **1-star and 2-star Apple App Store reviews** for your app or your competitors every Monday morning and formats a clean bug & churn digest (ready to pipe into Slack, Discord, Telegram, Notion, or an LLM node).

## Why use this workflow?
- **Spot post-release bugs fast:** Filters by `rating <= 2` and includes exact `version` numbers.
- **Mine competitor weaknesses:** Discover why users are churning from competing iOS apps.
- **Zero headless browser overhead:** Powered by the lightweight [Apple App Store Reviews & Ratings Scraper](https://apify.com/snake01/apple-app-store-reviews-ratings-scraper) ($1.00 / 1,000 reviews, runs in ~2 seconds).

## Quick Setup (2 Minutes)
1. Download [`workflow.json`](./workflow.json) from this repository.
2. Open **n8n** → click **Add workflow** → menu `...` → **Import from File** → select `workflow.json`.
3. Add your Apify API token as an environment variable `APIFY_API_TOKEN` (or paste it directly into the `token` query parameter in the HTTP Request node).
4. Replace the `apps` array with your target App Store URLs, numeric App IDs, or app names.
5. Connect the final `Build Weekly Bug & Churn Digest` node to your **Slack**, **Email**, **Google Sheets**, or **OpenAI/Claude** node.

## More Automation Tools (Apify + n8n Ready)
- **[AI-Search & llms.txt SEO Auditor](https://apify.com/snake01/ai-search-llms-txt-seo-auditor)** — Audit `llms.txt`, `GPTBot` / `ClaudeBot` / `PerplexityBot` rules in `robots.txt`, and JSON-LD schema.
- **[Shopify Store & Best-Seller Scraper](https://apify.com/snake01/shopify-store-best-seller-scraper)** — Extract ranked Shopify best-sellers, live prices, discounts, and stock status.
- **[Bulk Sitemap & Broken Link 404 Checker](https://apify.com/snake01/bulk-sitemap-broken-link-404-checker)** — Detect 404 broken links and 301/302 redirect chains across XML sitemaps.
- **[Lead Email, Social & Pixel Enricher](https://apify.com/snake01/lead-email-social-pixel-enricher)** — Extract verified emails, phones, social profiles, and active ad pixels.
