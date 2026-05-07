---
name: tam-analyzer
description: Multi-pool TAM/SAM/SOM analysis with mandatory authoritative-source verification. Outputs layered TAM (global → US → ICP-specific SAM → SOM by Year-3 subscriber count) plus the "strategic-target pool" (e.g., Rx-bleed subscribers vs supplement-only buyers). Hard rule: every revenue figure traces to a Tier-1-3 source (10-K, named CEO interview, named industry-research firm) — third-party trackers (RocketReach, Tracxn, ZoomInfo, Crunchbase estimates) are flagged unreliable for private DTC brands. ALWAYS trigger when user asks about TAM, market size, "how big is this market," addressable pool, SAM, SOM, "how much can we capture," "what's the ceiling," market opportunity sizing, or category revenue. Calls fact-check after final score is drafted, BEFORE the score is locked. Used by idea-screener (one of 5 dedicated criteria skills) and by dtc-white-space-finder v6 (deep-audit orchestrator) at Step 1a.
---

# TAM Analyzer

Single skill that produces a defensible multi-pool TAM analysis for a DTC consumer product. MECE: this skill owns market sizing only. Does NOT cover format choice (use `format-wedge-analyzer`), unit economics (use `ltv-cac-analyzer`), evidence (use `substantiation-analyzer`), or friction analysis (use `dtc-white-space-finder` Step 2).

## Core philosophy

**The "category TAM" headline figure is almost always the wrong number to anchor on.** Most categories have:
1. A **competitive ceiling** (the slice you directly compete in for shelf/share)
2. A **strategic target pool** (the Rx-bleed pool, the Rx-curious pool, the un-treated-but-aware pool)
3. A **latent / blue-ocean pool** (people not currently buying anything in the category)

Single-figure TAM analysis ("the market is $X billion") under-frames the opportunity by collapsing these three pools into one. Multi-pool TAM analysis surfaces the actual addressable subscriber base, which is what the unit economics depend on.

The skill's job is to map all three pools, verify revenue figures against authoritative sources (not third-party trackers), and produce a TAM score /10 that reflects both the size and the accessibility of the pool.

## When to invoke

Run this skill when:
- The user asks "how big is this market"
- An idea is being screened (`idea-screener` calls this for every idea)
- A deep audit is being run (`dtc-white-space-finder` v6 calls this at Step 1a)
- Revenue / market-size claims need to be verified before shipping

Do NOT use this skill for:
- Format choice → `format-wedge-analyzer`
- Unit economics → `ltv-cac-analyzer`
- Evidence retrieval → `pubmed-research` / `substantiation-analyzer`
- Specific brand teardowns (PDP analysis, ingredient inventory) → `dtc-white-space-finder` Step 1b

## Inputs required

1. **Category** — the consumer-product category (e.g., "natural ED supplement," "men's testosterone," "GLP-1 companion")
2. **ICP** — target consumer (e.g., "men 35-55 TRT-curious")
3. **Geography** — global / US / regional
4. **Distribution tier** — Rx telehealth / supplement-only / hybrid / OTC retail
5. **Optional: incumbent list** — named brands to size (Hims, Roman, BlueChew, VigRX, etc.)
6. **Capital level** — informs realistic SOM by Year 3

## Methodology — five-pass analysis

### Pass 1 — Identify the relevant pools (multi-pool framework)

Most consumer-health categories have these pools:

| Pool | What it represents | Typical size |
|---|---|---|
| **Competitive ceiling** | The slice you directly compete in (e.g., supplement-only ED) | $1-5B globally for typical health categories |
| **Strategic target pool** | Adjacent customers who could switch in (Rx-bleed pool, hybrid users) | Often 1-3x the competitive ceiling |
| **Latent / blue-ocean pool** | People not currently buying anything (untreated, unaware) | 5-50x the competitive ceiling, but lower conversion rate |

For each pool, source the revenue figure to a Tier 1-3 authoritative source.

### Pass 2 — Verify revenue figures against authority hierarchy

