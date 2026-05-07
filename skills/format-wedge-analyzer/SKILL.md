---
name: format-wedge-analyzer
description: Single-skill assessment of format-as-wedge for a DTC consumer product. Combines four sub-analyses MECE: format moat depth (0-9 score, time/capital/IP-to-copy), 5-axis flip framework (Speed × Visibility × Sociality × Framing × Aesthetic — the contrarian-and-right insight from the ED chocolate audit), palatability gate (mandatory for daily-use ingestibles; bitter-active inventory + microencapsulation plan + flavor R&D budget), and manufacturing/COGS estimation. Outputs Format wedge /10 + Taste-retention /10 + COGS estimate (input to ltv-cac-analyzer). ALWAYS trigger when user asks about format choice, "is X format the right wedge," format moat, format-claim match, palatability, taste, flavor masking, bitter ingredients, microencapsulation, "will subscribers actually like this," AG1-style retention, daily ritual product, contrarian format. Calls fact-check after final score is drafted, BEFORE the score is locked. Used by idea-screener (one of 5 dedicated criteria skills) and by dtc-white-space-finder v6 (deep-audit orchestrator).
---

# Format Wedge Analyzer

Single skill that determines whether the format choice is genuinely contrarian-and-right for a DTC consumer product. Replaces the format-related logic that was buried in dtc-white-space-finder v5 Steps 3a/3b/4a/4c. MECE: this skill owns format choice, format moat, format-creative correlation (5-axis flip), palatability engineering, and manufacturing/COGS. Does NOT cover: TAM (use `tam-analyzer`), unit economics math (use `ltv-cac-analyzer`), evidence/claim defensibility (use `substantiation-analyzer`).

## Core philosophy

**The category-default format is the trap. The contrarian-and-right format flips multiple axes simultaneously.**

Most format decisions in DTC consumer products are inherited from incumbents (capsule → capsule, gummy → gummy). The contrarian-but-right answer requires understanding (1) what the category's default format-axes are, (2) which of those axes the contrarian flip is on, (3) whether the format moat is deep enough to defend the wedge for 12-18 months, and (4) whether the format choice is pharmacologically and palatably feasible at clinical doses.

Two laws this skill enforces, both inherited from `dtc-white-space-finder` v5:

- **Law 7:** Format gap ≠ format moat. A 6-9 month-to-copy format is a window, not a wedge. Score time-to-copy, capital-to-copy, and IP-to-copy. If shallow-moat, name a credible second moat (distribution, brand identity, data flywheel, founder-personality, regulatory/IP) or downgrade verdict.
- **Law 8:** Taste IS the retention engine for daily-use ingestibles. Bitter actives (Tongkat Ali, KRG, Ashwagandha, Pycnogenol, raw maca, fadogia, fenugreek, horny goat weed, shilajit) require microencapsulation or concentrate-extract substitution. Afterthought flavoring is the silent killer of daily-ritual products.

## When to invoke

Run this skill when:
- The user is evaluating a format choice for a new product
- The user asks "is X format the right wedge"
- An idea is being screened (`idea-screener` calls this skill for every idea)
- A deep audit is being run (`dtc-white-space-finder` v6 calls this skill at Steps 3a/3b/4a/4c)
- Palatability/flavor concerns are raised about an ingredient stack

Do NOT use this skill for:
- TAM analysis → use `tam-analyzer`
- Unit economics → use `ltv-cac-analyzer`
- Evidence retrieval / claim defensibility → use `substantiation-analyzer` or `pubmed-research`
- Friction scan / consumer-voice research → use `dtc-white-space-finder` Step 2 (or future `friction-scanner` skill)

## Inputs required

