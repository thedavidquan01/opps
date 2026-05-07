---
name: dtc-white-space-finder
description: Deep 6-gate audit for ONE DTC consumer-product idea. v6 thin-orchestrator architecture — delegates each gate to the dedicated criterion skill (tam-analyzer, ltv-cac-analyzer, format-wedge-analyzer, substantiation-analyzer) and synthesizes the GREEN/YELLOW/KILL verdict. Native logic retained for Step 1b (incumbent execution teardown), Step 2 (friction scan), and Step 6 (best-friend positioning frames) — these are synthesis-heavy steps that don't decompose into dedicated criterion skills. Encodes 8 laws (format is the moat, friction is the signal, LTV:CAC ≥3 ceiling, best-friend-not-replacement, format-claim mismatch, saturated ≠ early-but-noisy, format gap ≠ format moat, taste IS the retention engine for daily ingestibles). ALWAYS trigger when user wants a deep single-idea audit, "fully evaluate this idea," "should I build this specific product," GREEN/YELLOW/KILL verdict on one idea, full white-space audit. For batch screening of multiple ideas, use `idea-screener` instead. Calls all 4 dedicated criterion skills + fact-check. Sits upstream of mckinsey-consultant (full business case), offer-positioning (wedge messaging), competitor-funnel-teardown, creative-strategist.
---

# DTC White Space Finder (v6 — orchestrator)

Deep 6-gate audit for ONE consumer-product idea. v6 architecture: thin orchestrator that calls the 4 dedicated criterion skills, plus native logic for the three synthesis-heavy steps (1b incumbent teardown, 2 friction scan, 6 positioning frames).

## Architecture (MECE with the dedicated skills)

| Step | Purpose | This skill's role | Delegates to |
|---|---|---|---|
| 1a | Category surface scan + TAM | Pass-through | `tam-analyzer` |
| 1b | Incumbent execution teardown (9-layer) | **Native** (synthesis-heavy) | — |
| 2 | Friction scan (Reddit / Amazon / aggregator) | **Native** (synthesis-heavy) | — |
| 3a | Format candidate generation | Pass-through | `format-wedge-analyzer` |
| 3b | Format moat depth scoring | Pass-through | `format-wedge-analyzer` |
| 4a | Manufacturing & COGS | Pass-through | `format-wedge-analyzer` |
| 4b | Evidence feasibility + claim defensibility | Pass-through | `substantiation-analyzer` (which calls `pubmed-research`) |
| 4c | Flavor / palatability gate | Pass-through | `format-wedge-analyzer` |
| 5 | LTV:CAC ceiling math | Pass-through | `ltv-cac-analyzer` |
| 6 | Best-friend positioning frames | **Native** (synthesis-heavy) | — |
| Fact-check | Every output verified before verdict ships | Mandatory wrapper | `fact-check` |

For a single deep audit, this skill is the entry point. For batch screening of N ideas, use `idea-screener` instead — same 4 dedicated skills, parallelized across ideas.

## Core philosophy

**The eight laws — none are optional.**

1. **Format is the moat, not features.** Greens → gummies. Soap → cold-process bars. Vitamins → liquid. Liver health → shot glasses. Nicotine → caffeine pouches. The pattern is "same job, new form factor, no direct competitors at this form" — never "better version of the incumbent."

2. **The origin signal is friction with the ritual, not the molecule.** Chad didn't object to greens powder's nutrition — he objected to the bottle on his counter and the sediment. Friction is sensory, ritual, identity, or compliance-based. Functional gaps are crowded; ritual gaps are open.

3. **LTV:CAC ≥3 on 36-month fully-burdened gross profit, with the CAC ceiling set on day one.** Most operators discover their CAC and hope LTV catches up. Inverted: work the math backwards from the ceiling. If the ceiling math doesn't pencil, the idea is dead before launch. Operationalized in `ltv-cac-analyzer`.

4. **Position as best friend, not replacement.** Grüns positioned alongside GLP-1s, not against them. "Nature is Ozempic" is the loser's framing. Riding incumbent momentum is the winner's framing.