For every brand or category-revenue figure cited:

| Tier | Source type | Status |
|---|---|---|
| 1 | Public SEC filing (10-K, S-1, 10-Q, definitive proxy) | ✅ filing-verified |
| 2 | Direct CEO/founder quote in named publication (TechCrunch, Sherwood News, Bloomberg, WSJ, FT) | ✅ statement-verified |
| 3 | Named market-research firm (Grand View Research, Statista, IBISWorld, Mordor Intelligence) | 🟡 industry-research-verified |
| 4 | Industry trade publication / named journalist | 🟡 trade-press-verified |
| 5 | Aggregator review site | 🟡 aggregator-paraphrase |
| 6 | Third-party tracker (RocketReach, Tracxn, ZoomInfo, Crunchbase estimates) | ❓ unreliable for private DTC |
| 7 | Unsourced claim or anonymous estimate | ❌ unsourced |

**Hard rule:** for Tier 1-2 sources, the revenue figure can anchor the TAM analysis. For Tier 3, usable but flag the source. For Tier 4-5, usable as supporting context only. **Tier 6-7 must be cross-confirmed by a Tier 1-3 source or removed.**

**Specific lessons baked in (from prior audits):**
- **BlueChew $800M ARR** = wrong (third-party trackers say $7-9M; BlueChew CEO Sullivan stated entire Hims+Ro+BlueChew+others category combined = $1-1.5B, which constrains BlueChew to $50-200M range)
- **AG1 $2.5B valuation** = wrong (last public funding round was Jan 2022 at $1.2B; ~$600M revenue 2024)
- **Liquid Death $700M ARR** = wrong ($333M in 2024 per Sacra)
- **Hims Sexual Health 30% = $444M** = correct, but ED-specific is $220-290M (segment includes hair loss)
- **Force Factor $75.5M corporate revenue (older Kona Equity figure)** = wrong (current $8-13M; figure could not be re-confirmed)

### Pass 3 — Cross-check against public-statement constraints

Public statements from category CEOs/founders set hard upper bounds on individual brand sizes. Always cross-check:

- **BlueChew CEO Sullivan:** "Hims, Ro, us, and some of the other brands... probably $1-1.5B in revenue from the category" → constrains BlueChew + Hims-ED + Roman-ED + Henry-ED + Lemonaid-ED to total $1-1.5B
- **Hims & Hers 10-K segment disclosures:** Sexual Health = 30% of revenue → ED-specific is a SUBSET of that (typically 50-65% of sexual health, with hair loss being the other 35-50%)

Any individual brand revenue claim that, when added to other named brands in the category, would exceed a public-statement constraint is flagged ❌ — this is the BlueChew $800M trap.

### Pass 4 — Compute the layered TAM

Output four layers:

| Layer | Definition | Sourcing |
|---|---|---|
| **Global TAM** | Total addressable market globally | Tier 3 industry-research firm with explicit URL |
| **US TAM** | US share of the global pool | Industry-research firm (NA share) or 10-K filings |
| **US SAM** | Serviceable addressable market for the specific ICP and distribution tier | Apply ICP filters: age band × condition prevalence × natural-vs-Rx preference × disposable-income filter |
| **SOM Year 3** | Realistic capture by Year 3 at given capital + GTM | Subscriber-count math (Year 3 subscribers × annual revenue per subscriber) |

**SOM Year-3 calibration table** (assumes $1M capital + creator-led GTM):
- Year 1: 2-5K subscribers
- Year 2: 10-20K subscribers
- Year 3: 25-50K subscribers
- 1% market capture = highly aggressive
- 0.1-0.3% market capture = realistic for $1M-funded creator-led brand

### Pass 5 — Identify the strategic target pool

For each category, name the most actionable pool:

- **Rx-bleed pool** (consumers currently on Rx telehealth who want to graduate to natural)
- **Rx-curious pool** (consumers considering Rx but not yet committed)
- **Untreated-aware pool** (consumers aware of category but not yet buying)
- **Adjacent-category bleed** (consumers in adjacent category who'd switch if positioned right)

The strategic target pool is the SOM that should drive year-1 acquisition strategy — it's typically 5-30% of the total SAM but has materially better LTV/CAC because the consumers are already engaged with the category.

## Output format

```
### TAM Analysis — [Category]

**TAM Score: X/10**

| Score | Meaning |
|---|---|
| 9-10 | $5B+ accessible global pool with clear strategic target ≥$500M and high creator-led acquisition fit |
| 7-8 | $2-5B global pool with $200M-500M strategic target |
| 5-6 | $500M-2B global pool with $50-200M strategic target |
| 3-4 | $100-500M pool with $10-50M strategic target — niche but viable |
| 1-2 | <$100M pool — non-viable for venture-grade outcome |

---

#### Layered TAM

| Layer | Size | Source | Status |
|---|---|---|---|
| Global TAM | \$X | [URL] | ✅/🟡 |
| US TAM | \$X | [URL] | ✅/🟡 |
| US SAM (ICP-filtered) | \$X | [reasoning] | — |
| US SOM Year 3 (this brand) | \$X (X-Y subscribers × \$Z/mo × 12) | [calibration] | — |

#### Strategic target pool

- **Pool name:** [Rx-bleed / Rx-curious / untreated-aware / adjacent-bleed]
- **Size:** \$X
- **Why it's actionable:** [reasoning — engagement, LTV, creator-fit]
- **Capture target Year 3:** X-Y% = \$Z

#### Authority-hierarchy verification

| Claim | Source | Tier | Status |
|---|---|---|---|
| [Each revenue / market-size claim] | [URL] | 1-7 | ✅/🟡/❓/❌ |

#### Public-statement constraint cross-check

- [Each constraint that bounds individual brand sizing]

---

#### Fact-check status

[Fact-check verdict: PASS / PASS WITH CAVEATS / HOLD]
```

## Hard rules

- **Every revenue / market-size claim must trace to a Tier 1-3 source.** Tier 4-5 acceptable for context. Tier 6-7 must be cross-confirmed or removed.
- **Always cross-check against public-statement constraints.** If a category CEO has stated a category-total figure, individual brand claims that exceed that figure are fabrications.
- **Always call `fact-check` on the output** before locking the TAM score. Every URL, every revenue figure, every public-statement constraint goes through fact-check.
- **Never anchor on a single-figure TAM.** Always produce the multi-pool framework.
- **For private DTC brands, always treat third-party tracker estimates (RocketReach, Tracxn, ZoomInfo) as ❓ unreliable** unless cross-confirmed. They're notoriously inaccurate for bootstrapped or unfunded private companies.
- **Hims segment math correctly:** total revenue × Sexual Health % = Sexual Health segment, but ED-specific is a subset (typically 50-65%). Don't conflate Sexual Health with ED-specific.
- **The "blue-ocean / latent" pool is real but lower-conversion.** Don't anchor SOM math on it; it's a long-term ceiling, not a Year-3 target.

## What this skill refuses to do

- Score format choice (use `format-wedge-analyzer`)
- Score unit economics (use `ltv-cac-analyzer`)
- Verify clinical evidence (use `substantiation-analyzer`)
- Generate marketing positioning (use `offer-positioning`)
- Produce a single-figure TAM headline without the multi-pool decomposition
- Cite a third-party tracker as the sole source for a revenue claim ≥$10M

If asked to do any of the above: "Out of scope for tam-analyzer. [Specific corrective.]"

## Communication standard

Output the TAM score (/10) up front, then the four-layer breakdown, then the strategic target pool, then the authority verification table. End with the fact-check verdict.

If the global TAM is <$100M: TAM score is 1-2/10 regardless of strategic-target nuance — the category is a niche cash-flow business, not a venture-grade outcome.

If 50%+ of the cited sources are Tier 6-7 (third-party trackers / unsourced): refuse to lock the score and request the user provide Tier 1-3 sources OR run additional research to find them.
