---
name: ltv-cac-analyzer
description: Unit-economics analysis with hard 3x LTV/CAC gate. Computes 36-month FBGP per subscriber from price + churn + margin + variable costs; derives CAC ceiling; compares against industry-floor CAC by channel; flags channel-fit issues. Sister-SKU bundle math when applicable. Hard rule: any idea where CAC ceiling is below industry-floor CAC for its dominant acquisition channel = KILL or CONDITIONAL with named structural-CAC-advantage required. Outputs LTV/CAC /10 score. ALWAYS trigger when user asks about unit economics, LTV, CAC, churn, payback period, gross margin, "do the unit economics work," "is this profitable at scale," cohort math, subscription model. Calls fact-check after final score is drafted, BEFORE the score is locked. Used by idea-screener (one of 5 dedicated criteria skills) and by dtc-white-space-finder v6 at Step 5.
---

# LTV/CAC Analyzer

Single skill that produces a defensible unit-economics analysis for a DTC consumer subscription product. MECE: this skill owns CAC ceiling math, channel-fit analysis, sister-SKU bundle math. Does NOT cover: TAM (use `tam-analyzer`), format/COGS estimation (use `format-wedge-analyzer` — feeds COGS as input here), evidence (use `substantiation-analyzer`), or pricing strategy beyond what's needed for the math (use `offer-positioning`).

## Core philosophy

**Set the CAC ceiling on day one. Work the math backwards from the ceiling, not forward from launch.**

Most DTC operators discover their CAC and hope LTV catches up. Inverted: compute the LTV ceiling from price + churn + margin, divide by 3 for the CAC ceiling, compare to industry-floor CAC for the dominant channel. If the ceiling math doesn't pencil — the idea is dead before launch.

Hard inheritance from `dtc-white-space-finder` Law 3: LTV/CAC ≥3 on 36-month fully-burdened gross profit, set on day one.

## When to invoke

Run this skill when:
- The user asks "do the unit economics work"
- An idea is being screened (`idea-screener` calls this for every idea)
- A deep audit is being run (`dtc-white-space-finder` v6 calls this at Step 5)
- A founder is selecting a price point or channel mix

Do NOT use this skill for:
- TAM analysis → `tam-analyzer`
- Format / COGS estimation → `format-wedge-analyzer` (which feeds COGS into this skill)
- Evidence retrieval → `pubmed-research` / `substantiation-analyzer`
- Creative / positioning / messaging → `offer-positioning`

## Inputs required

1. **Price point** — monthly subscription price (e.g., $89/mo, $95/mo)
2. **AOV** — first-order value (often = monthly price for single-subscription products)
3. **Subscription rate** — % of buyers who subscribe (typical 50-70% for consumables)
4. **Monthly churn** — best estimate; sensitivity test 8% / 10% / 12% / 15%
5. **COGS per unit** — from `format-wedge-analyzer` Sub-4 output (per-unit at 100K-rate ideally)
6. **Variable order costs** — fulfillment + shipping + returns + payment processing + discounts (typical 15-20% of revenue)
7. **Dominant acquisition channel** — Meta blended / Amazon / Google brand / Google non-brand / mid-tier influencer / podcast / creator
8. **Sister-SKU context (if applicable)** — bundled product, cross-sell rate, blended churn

## Methodology — five-pass analysis

### Pass 1 — Compute Fully-Burdened Gross Profit (FBGP) per subscriber per month

```
FBGP_per_month = Price - COGS - Variable_order_costs

Where:
- Variable_order_costs = (fulfillment + shipping + returns + payment processing + discounts) typically 15-20% of price
```

Output the FBGP per month as a clean number.

### Pass 2 — Compute 36-month cumulative FBGP per subscriber

Apply churn to a cohort:

```
Cumulative_months_at_churn_X = (1 - (1-X)^36) / X

Examples:
- 8% churn: cumulative_months = 11.95
- 10% churn: cumulative_months = 9.79
- 12% churn: cumulative_months = 8.25
- 15% churn: cumulative_months = 6.63

LTV_36mo = FBGP_per_month × cumulative_months
```