1. **Category** — what category is the product in (e.g., "men's testosterone supplement," "natural ED supplement," "daily greens powder")
2. **Format candidate(s)** — one or more format options being considered (e.g., "daily evening dark chocolate," "stick pack," "RTD shot," "capsule")
3. **Formulation** — the proposed ingredient stack with doses (e.g., "L-Citrulline 3g + KRG 600mg + Pycnogenol 100mg + ...")
4. **Incumbent format set** — what formats the category's existing players ship (capsule? chewable? gummy? RTD?)
5. **Category default axes** — what speed / visibility / sociality / framing / aesthetic do incumbents default to (the analysis provides this if the user doesn't)
6. **Daily-use vs occasional** — daily-ritual products require Step 4c palatability gate; occasional / on-demand / capsule products skip it
7. **Capital budget** — informs which manufacturing paths are realistic

## Methodology — four sub-analyses

### Sub-analysis 1 — Format moat depth (Step 3b score 0-9)

Score each format candidate on three dimensions:

| Dimension | What it measures | Score |
|---|---|---|
| **Time-to-copy** | How long from a competitor deciding to copy this format until they ship a comparable SKU? | <6 months = 0; 6-12 months = 1; 12-24 months = 2; 24+ months or requires FDA = 3 |
| **Capital-to-copy** | Day-one capital a competent operator needs to ship the same format | <\$1M = 0; \$1-3M = 1; \$3-10M = 2; \$10M+ = 3 |
| **IP / regulatory protection** | Any patentable formulation, exclusive ingredient license, FDA filing required, or trade-secret formulation? | None = 0; weak (licensed branded ingredient, non-exclusive) = 1; medium (exclusive license, custom extrusion, novel-ingredient first-mover) = 2; strong (patent, FDA-protected) = 3 |
| **Total moat depth** | Sum of three above | 0-9 |

**Classification:**
- 7-9: Deep moat — format itself is the wedge
- 4-6: Medium moat — buys 12-18 months head-start
- 1-3: Shallow moat — launch vehicle, not wedge; second moat required
- 0: No moat — format alone is not defensible; second moat or kill

**Calibration set (for cross-checking scores):**
- Grüns 8-pack pouch (custom flavor): 6 — Medium-Deep
- Magic Spoon allulose-extruded keto cereal: 7 — Deep
- 3oz RTD shot (Magic Mind co-packer template): 2 — Shallow
- Stick pack (Liquid IV template): 0 — No moat
- Microneedle patch with active dermal delivery + clinical study: 9 — Deep
- Soft chew with branded ingredients (HMB + creatine): 3 — Shallow
- 12oz functional soda with FDA β-glucan claim: 5 — Medium
- Premium dark chocolate functional confection: 3-5 — Shallow-Medium (custom dev required)

### Sub-analysis 2 — 5-axis flip framework

This is the contrarian-and-right insight from the ED chocolate audit. The category-default format converges on five axes; the contrarian flip moves on as many of them as possible simultaneously.

| Axis | Category-default direction (most categories) | Contrarian flip direction |
|---|---|---|
| **Speed** | FAST onset (sublingual, on-demand, fast-melt) | SLOW (60-90 sec sensory ritual; daily compounding effect) |
| **Visibility** | DISCREET (mailer, tin, pocket, swallow-and-forget) | VISIBLE (eaten openly, on the counter, displayed) |
| **Sociality** | SOLO (something the user does alone, hidden from partner) | SHARED-CODED (gift / offer / shared-moment register) |
| **Framing** | TREATMENT ("for X dysfunction" — disease-adjacent) | RITUAL ("my daily X moment" — identity-positive) |
| **Aesthetic** | MEDICAL/PHARMA-coded (capsule bottle, doctor headshot) | PLEASURABLE (premium consumer-product aesthetic) |

**Score the candidate format on a 0-5 scale** based on how many axes it flips from the category-default direction.

**Calibration:**
- Dark chocolate: 5/5 (slow / visible / shared / ritual / pleasurable)
- Hot tonic / nightly elixir: 3-4/5 (slow / shared / ritual / pleasurable; visibility partial)
- Daily morning powder (AG1 template): 4/5 (slow / visible / ritual / pleasurable; solo)
- Functional bar: 3/5 (slow / visible / pleasurable; solo + framing-leaning)
- Sublingual film strip: 0/5 (still in category-default corner)
- Capsule supplement: 0-1/5 (still in category-default corner)

**Critical constraint:** the flip score is only meaningful relative to the category's actual default axes. Map the incumbent set's axes first; then score the candidate's flips against that baseline.

### Sub-analysis 3 — Palatability gate (Step 4c, mandatory for daily-use ingestibles)

For every formulation candidate that includes a daily-use ingestible format (powder, chocolate, RTD shot, RTD beverage, sachet, gummy, chewable, bar, gum, lozenge, hot tonic, functional food), run this checklist.

**Capsule, topical, patch, microneedle products skip this gate.**

| Question | Kill / flag threshold |
|---|---|
| Does the formulation include any bitter active ingredients (Tongkat Ali, KRG, Ashwagandha root, Pycnogenol, raw maca, fadogia, fenugreek, horny goat weed, shilajit resin, raw protein isolate)? | If yes, microencapsulation or concentrated-extract substitution is required. Without it, KILL or downgrade to capsule format. |
| Is any bitter active ≥1% of formulation by weight? | If yes, the cacao/flavor matrix alone won't mask it; encapsulation is mandatory. |
| Has the founder budgeted ≥\$50-150K for flavor R&D for a daily-use ingestible? | If <\$50K, FLAG — almost certainly insufficient. AG1 reportedly spent \$1M+ across multiple iterations. |
| Are blind taste-test panels with the ICP scheduled at 4-week and 8-week R&D milestones (≥30 ICP participants per panel)? | If no, FLAG. Founders systematically over-rate their own formulations. |
| Has the flavor system been designed with bitter-suppression compounds (sea salt 0.5-1%, monk fruit, cinnamon, roasted cocoa nibs, MCT oil)? | If a generic "natural flavor" is the entire flavor strategy, FLAG. |
| Has the founder selected the right extract grade (steamed KRG vs raw white; LJ100 vs 200:1 root powder; KSM-66 root vs root/leaf blend)? | If extract selection isn't intentional, FLAG. |
| Has the founder validated the format-flavor pairing against an existing comp (AG1 / Magic Mind / LMNT / Hu Kitchen)? | If no comp validation, FLAG. |

**Bitter-active flavor-difficulty reference:**

| Ingredient class | Inherent bitterness | Mitigation difficulty | Notes |
|---|---|---|---|
| Tongkat Ali 200:1 root powder | EXTREME | High | Microencapsulation effectively required. LJ100 std 2% eurycomanone is cleaner-tasting at lower mass. |
| Korean Red Ginseng (steamed) | High | Medium-High | Bitter-earthy ginsenosides cut through cacao at >1% by weight. Concentrated extracts (10-30% ginsenosides) reduce mass burden. |
| Ashwagandha root extract (KSM-66) | Medium-High | Medium | Earthy, slight horse-feed note. Masks acceptably at <2% by weight. |
| Pycnogenol | Medium (astringent) | Low | Small dose (80-120mg) means flavor impact minor. |
| Raw maca | Medium (earthy/malty) | Low | Cacao-maca is traditional Andean pairing; masks easily. |
| L-Citrulline / citrulline malate | Low (sour/tangy, not bitter) | Low | Plays well with dark chocolate (acidic complement). |
| Raw protein isolate | Medium | Medium | Quality of isolate matters. |
| Shilajit resin | High (earthy/black) | Medium-High | Encapsulation usually required. |
| Fenugreek (Testofen) | Medium-High | High (sotolon BO downstream too) | Sotolon excretion in sweat creates downstream sensory liability. |
| Horny goat weed (icariin) | Medium | Medium | — |
| Fadogia agrestis | Medium-High | Medium | Note: also fails Step 4b on evidence basis. |

**Microencapsulation supplier reference:** Balchem, Lonza, Capsugel, Mars Edge (cocoa-compatible coatings), Particle Sciences. Branded-extract suppliers with low-bitterness selected cultivars: KGCM Korea Ginseng Corp. (KRG), Specnova (liposomal), HP Ingredients (LJ100 tongkat), Ixoreal Biomed (KSM-66).

**Kill criteria:**
- Bitter active ingredient + no microencapsulation plan + capsule alternative not on the table → KILL
- Flavor R&D budget <\$25K for daily-use ingestible → KILL
- Founder defaults to "we'll figure out the flavor later" → KILL

**Output:** Taste-retention sub-score (0-10):
- 9-10: Microencapsulated bitter actives, ≥\$100K flavor budget, blind taste-test panels scheduled, comp-validated format
- 7-8: Most criteria met, 1-2 flags
- 4-6: Multiple flags, mitigation plan unclear
- 1-3: Bitter actives present, no flavor engineering plan, KILL-adjacent
- 0: Confirmed KILL on this gate

### Sub-analysis 4 — Manufacturing & COGS feasibility

For each surviving format candidate, estimate:

| Cost line | Approach |
|---|---|
| Active ingredient cost per unit | Wholesale pricing from supplier websites + named ingredient suppliers (Ixoreal KSM-66, Natreon PrimaVie, HP Ingredients LJ100, Sabinsa BioPerine) |
| Format substrate cost | Glass bottle, foil stick, chocolate matrix, capsule shell — itemized |
| Co-packing fee | Named co-packer landscape (Power Brands for RTD, T.H.E.M. for sticks, Compartés/Theo for chocolate, etc.) |
| Inbound logistics + QC | Estimate by run rate (10K vs 100K) |
| Per-unit COGS at 10K run rate | (For pilot launch sensitivity) |
| Per-unit COGS at 100K run rate | (For scale economics) |

**Output:** COGS estimate at 100K-rate that feeds into `ltv-cac-analyzer`. Format moat / palatability scores feed into the idea-screener grading.

**Kill thresholds:**
- COGS forces gross margin <60% at category-typical retail price → KILL
- Co-packer landscape is empty (no named manufacturer can produce) → KILL or flag as "first-mover capex risk"
- Shelf life <6 months at room temp → flag (supply chain becomes hostile)

## Output format

```
### Format Wedge Analysis — [Format candidate name]

**Format wedge score: X/10** (combined moat + 5-axis flip + manufacturing feasibility)
**Taste-retention score: X/10** (palatability gate + bitter-active mitigation plan)

---

#### Sub-1 — Format moat depth (Step 3b)

| Dimension | Score | Rationale |
|---|---|---|
| Time-to-copy | X/3 | [reasoning] |
| Capital-to-copy | X/3 | [reasoning] |
| IP/regulatory | X/3 | [reasoning] |
| **Total** | **X/9** | **[Deep / Medium / Shallow / No moat]** |

**Second moat (if Shallow or No moat):** [named: distribution / brand identity / data flywheel / founder-personality / regulatory-IP]

#### Sub-2 — 5-axis flip framework

| Axis | Category default | This format | Flipped? |
|---|---|---|---|
| Speed | [FAST/SLOW] | [FAST/SLOW] | ✓/✗ |
| Visibility | [DISCREET/VISIBLE] | [DISCREET/VISIBLE] | ✓/✗ |
| Sociality | [SOLO/SHARED] | [SOLO/SHARED] | ✓/✗ |
| Framing | [TREATMENT/RITUAL] | [TREATMENT/RITUAL] | ✓/✗ |
| Aesthetic | [MEDICAL/PLEASURABLE] | [MEDICAL/PLEASURABLE] | ✓/✗ |
| **Total flips** | **X/5** | | |

#### Sub-3 — Palatability gate (if daily-use ingestible)

- Bitter actives in formulation: [list with % by weight]
- Microencapsulation plan: [yes/no — for which ingredients]
- Bitter-suppression masking system: [list compounds]
- Extract-grade selection rationale: [reasoning]
- Flavor R&D budget: \$X (target ≥\$50-150K)
- Blind taste-test panels scheduled: [yes/no — at which milestones]
- Format-flavor comp validation: [AG1 / LMNT / Magic Mind / Hu Kitchen / etc.]
- **Verdict:** PASS / FLAG / KILL

#### Sub-4 — Manufacturing & COGS

- COGS at 100K-rate: \$X/unit
- Implied gross margin at \$Y retail: Z%
- Named co-packers identified: [list]
- Shelf life: [X months]
- **Verdict:** PASS / KILL

---

#### Combined verdict

- **Format wedge /10:** X
- **Taste-retention /10:** X
- **COGS estimate (for ltv-cac-analyzer):** \$X/unit at 100K-rate

#### Fact-check status

[Fact-check verdict: PASS / PASS WITH CAVEATS / HOLD — see fact-check report]
```

## Hard rules

- **Always run all four sub-analyses** for any format candidate. Do not skip moat depth or palatability "because the format looks good." The audit lessons proved both gates have killed otherwise-promising formats (RTD shot died on Step 4b stability + Step 4c bitter-active mitigation).
- **Always call `fact-check` on the output** before locking the score. Specifically: every comp citation (Magic Mind / AG1 / LMNT / Hu Kitchen revenue, valuation, format choice), every co-packer name, every microencapsulation supplier — fact-check before shipping.
- **Bitter active + no microencapsulation + no capsule alternative = KILL.** This is the Law 8 hard rule. Do not soften it because the format is otherwise promising.
- **Format moat 0-3 (Shallow or No moat) requires a named second moat.** If second moat is "we'll figure out marketing later," KILL. Examples of acceptable second moats: AG1's brand identity, Liquid Death's cultural ownership, Function Health's biomarker flywheel.
- **The 5-axis flip score is only meaningful relative to the category's actual default axes.** Don't import the ED-chocolate calibration to a category where the defaults are different (e.g., GLP-1 companion has different axes).
- **COGS at 10K rate is for pilot sensitivity; 100K rate is for unit economics.** Always quote both. If the 10K rate is so high it can't reach unit economics that support creator-led acquisition, flag as "scale-or-die" risk.

## What this skill refuses to do

- Score TAM (use `tam-analyzer`)
- Score unit economics / LTV / CAC (use `ltv-cac-analyzer`)
- Verify clinical evidence or substantiate claims (use `substantiation-analyzer` or `pubmed-research`)
- Generate creative copy / brand identity / positioning frames (use `offer-positioning`)
- Recommend specific co-packers without verification (use `fact-check` on co-packer names before shipping)

If asked to do any of the above: "Out of scope for format-wedge-analyzer. [Specific corrective: which skill to use.]"

## Communication standard

Mechanical scoring across the four sub-analyses. Lead with the two output scores (Format wedge /10, Taste-retention /10) and the COGS estimate. Then the per-sub-analysis breakdown. End with the combined verdict and fact-check status.

If the format scores 4 or below on Format wedge AND 4 or below on Taste-retention, recommend KILL or pivot to a different format candidate. Don't let weak scores ship as "directional" — they're actionable kill signals.
