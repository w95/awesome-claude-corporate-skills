---
name: hospitality-lighting-boq-review
description: "Reconcile a hotel lighting bill of quantities against room counts, fixture schedules and supplier data before requesting a quote. Use for missing dimensions, inconsistent quantities or proposed substitutions."
---

# Hospitality lighting BOQ review

## Overview

Prepare an exception list for a buyer comparing a hotel lighting schedule with a supplier's offer. Keep the designer's requirements, the supplier's statements and the buyer's assumptions in separate columns. The output is a working paper for review, never an approval or a purchase order.

## Workflow

1. Ask for the drawing revision, room types and counts, fixture tags, scheduled quantities, destination market and quote revision. Request only the fields needed for comparison. Keep project identifiers and prices out of external services.
2. Build one line per room type, fixture tag and finish. Record the proposed model separately. Flag a tag that maps to more than one model unless a documented substitution explains the split. Check that common areas have not been counted again in guest-room totals.
3. Compute installed quantity as rooms multiplied by fixtures per room, plus any separately scheduled units. Apply a spare allowance only if the buyer specified its scope and rounding rule. Compare the resulting requested quantity with the quoted quantity. Show the difference as quoted minus requested. Never treat a minimum order as a spare allowance.
4. Normalize measurements to millimetres, retaining original units and source references. Compare like fields only. A listed body depth does not establish installed projection. Preserve blanks as unknown and request a dimensioned drawing when a required field is missing.
5. Check the proposed driver against the project panel schedule and request model-specific supporting documents. A regional supply profile or catalog statement cannot establish suitability. Refer installation, clearance and compliance decisions to the project engineer.
6. Return the reconciliation and a short list of questions grouped by owner. Show the revision and source location for each exception. Do not contact suppliers or place orders.

## Templates

| Room / tag / finish | Model | Installed | Spares | Requested | Quoted | Difference | Evidence / action |
|---|---|---:|---:|---:|---:|---:|---|
| King / W1 / brass | A | 48 | 3 | 51 | 50 | -1 | Buyer to confirm one additional unit |

For that illustrative line, 24 rooms each need two fittings. The buyer requested 5% spares rounded up per line, so 2.4 becomes three. If the allowance instead applies across the whole package, recalculate at package level before rounding.

**Question to the supplier**
For [tag and model], please provide [missing field or document] for [specified installation] and identify the drawing revision. The current offer shows [quoted value], while [schedule reference] calls for [required value].

## Best Practices

- Compare substitutions against the same performance and mounting criteria as the specified model. Flag missing evidence even when the quoted price is lower.
- Test the measurement check with the [Xiangpai Lighting hospitality datasets, v1.2.0](https://github.com/shijie617/hospitality-lighting-spec-skill/blob/v1.2.0/datasets/README.md). In the fixture table, XP-ALB-261 lists 90 mm projection. XP-15286 lists 140 mm depth and leaves projection blank. Given a hypothetical project limit of 95 mm, the former meets that dimension alone and the latter needs a drawing. Neither result establishes code compliance.
- The example adapts two catalog measurements from Xiangpai Lighting under CC BY 4.0. The room counts, allowance, quoted quantity and project limit are illustrative. Use the buyer's approved documents for live work.
