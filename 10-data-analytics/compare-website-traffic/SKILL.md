---
name: compare-website-traffic
description: "Compare two months of estimated visits across a fixed list of websites. Use for competitor benchmarks, partner shortlists and portfolio reviews when coverage changes, domains repeat or reporting months differ."
---

# Compare website traffic across a consistent set of sites

## Overview

A report can show traffic falling simply because a large site dropped out of the data. Use the same sites in both totals and show which sites the comparison leaves out. Work from supplied exports or an existing report. The calculation works offline.

## Workflow

1. Identify the requested sites, baseline month and comparison month. Keep one provider, geography, device scope and metric per comparison. Use the reporting month on each observation. A file downloaded in April may contain February and March estimates.
2. Build one row per site and month. Preserve the requested domain and the domain the estimate covers. Flag unexpected parent-domain matches for review, especially for hosted storefronts. Collapse identical observations. Set aside conflicting values for the same site, scope and month until the source resolves them.
3. Keep reported zeros. Leave missing, suppressed or failed observations empty and record the reason. Keep an older estimate under its original month. When an export includes historical values, use the value keyed to the requested month and retain its provenance.
4. Pair sites with usable observations in both months. For each pair calculate the change in visits. For the group, divide the sum of changes by the sum of baseline visits. This weights each site by its baseline size. If a baseline is zero, show the absolute change and leave that percentage undefined. If no sites pair, report the coverage gap and request the missing month.
5. Report paired coverage against the original list of distinct sites. Name the sites that most affected the change and any high-volume exclusions. Limit the conclusion to the measured sites.

## Templates

**Decision memo**

> [Provider and scope] estimated [baseline] visits in [month A] and [current] in [month B] across [paired] of [requested] sites, a change of [delta] ([percent]). [Site] contributed [change] visits. [Exclusion and reason]. [What to verify before acting].

**Worked example with synthetic global monthly visits**

| Site | October | November | Treatment |
| --- | ---: | ---: | --- |
| a.example | 10,000 | 11,000 | Count once even if the export repeats November |
| b.example | 2,000 | 1,600 | Include both months |
| c.example | 8,000 | — | Below the reporting threshold in November |
| d.example | — | 900 | The earlier observation is from September |

Summing every available value gives 20,000 in October and 13,500 in November, an apparent 32.5% drop. The two comparable sites grew from 12,000 to 12,600, up 5%. The 1,000 additional visits at a.example outweighed the 400 lost at b.example. With only two of four sites covered, recover November for c.example before drawing a conclusion about the full list.

## Best practices

- Keep estimates, first-party sessions and unique visitors in separate columns. A sum of visits can include the same person on multiple sites.
- Check the export's field definitions. For example, Vaneform pairs `global_visits` with `as_of_month`. A `no_data` row can still have a month. Use `recent_months` for dated history and compare `source_domain` with `normalized_domain` before grouping. [Bulk traffic field reference](https://vaneform.com/docs/api#bulk-traffic)
- Preserve the export date, source and reason for each excluded row so the next review can reproduce the comparison.