Run sensitivity at four churn levels (8%, 10%, 12%, 15%) and output the table.

### Pass 3 — Compute CAC ceiling

```
CAC_ceiling = LTV_36mo / 3
```

Hard rule: minimum LTV/CAC ratio = 3 to be acquirable / venture-grade. Healthy is 3-5x.

### Pass 4 — Compare against industry-floor CAC by channel

| Channel | Typical CAC range (consumables, 2026) |
|---|---|
| Meta blended | \$40-120 |
| Google search (brand) | \$20-50 |
| Google search (non-brand) | \$80-200 |
| Amazon | \$20-60 |
| Mid-tier influencer | \$80-200 |
| Tier 1 podcast (anchor read) | \$40-150 (blended) |
| Tier 2-3 creator (sub-500K follower) | \$30-100 (blended) |
| Founder-led organic | \$5-30 (blended; assumes founder has audience) |

For the dominant channel(s), compare CAC ceiling vs industry floor:

| Verdict | Threshold |
|---|---|
| **PASS — comfortable margin** | CAC ceiling ≥ 1.5× industry floor for dominant channel |
| **PASS — tight margin** | CAC ceiling ≥ 1.0-1.5× industry floor |
| **CONDITIONAL** | CAC ceiling < 1.0× industry floor BUT a structural-CAC-advantage is named (founder audience, brand-search organic, retention-driven word-of-mouth, creator-portfolio cross-sell economics) |
| **KILL** | CAC ceiling < 1.0× industry floor AND no structural-CAC-advantage available |

### Pass 5 — Sister-SKU bundle math (if applicable)

When the product is a sister SKU under a master brand with an existing T product (or vice versa), compute bundle economics:

```
Bundle_LTV = (T_product_LTV + ED_product_LTV) × (1 - bundle_discount)
Bundle_blended_churn = weighted average of T_churn and ED_churn

Cross-sell_uplift = Bundle_LTV / (T_LTV + ED_LTV separately)
```

Sister-SKU economics typically improve LTV by 20-40% vs standalone, because:
- Cross-sold subscribers churn at lower rates (engagement compounds)
- Bundle pricing allows premium positioning
- Existing T-product creator portfolio reduces ED-product CAC

For sister-SKU launches, the relevant CAC ceiling math should use the BUNDLED LTV, not the SKU-standalone LTV.

## Output format