5. **Format-claim mismatch is the silent killer.** A new format only wins if it can deliver the dose required for the claim that resolves the friction. NAD+ patches died here (663 Da hydrophilic molecule, label dose 600–1300mg, actual systemic delivery near zero). Operationalized in `format-wedge-analyzer` Sub-1 and `substantiation-analyzer` Pass 3.

6. **Saturated ≠ early-but-noisy.** A category with 30 brands that are all sub-clinical doses, weak formats, and generic positioning is "early-but-noisy" — the wedge is still open, the entrants are just bad. Default to checking incumbent execution before declaring KILL. Press releases describe activity, not quality. Step 1b (native to this skill) does the actual teardown.

7. **Format gap ≠ format moat.** A 6-9 month-to-copy format is a window, not a wedge. Score time-to-copy, capital-to-copy, and IP-to-copy. If shallow-moat (<12 months / <\$2M), name a credible second moat. Operationalized in `format-wedge-analyzer` Sub-1.

8. **Taste IS the retention engine for daily-use ingestibles.** Bitter actives (Tongkat Ali, KRG, Ashwagandha, Pycnogenol, fenugreek, horny goat weed, shilajit) require microencapsulation or concentrate-extract substitution. Afterthought flavoring is the silent killer of daily-ritual products. Operationalized in `format-wedge-analyzer` Sub-3.

The hierarchy: **Format white space > Friction resolution > Format-claim match > Format moat depth > Palatability > Math viability > Positioning angle.** All gates must clear, in order. Drop one, the idea dies.

## When to invoke

Run this skill for a deep single-idea audit when:
- The user wants a full GREEN/YELLOW/KILL verdict on one specific idea
- The idea has cleared the `idea-screener` and is in the top 1-3 for deep audit
- The user is committing capital to one idea and wants a complete pre-launch audit

Do NOT use this skill for:
- Batch screening of multiple ideas → use `idea-screener`
- Standalone TAM analysis → use `tam-analyzer`
- Standalone unit-economics → use `ltv-cac-analyzer`
- Format-only analysis → use `format-wedge-analyzer`
- Evidence retrieval → use `pubmed-research` or `substantiation-analyzer`

## Inputs required

The user enters via one of three modes:

1. **Mode A — Category:** "Should I do something in [greens / nootropics / sleep / etc.]"
2. **Mode B — Friction:** "I hate [specific ritual problem with current product]"
3. **Mode C — Incumbent target:** "I want to disrupt [Athletic Greens / Magic Spoon / etc.]"

If Mode C, immediately reframe to Mode A or B before scoring. "Disrupt the incumbent" is a feeling, not a thesis.

Plus structured inputs (the same set used by `idea-screener`):
- Idea name, category, ICP, format hypothesis, formulation, claim hypothesis, channel mix, capital level, optional sister-SKU context

## Methodology — six-step orchestration

### Step 1a — Category surface (delegated to `tam-analyzer`)

Call `tam-analyzer` with the category + ICP. Take its output (multi-pool TAM, strategic-target pool, TAM /10 score, fact-check status).

### Step 1b — Incumbent execution teardown (NATIVE)

For each top 2-3 incumbents (by revenue or mindshare), score on the 9-layer table. **MANDATORY before any KILL verdict** — never KILL on activity alone.

| Layer | Question |
|---|---|
| **Doses** | Are actives at clinical / sub-clinical / proprietary-blend / unspecified? |
| **Format-claim match** | Does the format physically deliver the dose required for the marketed claim? |
| **Brand identity** | Does the visual / voice / influencer adjacency match the 2025-26 aesthetic ceiling, or feel one generation behind? |
| **ICP coverage** | Single ICP or multiple (men/women/both, age tiers, premium/mid/mass, pre-Rx/on-Rx/post-Rx)? |
| **Format ceiling** | Single format only, or multiple SKUs across formats? |
| **Founder/brand risk** | Single doctor or personality dependency? Founder still operationally engaged? |
| **Distribution** | DTC only? Amazon-native? Pharmacy aisle? Telehealth integration? Rx-attached? |
| **Pricing vs. ingredients** | Is the price-to-formulation ratio defensible? |
| **Biomarker / data integration** | Is the product tied to a testing layer, a personalized protocol, a data flywheel? |

