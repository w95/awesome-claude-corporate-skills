---
name: parcel-cartonization-ppwr-audit
description: "Audit parcel shipping costs, 2027 UPS/FedEx 50-lb DIM/AHS-Dim surcharges, USPS Cubic tiers, pallet Ti-Hi layouts, and EU PPWR Article 24 <=50% empty-space compliance for procurement, 3PL, and e-commerce supply chain teams."
---

# Parcel Cartonization, DIM-Weight & EU PPWR Compliance Audit

## Overview

Use this skill when procurement, logistics, packaging engineering, or supply chain operations teams need to:
- Audit historical shipping orders against **UPS (Dec 21, 2026) and FedEx (Jan 18, 2027) 50-lb Additional Handling-Dimension (AHS-Dim)** surcharges and DIM-139 rate cliffs.
- Right-size a stock corrugated carton catalog (K-box Pareto optimization) to cut freight spend and corrugated waste.
- Verify **Regulation (EU) 2025/40 (PPWR) Article 24(3)** maximum 50% empty-space ratio compliance on grouped, transport, and e-commerce packaging.
- Plan zero-overhang 2D pallet Ti-Hi layouts for US GMA (`48x40 in`) or Euro EPAL (`1200x800 mm`) pallets.

## Workflow

### Step 1: Collect Clean SKU & Carton Inputs
Request or extract structured order and carton master data using exact integers (`mm`, `g`, `cents`) with all customer PII stripped:
1. **SKU Master:** `sku`, `length_mm`, `width_mm`, `height_mm` (primary sales-packaging bounding dimensions, or bare product dimensions if unpackaged), `weight_g`, `upright_only`, `fragile`.
2. **Stock Carton Catalog:** `box_id`, inner dimensions (`inner_l_mm`, `inner_w_mm`, `inner_h_mm`) for 3D containment, outer dimensions (`outer_l_mm`, `outer_w_mm`, `outer_h_mm`) for carrier rating, `tare_g`, `max_weight_g`, and `unit_cost_cents`.
3. **Carrier Contract Profile:** Carrier mix (UPS, FedEx, USPS, DHL, DPD, GLS, Royal Mail), negotiated discount `%` or DIM divisor, zone distribution, and residential vs. commercial split.

### Step 2: Apply Carrier Rounding & Tariff Rules
Always apply carrier-specific per-side inch rounding **before** sorting outer sides descending (`L >= W >= H`) and evaluating rate thresholds:

| Carrier Rule | Outer-Side Rounding | Key Tariff / Surcharge Thresholds |
|---|---|---|
| **UPS / FedEx Ground DIM-139** | Round each outer side **up** to next whole inch (`ceil(mm / 25.4)`) | `billable_lb = max(ceil(gross_lb), ceil((L * W * H) / 139))` |
| **UPS (Dec 21, 2026) & FedEx (Jan 18, 2027) AHS-Dim** | Whole-inch `ceil` per side | Triggered if `L > 48 in`, `W > 30 in`, `L + 2*(W + H) > 105 in`, or `L * W * H > 10368 in³` -> **50 lb min billable weight** + AHS surcharge |
| **USPS Ground Advantage Cubic** | Round each outer side **down** to nearest `0.25 in` | `cu_ft <= 1.00`, `L <= 18 in`, `gross_lb <= 20 lb` (tiers `0.1`–`1.0`; Priority Mail Cubic caps at `<= 0.50 cu ft`) |
| **EU PPWR Art. 24(3) Empty-Space Ratio** | Exact integer millimeters (`mm³`) | `empty_space_ratio <= 50%` (`2 * sales_packaging_vol >= inner_box_vol`); loose void fill (paper, air pillows, foam peanuts) counts strictly as empty space |

### Step 3: Evaluate Right-Sizing & Split-Carton Arbitrage
1. **Single-box audit:** Flag every shipment triggering AHS-Dim (`>10,368 in³` / `L > 48"` / `W > 30"` / `L+G > 105"`) or failing EU PPWR Art. 24 (`void_pct > 50%`).
2. **Multi-box split check:** For multi-item orders triggering AHS-Dim or USPS nonstandard surcharges (`>22 in` or `>2 cu ft`), compare single oversized carton landed cost vs. splitting into two compact cartons (`shipping + carton + dunnage + pick/pack labor`).
3. **K-box fleet selection:** Rank candidate stock cartons by total annual landed cost savings vs. SKU footprint coverage (typically `K = 4` to `K = 8` core cartons capture >85% of avoidable DIM waste).
4. **Pallet Ti-Hi verification:** Compute zero-overhang rectilinear and mixed-block layers on GMA (`1219x1016 mm`) or Euro EPAL (`1200x800 mm`), capping `Hi` by both `max_pallet_height_mm` and `max_pallet_weight_g`.

