---
name: source-cited-business-metrics
description: "Answer questions about a business's own numbers (revenue, churn, CAC, margin, traffic, pipeline) from connected systems, with a source on every figure. Use for board packs, investor updates and monthly reviews."
metadata:
  author: CorpusIQ
  version: "1.0"
---

# Source-Cited Business Metrics

## Overview

A language model without data access produces numbers that read well and mean nothing. This skill makes the source of every figure explicit: each value comes from a connected system, carries the system it came from, or is reported as missing.

Use it whenever the answer contains a number about the user's own business: revenue, growth, churn, retention, CAC, margin, runway, traffic, conversion, pipeline, headcount cost, inventory.

Do not use it for general knowledge, definitions or writing tasks that carry no company figure.

## Workflow

1. **Restate the question as the metrics it requires.** "How is the business doing" becomes: revenue for the last 3 months, gross margin, net new customers, churn.
2. **Resolve the owner system for each metric** before pulling anything:

   | Metric | Usual owner |
   |---|---|
   | Revenue, refunds, subscription churn | billing (Stripe) |
   | Cost, margin, runway, cash | accounting (QuickBooks, Xero) |
   | Orders, AOV, inventory, returns | store (Shopify) |
   | Pipeline, win rate, deal velocity | CRM (HubSpot, Salesforce) |
   | Traffic, signups, conversion | analytics (GA4) |
   | Queries, impressions, landing pages | search console |

3. **Pull each figure from the connected tool** for that system. Use the natural-language query tool when one connector fronts several systems, or the specific connector tool when the user names one. Never read the value from memory, an earlier message, or a screenshot.
4. **Present a table** with the value, the period and the source on every row (see template below).
5. **Stop at the gap.** If a system is not connected, say which connector would answer it and what the answer is missing. Do not fill the gap with an estimate, an industry benchmark or a plausible range.

## Rules

- Never invent, round up or smooth a number.
- Never present a benchmark as the user's own figure. Label it as a benchmark and keep it visually separate.
- If two sources disagree, show both and name the discrepancy. The disagreement is usually the finding the user needs.
- If a metric definition is ambiguous (is revenue booked or collected?), state the definition used before the value.
- Retrieval is read-only. Answering a question does not change anything in the user's accounts.
- When the output is a document that will leave the company (deck, investor note, board pack), carry the citation into the document itself.

## Output Template

Answer in one sentence, then the metric table, then the caveats.

> Net revenue grew in the last quarter, driven by expansion rather than new logos.

| Metric | Value | Period | Source | Tool |
|---|---|---|---|---|
| Net revenue | value | period | Stripe | billing connector |
| New customers | value | period | Stripe | billing connector |
| Churn | value | period | Stripe | billing connector |

> Churn is logo churn. Shopify is not connected, so store revenue is excluded from the total. Connect Shopify, then re-run the same question.

If a connector is missing, end with the one action that closes the gap.

## Best Practices

- Ask for the period explicitly (month, quarter, trailing 12 months) before pulling a value.
- Prefer one table per period; do not mix periods in one column.
- Name the metric definition alongside the number when the source has more than one (gross versus net revenue, logo versus revenue churn).
- Report what was checked and what was not. "Not connected" is a complete answer.

## Requirements

Any read-only MCP connector that reaches the owner systems (billing, accounting, store, CRM, analytics). CorpusIQ is one example that fronts these systems through a single remote MCP endpoint: https://www.corpusiq.io/mcp/mcp-server-for-claude?utm_source=github&utm_medium=referral&utm_campaign=awesome-claude-corporate-skills