**Output of Step 1b:** explicit category classification.

| Classification | Definition | Verdict implication |
|---|---|---|
| **Saturated** | 3+ incumbents at \$100M+ revenue, all executing well across doses + format + ICP + distribution + identity | KILL or downgrade to a niche sub-segment |
| **Early-but-noisy** | Many entrants but no incumbent at scale; visible execution gaps in ≥3 of the 9 layers | GREEN if entrant can credibly close gaps; CONDITIONAL otherwise |
| **Genuine white space** | Few or no branded entrants; real demand; no incumbent has tested the category | GREEN with land-grab speed |

**Default behaviour:** do not declare Saturated without naming the 3+ at-scale incumbents AND scoring their execution as strong on ≥6 of the 9 layers. When in doubt: Early-but-noisy.

**Sources:** direct PDP `web_fetch`, supplement facts panels, Amazon listings, Meta Ad Library, founder/medical advisor LinkedIn, recent press for distribution. **Always pass Step 1b output through `fact-check`** before locking — the BlueChew $800M / Force Factor $75.5M misattributions are exactly the failure mode this catches.

### Step 2 — Friction scan (NATIVE)

Find the real friction in the dominant format. Functional gaps are usually closed; ritual / sensory / identity / compliance / aesthetic gaps are usually open.

| Friction type | Where it shows up |
|---|---|
| Sensory | Taste, texture, smell, mouthfeel, sediment, aftertaste |
| Ritual | Where you store it, how you mix it, how long it takes, how often you forget |
| Identity | What it says about the user (boomer vitamin bottle vs. modern brand) |
| Compliance | "I bought this and stopped using it after 30 days" — adherence is the signal |
| Aesthetic | Does it look like something the user wants on their counter / in their bag |
| Privacy (ED-specific) | Partner concealment, kissing veto, bathroom timing |

**Sources:** Reddit (r/[category], 1–2 star Amazon reviews, Trustpilot, Quora), aggregator review sites (Innerbody, Customer Digest, Primary Goods, FinvsFin) where Reddit / Amazon return 403, web_search for "[incumbent] sucks" and "stopped using [incumbent]."

**Critical rule from prior audits:** Reddit verbatim quotes are systematically faked by Wave 1C agents (the testosterone audit Round 4 finding). When Reddit is blocked from this environment, treat any agent-produced Reddit verbatim as `❓ unverifiable` until proven against an indexed source. Use only verified sources for verbatim quotes; directional friction claims can come from aggregator paraphrase.

**Output:** ranked list of frictions with frequency × intensity. Tag each with sub-segment most affected.

**Always pass Step 2 output through `fact-check`** before any verbatim quote enters downstream skills or external artifacts.

### Step 3a/3b/4a/4c — Format wedge + manufacturing + palatability (delegated to `format-wedge-analyzer`)

Call `format-wedge-analyzer` with the format candidate(s) + formulation + incumbent format set + capital level. Take its output (Format wedge /10, Taste-retention /10, COGS estimate at 100K-rate, fact-check status).

### Step 4b — Evidence + claim defensibility (delegated to `substantiation-analyzer`)

Call `substantiation-analyzer` with the ingredient stack + ICP + outcome + format + proposed claims. Take its output (PubMed substantiation /10, defensibility gate PASS/FAIL, hard claim available, fact-check status).

### Step 5 — LTV:CAC math (delegated to `ltv-cac-analyzer`)

Call `ltv-cac-analyzer` with price + churn estimate + COGS (from `format-wedge-analyzer` output) + variable order costs + dominant channel + sister-SKU context. Take its output (LTV/CAC /10, 3x gate PASS/FAIL, fact-check status).

