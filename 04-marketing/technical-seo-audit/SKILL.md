---
name: technical-seo-audit
description: "Run a prioritized technical SEO and AI-search visibility audit for a website. Use when a marketer asks why pages are not ranking, wants a crawl, indexation, Core Web Vitals, or structured-data review, or needs to check how the site appears in Google Search and AI answer engines."
---

# Technical SEO Audit

## Overview
This skill guides Claude through a repeatable technical SEO audit that starts with a crawl, combines first-party search and analytics data when available, and ends with a prioritized action plan. It also checks how readable the site is to AI answer engines and whether the brand is being mentioned in AI answers.

The workflow works with manual exports (Google Search Console, GA4, PageSpeed Insights, Bing Webmaster Tools) or with the free, open-source SEO MCP server, which automates the crawl and data pulls locally.

## When to Use This Skill
- Organic traffic or rankings dropped and the cause is not obvious
- A site has never had a technical SEO audit
- Before or after a migration, redesign, or CMS change
- Checking Core Web Vitals, indexation, sitemaps, robots.txt, or structured data
- Checking AI-search readiness and whether AI answer engines mention the brand
- Building a prioritized SEO roadmap for a marketing team or client

## Workflow

### Phase 1: Scope and Baseline
1. Confirm the primary domain, 3–5 priority templates (home, product, pricing, blog, docs), and the main organic competitors.
2. Record the baseline: organic sessions and conversions for the last 90 days from GA4 (or the site's analytics), and clicks, impressions, CTR, and average position for the last 28 and 90 days from Google Search Console.
3. Note known constraints: CMS, staging setup, page count, and who approves technical changes.

### Phase 2: Crawl and Indexability
1. Crawl the site (respect robots.txt) and collect per-URL: status code, title, meta description, H1, canonical, meta robots, word count, and internal link count.
2. Check `robots.txt` and the XML sitemap: sitemap is reachable, lists canonical URLs, and has no 3xx/4xx/5xx or noindex URLs.
3. Check indexation in Google Search Console (Pages report): compare submitted vs indexed URLs; inspect a sample of key pages with URL Inspection.
4. Find issues by category:
   - **Errors**: 4xx/5xx internal links, redirect chains, loops
   - **Duplicates**: missing or conflicting canonicals, parameter URLs, www/non-www, http/https
   - **Meta**: missing, duplicated, or overlong titles and meta descriptions; missing or multiple H1s
   - **Architecture**: important pages more than 3 clicks from the home page, orphan pages, weak internal linking
   - **Blocking**: accidental `noindex`, robots blocks, or JS-rendered content not in the initial HTML

### Phase 3: Core Web Vitals and Mobile
1. Run PageSpeed Insights (mobile and desktop) on one URL per template.
2. Record LCP, INP, and CLS for field data (if available) and lab data.
3. List the top 5 fixes by impact: image size/format, render-blocking scripts, font loading, layout shift from ads/embeds, unused JS.

### Phase 4: Search Performance Analysis
1. In Google Search Console, group queries by intent and by page template. Look for:
   - High-impression, low-CTR queries (title/meta opportunity)
   - Pages ranking 6–20 with rising impressions (content expansion opportunity)
   - Queries where the wrong page ranks (cannibalization or internal linking issue)
   - Pages with steady clicks but declining position over 90 days
2. If Bing data is connected, compare Bing queries and pages for additional signal.
3. Cross-check the top landing pages against GA4 engagement and conversion rates; traffic without engagement is not the goal.

### Phase 5: Structured Data and On-Page Basics
1. Check structured data on key templates (Product, Article, Organization, FAQPage where eligible, BreadcrumbList) with a validator or an on-page scan.
2. Confirm each priority page has one clear target query, a descriptive title, a useful meta description, and internal links from related pages.

### Phase 6: AI-Search Readiness and Visibility
1. Check AI-readiness: content is in server-rendered HTML, key answers are written in clear sentences, the site allows the relevant crawlers in robots.txt, and there is a clear entity/About page.
2. Test a handful of buyer prompts (5–10) against an AI answer engine and record whether the brand is mentioned or cited and which competitor domains appear instead.
3. Treat this as directional, not a ranking guarantee.

### Phase 7: Prioritize and Deliver
1. Score every finding by **impact** (high/medium/low) and **effort** (quick fix / sprint / project).
2. Produce an action plan grouped into now (0–30 days), next (30–60 days), and later (60–90 days).
3. Assign owners and define how each fix will be verified (re-crawl, re-index, GSC re-check).

## Templates

### Finding Entry
```markdown
| # | Issue | URLs affected | Evidence | Impact | Effort | Fix | Owner | Verify |
|---|-------|---------------|----------|--------|--------|-----|-------|--------|
| 1 | Missing meta descriptions on blog posts | 34 | Crawl export | Medium | Low | Write unique descriptions for top 20 by impressions | Content | Re-crawl |
```

### Action Plan
```markdown
## Now (0–30 days)
- [ ] Fix (high impact, quick fix)
## Next (30–60 days)
- [ ] Fix (high impact, project)
## Later (60–90 days)
- [ ] Fix (medium impact)
## Metrics to watch
- Indexed pages, GSC clicks/impressions, average position, CWV pass rate, organic conversions
```

## Using SEO MCP (Optional Automation)
If the SEO MCP server is connected (`claude mcp add seo -- npx -y @cancelyoursaas/seo-mcp`), the agent can run the data collection locally:

- `crawl_site(url)` and `seo_audit(url)`: crawl a site and run a combined read-only audit
- `scan_page(url)`: on-page signals for one URL
- `page_speed(url, strategy)`: Core Web Vitals from PageSpeed Insights
- `google_list_sites`, `google_search_performance`, `google_inspect_url`, `google_list_sitemaps`: Search Console data
- `google_find_properties`, `google_analytics_report`: GA4 landing-page and AI-referral data
- `bing_search_performance`, `bing_keyword_research`, `bing_submit_urls`, `indexnow_submit`: Bing data and URL submission
- `ai_readiness(url)`, `ai_visibility_check(site, prompts, brand_terms)`: AI-search readiness and mention checks

Crawl-only checks need no account. Search Console, GA4, Bing, and AI-visibility checks use your own connected accounts and keys. Without the server, use the equivalent Search Console, GA4, PageSpeed Insights, and Bing Webmaster Tools interfaces directly; the workflow and deliverables are the same.

## Best Practices
- Audit the templates that drive most organic traffic and conversions first; do not try to fix every URL at once
- Bring evidence for every finding: a URL, a crawl row, or a screenshot from the data source
- Separate technical fixes from content opportunities; they need different owners and timelines
- Do not change robots.txt, canonicals, or redirects on production without a rollback plan
- Re-measure after 2–4 weeks; ranking and indexation changes lag behind deployments
- For links, guest posts, or directories, evaluate quality and relevance before recommending outreach; low-quality links can do more harm than good