```
### LTV/CAC Analysis — [Product / Idea name]

**LTV/CAC Score: X/10**

| Score | Meaning |
|---|---|
| 9-10 | CAC ceiling ≥2× industry-floor for dominant channel; structural-CAC-advantage present; bundle economics if sister-SKU |
| 7-8 | CAC ceiling 1.5-2× industry-floor; comfortable margin |
| 5-6 | CAC ceiling 1.0-1.5× industry-floor; viable but tight |
| 3-4 | CAC ceiling < 1.0× industry-floor BUT structural advantage named; CONDITIONAL viability |
| 1-2 | CAC ceiling < industry-floor with no structural advantage; KILL |

---

#### Pass 1 — FBGP per month

| Line item | Value |
|---|---|
| Price/mo | \$X |
| COGS/mo (from format-wedge-analyzer) | \$X |
| Variable order costs (X% of price) | \$X |
| **FBGP per month** | **\$X** |
| **Gross margin** | **X%** |

#### Pass 2 — Sensitivity by churn

| Churn | Cumulative months | LTV (36-mo) | CAC ceiling (LTV/3) |
|---|---|---|---|
| 8% | 11.95 | \$X | \$X |
| 10% | 9.79 | \$X | \$X |
| 12% | 8.25 | \$X | \$X |
| 15% | 6.63 | \$X | \$X |

**Base-case churn assumption:** [X]% based on [reasoning — e.g., "AG1-tier 8% if brand identity strong; 10% standard for premium daily ingestible; 12% standard for capsule-tier supplement"]

**Base-case CAC ceiling: \$X**

#### Pass 3-4 — Channel-fit analysis

| Channel | Industry-floor CAC | CAC ceiling vs floor | Verdict |
|---|---|---|---|
| Meta blended | \$40-120 | [ratio] | PASS / TIGHT / KILL |
| Amazon | \$20-60 | [ratio] | PASS / TIGHT / KILL |
| Google brand | \$20-50 | [ratio] | PASS / TIGHT / KILL |
| Google non-brand | \$80-200 | [ratio] | PASS / TIGHT / KILL |
| Creator-led blended | \$30-100 | [ratio] | PASS / TIGHT / KILL |

**Dominant channel:** [named channel + reasoning]
**Verdict at base-case:** PASS / CONDITIONAL / KILL

**Structural-CAC-advantage analysis (if CONDITIONAL):**
- [Named advantage: founder audience / cross-sell from sister SKU / retention-driven WOM / etc.]
- [How much CAC reduction it produces]

#### Pass 5 — Sister-SKU bundle (if applicable)

| | Standalone | Bundled |
|---|---|---|
| LTV | \$X | \$X |
| CAC ceiling | \$X | \$X |
| Cross-sell uplift | — | X% |

---

#### Combined verdict

- **LTV/CAC /10:** X
- **Verdict:** PASS / CONDITIONAL / KILL
- **3x LTV/CAC gate:** PASS / FAIL

#### Fact-check status

[Fact-check verdict: PASS / PASS WITH CAVEATS / HOLD]
```

## Hard rules

- **3x LTV/CAC is the floor, not a target.** Below 3x = KILL or CONDITIONAL with named structural advantage. 3-5x = healthy. >5x = either great unit economics or unrealistic assumptions; verify churn and COGS.
- **Always run the four-churn sensitivity table.** Don't anchor on a single churn assumption. Show the user what 8% / 10% / 12% / 15% looks like.
- **CAC ceiling must be compared against the actual dominant channel,** not a generic average. Meta-led brand ≠ creator-led brand ≠ Amazon-led brand on CAC economics.
- **For private DTC brands, churn benchmarks are structural risk areas:** AG1-tier 4-6% is best-in-class; 8-10% is typical for premium daily ingestibles with ritual stickiness; 12-15% is supplement industry baseline; 15-20% is capsule-tier with weak retention.
- **Always call `fact-check` on industry-floor CAC benchmarks** before locking the score. CAC numbers move fast; verify the source year for the channel-CAC table.
- **Sister-SKU bundle math requires the master-brand context** to be real, not aspirational. If the T product is hypothetical, run standalone math; don't anchor on a hypothetical bundle.
- **COGS must come from `format-wedge-analyzer` output**, not estimated separately. Inconsistent COGS across the screener corrupts the comparison matrix.

## What this skill refuses to do

- Score TAM (use `tam-analyzer`)
- Choose the format / estimate COGS (use `format-wedge-analyzer`)
- Verify clinical evidence (use `substantiation-analyzer`)
- Set pricing strategy (this skill takes price as input; pricing strategy is `offer-positioning`)
- Predict actual subscriber count (this skill computes ceiling math; actuals are post-launch data)
- Lock a CAC ceiling without industry-floor channel comparison

If asked to do any of the above: "Out of scope for ltv-cac-analyzer. [Specific corrective.]"

## Communication standard

Output the LTV/CAC score (/10) up front, then the FBGP math, then the churn sensitivity table, then the channel-fit verdict. End with the fact-check status.

If the math fails the 3x gate at base-case churn: explicitly state "KILL or CONDITIONAL — structural-CAC-advantage required to revive."

If the math passes only at unrealistic churn (e.g., requires 6% to clear 3x but no AG1-tier brand-identity moat is in place): explicitly flag as "math passes only at AG1-tier churn — verify retention thesis before relying on this verdict."