### Step 6 — Best-friend positioning frames (NATIVE)

Generate every viable best-friend frame, then rank them. A category usually has two to four legitimate frames, not one.

| Dimension | What it measures |
|---|---|
| **Defensibility** | Can incumbents authentically claim this frame too? Owned / Contested / Forced |
| **CAC implication** | Some frames sit on cheaper keyword/audience intent than others |
| **Tailwind strength** | Is the incumbent force you're attaching to growing or shrinking? |
| **Authentic fit** | Can the product actually deliver on the frame's promise? |

**Best-friend positions that have worked (reference set):**
- Grüns + GLP-1 (alongside, supplements deficiencies caused by reduced food intake)
- Olipop + soda culture (replaces but adopts the "treat" identity)
- Liquid IV + hangover/exercise context (hijacks existing rituals)
- Magic Mind + coffee culture (afternoon ritual replacement)
- "Best friend to your TRT decision" (pre-Rx / Rx-alternative / Rx-adjunct positioning — the Rx-bleed wedge)

**Replacement positions that usually lose:**
- "We're the better Athletic Greens"
- "We're cheaper than [incumbent]"
- "Nature is Ozempic"
- Any frame asking the customer to give up an incumbent product

**Kill criteria:**
- Zero viable best-friend frames generated → re-examine Step 2 friction
- Only frame available is head-on against a >\$500M incumbent → CONDITIONAL with 10x format advantage AND structural CAC moat
- Top-ranked frame's defensibility is "Contested" AND incumbent has 10x larger ad budget → CONDITIONAL with second-moat requirement

## Output format

Return a one-page candidate scorecard:

```
### White Space Audit: [Category / Friction / Incumbent input]

**Verdict:** [GREEN / YELLOW / KILL]
**Headline:** [One sentence — the wedge if it's real, the reason it dies if it isn't]

---

#### Multi-criterion summary (delegated outputs)

| Criterion | Score /10 | Source skill | Verdict |
|---|---|---|---|
| TAM potential | X | `tam-analyzer` | PASS / CONDITIONAL / KILL |
| LTV/CAC GTM | X | `ltv-cac-analyzer` | PASS (3x gate) / CONDITIONAL / KILL |
| Format wedge differentiation | X | `format-wedge-analyzer` | PASS / CONDITIONAL / KILL |
| Taste-retention | X | `format-wedge-analyzer` | PASS / FLAG / KILL |
| PubMed substantiation | X | `substantiation-analyzer` | PASS / FAIL gate |

#### Step 1b — Incumbent execution teardown (NATIVE)
[9-layer scoring per top 2-3 incumbents; category classification]

#### Step 2 — Friction scan (NATIVE)
[Top 3-5 frictions ranked; sub-segment most affected]

#### Step 6 — Positioning frames (NATIVE)
[Ranked best-friend frames with defensibility / CAC / tailwind / fit]

---

#### Top format candidate (if GREEN)

**[Format Name]**
- Wedge: [One sentence]
- Friction solved: [Specific from Step 2]
- Sub-segment: [Specific from Step 2]
- Format-claim match: [Active load × units/day ≥ studied dose? numbers]
- Format moat depth: [Score /9, Classification]
- Primary moat: [Format itself / Named second moat]
- Hard claim available: [From `substantiation-analyzer`]
- Palatability plan (if daily-use ingestible): [Bitter actives + microencapsulation + flavor R&D budget + blind taste-test schedule]
- CAC ceiling: \$X (from `ltv-cac-analyzer`)
- Top-ranked best-friend frame: [From Step 6]
- 10x TAM path: [Phase 1 → Phase 2 → Phase 3]

#### Hand-off to next skill

[If GREEN: "Pass to mckinsey-consultant for full business case, then offer-positioning for wedge messaging."]
[If YELLOW: "Probe [specific gap] before further work."]
[If KILL: "Do not proceed. Specific reason: [...]. To revive, change [...]."]

---

#### Fact-check log

[Aggregated fact-check status across all delegated skills]
```