### Step 4: Verify Post-Solve Invariants Before Recommending Changes
Before presenting a revised box catalog or packing plan to warehouse operations, verify:
- **Item conservation:** Placed SKU quantities exactly equal input order lines.
- **Strict inner containment:** Every placement `(x, y, z, dx, dy, dz)` fits inside `(inner_l_mm, inner_w_mm, inner_h_mm)` with `dx, dy, dz > 0` matching an allowed permutation of the SKU dimensions (`dz == height_mm` if `upright_only=True`).
- **Zero 3D overlap:** No two placed items intersect on all three axes.
- **Weight & cost identity:** Gross carton weight `<= max_weight_g`, and `total_landed_cents == shipping_cents + carton_cents + dunnage_cents + handling_cents`.

## Templates

### Executive Packaging & Freight Audit Summary

```markdown
# Parcel Cartonization & Compliance Audit — [Warehouse / Region]

**Sample Period:** [YYYY-MM-DD to YYYY-MM-DD] | **Orders Audited:** [N] | **Carrier Mix:** [UPS / FedEx / USPS / DPD / DHL]

## 1. Headline Financial & Compliance Impact
| Metric | Current Baseline | Recommended K-Box Plan | Delta |
|---|---|---|---|
| Average Landed Cost / Order | $[X.XX] | $[X.XX] | -$[X.XX] (-[Y]%) |
| AHS-Dim 50-lb Surcharge Hits | [N] orders ([%]) | [N] orders ([%]) | -[N] orders |
| EU PPWR Art. 24 Violations (>50% void) | [N] orders ([%]) | [N] orders ([%]) | -[N] orders |
| Annualized Freight + Carton Savings | — | — | **$[XX,XXX]/yr** |

## 2. Top Surcharge & Empty-Space Drivers
1. **[Carton / SKU Family]:** Triggering `[L > 48" / >10,368 in³ / >50% void]` across `[N]` orders/month -> replace with `[New Carton LxWxH]` or split rule.
2. **[Carton / SKU Family]:** ...

## 3. Recommended Stock Box Catalog (K = [N])
| Box ID | Inner (mm) | Outer (in) | Unit Cost | Order Share | Max Void % |
|---|---|---|---|---|---|
| `BOX-S1` | `250x180x100` | `10x7x4` | `$0.42` | `28%` | `38%` |
| `BOX-M1` | `350x260x160` | `14x10x6` | `$0.68` | `41%` | `44%` |

## 4. Implementation & Carrier Negotiation Next Steps
- [ ] Update WMS cartonization master with verified inner/outer dimensions and tare weights.
- [ ] Run 2-week shadow audit against actual carrier invoices before retiring legacy boxes.
- [ ] Re-verify negotiated DIM divisor and AHS surcharge waivers at next carrier RFP.
```

## Best Practices

- **Never mix inner and outer carton dimensions:** Fit items against inner dimensions; rate DIM weight and surcharges against outer dimensions rounded per carrier rules.
- **Count void fill as empty space for EU shipments:** Under Regulation (EU) 2025/40 Art. 24(3), dunnage does not reduce measured empty space — only right-sized cartons or tighter multi-item consolidation achieve compliance.
- **Model negotiated discounts honestly:** Retail published tables overstate enterprise savings; always apply actual `carrier_discount_pct` and contract AHS concessions when building procurement business cases.
- **Keep legal boundaries clear:** Geometric empty-space calculations check Article 24(3) technical thresholds and should be paired with formal compliance sign-off where exemptions apply.

## Optional Reference Tooling

For teams automating large-scale order CSV audits instead of running manual spreadsheet checks:
- **Open-source bin-packing libraries:** `dvdoug/BoxPacker` (PHP), `skjolber/3d-bin-container-packing` (Java), `enzoruiz/3dbinpacking` (Python).
- **Deterministic CLI & Remote MCP references:** Open-source MIT audit scripts ([`eu-ppwr-art24-empty-space-audit`](https://github.com/bittee/eu-ppwr-art24-empty-space-audit), [`ups-2027-50lb-ahs-cliff-benchmark`](https://github.com/bittee/ups-2027-50lb-ahs-cliff-benchmark)) and optional hosted PackOpt MCP/OpenAPI solver ([`bittee/packopt-mcp`](https://github.com/bittee/packopt-mcp)). Always strip PII and verify data-egress policies before calling external APIs.