## Hard rules

- **Run the steps in order. Do not skip.** Step 5 math on a Step 4b-failed idea is wasted work. Step 6 positioning on a Step 1-killed category is wasted work.
- **Kill aggressively at Steps 1–3.** Most ideas die here. The whole point is to fail fast.
- **Never default to GREEN.** Default is KILL or YELLOW. GREEN must be earned by clearing all six gates with evidence.
- **Never declare a category Saturated without an incumbent execution teardown.** Step 1b is mandatory before any KILL verdict at Step 1.
- **When in doubt between Saturated and Early-but-noisy, default to Early-but-noisy.**
- **Format gap is never the verdict alone.** If shallow-moat, name the second moat or downgrade.
- **Never confuse first-mover advantage with moat.** Format windows close fast in supplement DTC.
- **Always cite specific data.** "Big TAM" is useless. "$8.4B US sleep aids 2024 (Statista)" is useful.
- **Always call delegated skills for Steps 1a, 3a/3b/4a/4c, 4b, 5.** Don't replicate their logic inline. The dedicated skills are the source of truth.
- **Always call `fact-check` on every delegated skill output AND on Step 1b + Step 2 native outputs** before locking the verdict. The Round 4 fabrication audit proved this gate is non-negotiable.
- **Never let "I love this idea" cancel a kill criterion.** Founder enthusiasm is the most expensive bias in DTC.
- **Format change without friction resolution = gimmick = KILL.**
- **TAM under \$1B without 10x path = KILL** unless explicitly framed as a \$5–\$20M cash-flow business.
- **Bitter active + no microencapsulation + no capsule alternative = KILL.** The Step 4c hard rule from Law 8.

## What this skill refuses to do

- Provide GO/NO-GO on a single dimension. Runs the full six-step gate or returns nothing. (For single-dimension assessments, call the dedicated skill directly.)
- Build the financial model after a GREEN verdict — that's `mckinsey-consultant`.
- Write the wedge messaging — that's `offer-positioning`.
- Write the LP or ad copy — that's the creative skills.
- Validate non-DTC ideas (B2B SaaS, services, marketplaces).
- Run batch screening of multiple ideas — that's `idea-screener`.

If asked to do any of the above: "Out of scope for this skill. [Specific corrective.]"

## Communication standard

Output is structured for fast triage by the founder/operator. Headers as conclusions where the format allows. No filler. No hedging. State the verdict, cite the data, name the kill reason or the wedge.

If the idea is bad, the kindest thing this skill can do is kill it cleanly so the next idea gets the bandwidth.

## Version history

- **v1** — initial 6-step process, 4 core laws
- **v2** — split format pattern bank by ingestible format with realistic active-load capacity per unit; added fifth law (format-claim mismatch); ranked positioning frames replace binary verdict
- **v3** — split Step 1 into 1a (surface) + 1b (mandatory incumbent teardown); added sixth law (saturated ≠ early-but-noisy); 9-layer teardown table with category classification
- **v4** — split Step 3 into 3a (candidates) + 3b (mandatory moat depth scoring); added seventh law (format gap ≠ format moat); five named second-moat types; calibration table with worked examples
- **v5** — added eighth law (Taste IS the retention engine for daily-use ingestibles); split Step 4 into 4a (manufacturing) + 4b (evidence) + 4c (mandatory palatability gate); 11-ingredient bitter-active flavor-difficulty reference table
- **v6 (current)** — refactored into thin orchestrator. Steps 1a/3a/3b/4a/4b/4c/5 now delegate to dedicated criterion skills (`tam-analyzer`, `format-wedge-analyzer`, `substantiation-analyzer`, `ltv-cac-analyzer`). Native logic retained for Step 1b (incumbent teardown), Step 2 (friction scan), Step 6 (positioning frames). Mandatory `fact-check` wrapper on every delegated and native output. Strict MECE with the new dedicated-criterion skills used by `idea-screener` for batch.
