---
name: substantiation-analyzer
description: Maps clinical evidence to defensible claim language. Calls pubmed-research as a sub-tool to retrieve and score evidence; then assesses what claim language is FTC/FDA-defensible given the evidence ICP-match, study quality, industry-funding flags, and population caveats. Outputs PubMed substantiation /10 + binary defensibility gate (PASS/FAIL: hard claim available / soft claim only / implied authority only / no defensible claim). Hard rule: if no human RCT (≥Tier 3 on pubmed-research's 1-5 rubric) exists for the load-bearing ingredient at studied dose in matching population — KILL. ALWAYS trigger when user asks about claim language, FDA/FTC compliance, "is this claim defensible," substantiation file, evidence quality, ingredient-evidence mapping, NAD challenge, "can I say X about this product." Calls fact-check after final score is drafted (every PMID re-resolves; every numerical claim attaches to abstract). Used by idea-screener (one of 5 dedicated criteria skills) and by dtc-white-space-finder v6 at Step 4b.
---

# Substantiation Analyzer

Single skill that maps clinical evidence to defensible claim language. MECE: this skill owns claim defensibility. Does NOT cover: TAM (use `tam-analyzer`), unit economics (use `ltv-cac-analyzer`), format choice / COGS / palatability (use `format-wedge-analyzer`), evidence retrieval as raw output (use `pubmed-research` directly).

## Core philosophy

**The PMID is necessary but not sufficient for a defensible claim.**

A claim is defensible only when:
1. The PMID is real (verified via E-utilities)
2. The study population matches the ICP (or the claim qualifies the population accordingly)
3. The studied dose matches the formulation dose (or the claim qualifies the dose)
4. The study form matches the product form (e.g., oral vs IV; root extract vs root/leaf)
5. The funding source is independent or industry-funded with independent corroboration
6. The claim language doesn't exceed what the study supports (no "doubles testosterone" if the study showed +14.7%)
7. The claim language doesn't trigger disease/drug-claim regulatory risk (no "treats ED," "cures impotence," "TRT alternative")

This skill bridges `pubmed-research` (raw evidence retrieval) and shippable claim language.

## When to invoke

Run this skill when:
- The user asks "is this claim defensible"
- An idea is being screened (`idea-screener` calls this for every idea)
- A deep audit is being run (`dtc-white-space-finder` v6 calls this at Step 4b)
- Claim copy is being drafted for a product
- A substantiation file is being prepared

Do NOT use this skill for:
- Raw PubMed retrieval / scoring → call `pubmed-research` directly
- Format / dose feasibility → `format-wedge-analyzer` (the format-claim match math)
- Creative copy / marketing language → `offer-positioning`
- Regulatory filings / FDA submissions → out of scope; refer to legal counsel

## Inputs required

1. **Ingredient stack** — full formulation with doses (e.g., "L-Citrulline 3g + KRG 600mg + Pycnogenol 100mg")
2. **Target ICP** — who the product is for (e.g., "men 35-55 with mild-to-moderate ED")
3. **Outcome of interest** — what the claim is about (e.g., "improves erectile function," "supports healthy testosterone")
4. **Format** — capsule / chocolate / RTD / etc. (informs studied-form-match check)
5. **Proposed claim language(s)** — draft claims to defensibility-test

## Methodology — six-pass analysis

### Pass 1 — Call `pubmed-research` for each ingredient

For every ingredient at clinical dose in the formulation, call `pubmed-research`:
- Compound + intended dose + intended format
- Target population (the ICP)
- Outcome that justifies the claim

Output: structured evidence dossier per ingredient with PMIDs, scores (1-5 rubric), populations, doses, effect sizes.

### Pass 2 — ICP match scoring

For each load-bearing study, score ICP match:

| Match level | Criteria |
|---|---|
| **Direct match** | Study population = target ICP on age, sex, condition severity |
| **Adjacent match** | Study population overlaps target ICP on 2 of 3 axes (e.g., right age + right sex + wrong condition severity) |
| **Indirect match** | Study population shares one axis (right sex but wrong age/condition) |
| **Mismatch** | Study population fundamentally different (e.g., young athletes vs target older men with mild ED) |

Hard rule: claim language MUST include population qualifier if ICP match is anything but Direct. Example:
- Direct match: "men 40-70 with mild-to-moderate ED" → claim can use general "men" framing
- Adjacent match: study was on younger men but our ICP is 40-70 → claim must say "in a clinical study of [actual study population]"
- Mismatch: study was on rats, on patients with major depression on fluoxetine, etc. → cannot anchor a claim on this study

### Pass 3 — Dose / form match

Compare studied dose × format to product dose × format:

| Match level | Criteria |
|---|---|
| **Exact match** | Same dose, same form (extract type, salt, standardization) |
| **Within range** | Studied dose range covers product dose; same form |
| **Below studied dose** | Product dose lower than studied; claim language must qualify or downgrade |
| **Above studied dose** | Product dose higher than studied (Mars Men trap: 1g tongkat ali untested in humans); paradoxically WEAKENS claim defensibility |
| **Form mismatch** | Studied form different (e.g., Shoden ashwagandha vs KSM-66; oral vs IV magnesium) — claim must footnote |

### Pass 4 — Industry-funding & methodology flags

Apply auto-flags from `pubmed-research`:
- `[INDUSTRY-FUNDED]` — sponsor manufactures the studied compound
- `[POPULATION MISMATCH]` — verified per Pass 2
- `[ADJACENT FORM]` — verified per Pass 3
- `[SHORT DURATION]` — <6 weeks for chronic outcomes
- `[UNDERPOWERED]` — n<30
- `[RETRACTED]` — paper has been retracted

For each flag: claim defensibility downgrades by one tier (hard → soft → implied → none).

**Industry-funding nuance:** an industry-funded RCT is not automatically disqualifying, but the substantiation file should rest on multi-source synthesis (an independent meta-analysis or independent corroborating RCT) rather than the industry-funded study alone. Example: KSM-66 Wankhede 2015 is industry-funded; substantiation can use it but must also cite Smith 2021 systematic review (independent corroboration).

### Pass 5 — Defensibility tier verdict per claim

For each proposed claim, output the defensibility tier:

| Tier | Claim type | Example | Risk score (1-5; 5 = warning letter likely) |
|---|---|---|---|
| **Hard quantitative** | "In a clinical study of [N] [population] taking [ingredient] [dose] for [duration], total testosterone increased X% vs placebo" | Lopresti 2019 14.7% T claim with Shoden footnote | Risk 2-3 |
| **Hard structural** | "Shown to support [outcome] in [population]" | "Shown to support healthy testosterone in men 40-70" | Risk 1-2 |
| **Soft structural-functional** | "Clinically studied ingredients shown to support [outcome]" | "Clinically studied to support healthy testosterone in men" | Risk 1 |
| **Implied authority** | "Includes [branded ingredient] used by [reference]" | "Built on KSM-66 ashwagandha" | Risk 1 |
| **No defensible claim** | — | — | KILL claim |

### Pass 6 — Banned-phrase compliance

Check proposed claims against the FDA/FTC banned-phrase list:

**Disease claims (cannot be made for supplements):**
- "Treats [condition]"
- "Cures [condition]"
- "Prevents [disease]"
- Anything implying treatment / cure / prevention of a recognized medical condition

**Drug-comparison claims:**
- "Sildenafil alternative"
- "TRT alternative"
- "Like Viagra without the side effects"
- "Better than Hims"

**Quantitative claims unsupported by ICP-match RCT:**
- "Doubles testosterone"
- "Increases T by 50%"
- Any specific % outside what an ICP-match RCT supports

**Restoration / age-reversal language:**
- "Naturally restores T to youthful levels"
- "Reverse aging"
- "Restore your peak"

For each banned-phrase hit: KILL the specific claim language, suggest defensible reformulation.

## Output format

```
### Substantiation Analysis — [Product / Ingredient stack]

**PubMed Substantiation /10:** X
**Defensibility gate:** PASS / FAIL

| Score | Meaning |
|---|---|
| 9-10 | Multiple Tier 4-5 RCTs / meta-analyses with direct ICP match; no industry-funding flags; hard quantitative claim available; banned-phrase compliance clean |
| 7-8 | Tier 4 RCT or meta-analysis with adjacent ICP match; some flags; hard structural claim available with population qualifier |
| 5-6 | Tier 3 RCTs only; multiple flags (industry-funded, underpowered, short duration); soft claim only |
| 3-4 | Mixed evidence; mismatched populations; only structural-functional or implied-authority claims defensible |
| 1-2 | No human RCT or significant population mismatch; no defensible claim available |
| 0 | Animal-only, retracted, or fabricated evidence — KILL |

---

#### Per-ingredient evidence dossier (from pubmed-research)

| Ingredient | Dose | Top PMID | Population match | Effect size | Tier (1-5) | Flags |
|---|---|---|---|---|---|---|
| [Ingredient 1] | [dose] | [PMID with link] | [Direct/Adjacent/Indirect/Mismatch] | [e.g., +14.7% T] | [4/5] | [INDUSTRY-FUNDED, etc.] |

#### Defensibility verdict per proposed claim

| Proposed claim | Defensibility tier | Risk score | Required qualifiers | Verdict |
|---|---|---|---|---|
| [Claim 1] | [Hard quant / Hard structural / Soft / Implied / None] | [1-5] | [population qualifier, study disclosure footnote, etc.] | PASS / RECOMMEND REWORD / KILL |

#### Critical formulation flags

- **Population mismatch:** [list ingredients where studied population differs from ICP]
- **Dose mismatch:** [list ingredients where product dose differs from studied dose]
- **Form mismatch:** [e.g., Shoden vs KSM-66 distinction]
- **Industry-funding flag:** [list ingredients where studies are industry-funded; identify independent corroboration]
- **Banned-phrase hits:** [list any proposed claims that hit the banned-phrase list]

#### Recommended claim hierarchy

- **Hard quantitative claim available:** [exact language with required qualifiers, or "Not available"]
- **Hard structural claim available:** [exact language]
- **Soft claim available:** [exact language]
- **Implied authority claim available:** [exact language]
- **Banned-phrase reformulations:** [for each banned-phrase hit, suggested compliant alternative]

#### What clinical work would lift the ceiling

- Tier 4-5 RCT on the finished product: [cost ballpark, timeline, claim-ceiling unlock]
- Independent corroborating studies needed: [list]
- Clinical work that would NOT meaningfully lift the ceiling: [explain why]

---

#### Fact-check status

[Fact-check verdict: PASS / PASS WITH CAVEATS / HOLD]
```

## Hard rules

- **No human RCT (Tier ≥3 on pubmed-research's rubric) for the load-bearing ingredient at studied dose in matching ICP = KILL.** This is the Step 4b kill criterion from `dtc-white-space-finder`. Animal-only / mechanistic evidence cannot anchor a marketing claim.
- **Population qualifier is non-negotiable for hard quantitative claims.** "X% T rise in men 40-70" is defensible; "X% T rise" without population qualifier = warning letter risk.
- **Form / extract distinction must be explicit in the substantiation file.** Lopresti 2019 used Shoden, not KSM-66 — claim language can use umbrella "standardized ashwagandha extract" with Shoden footnote, but cannot say "KSM-66 raised T 14.7%" without acknowledging the extract substitution.
- **Industry-funded RCTs require independent corroboration before anchoring a claim.** Industry-funding alone is not disqualifying, but the substantiation file must include an independent meta-analysis or independent RCT.
- **Always call `fact-check` on the output** — every PMID re-resolves, every numerical claim re-attaches to the actual abstract (the Pandit 23.5% pattern: number was from intro citing different study, not from results). Fact-check Pass 2 (PMID re-resolution) catches this.
- **Banned-phrase list is non-negotiable.** Disease claims, drug-comparison claims, quantitative claims unsupported by ICP-match RCT, and restoration / age-reversal language are all banned regardless of other evidence quality.
- **Defensibility gate: FAIL → no defensible claim available; PASS → at least one hard structural claim is available.** Soft / implied claims are usable but cannot anchor product positioning alone.

## What this skill refuses to do

- Retrieve raw PubMed evidence (call `pubmed-research` directly for that)
- Score TAM / unit economics / format (use the dedicated skills)
- Generate creative copy (use `offer-positioning`)
- Provide regulatory legal advice (refer to FDA/FTC counsel)
- Lock a defensibility verdict without fact-check verification of every PMID + numerical claim

If asked to do any of the above: "Out of scope for substantiation-analyzer. [Specific corrective.]"

## Communication standard

Lead with the substantiation score (/10) and the defensibility gate verdict (PASS/FAIL). Then per-ingredient evidence dossier, defensibility per proposed claim, banned-phrase compliance, and recommended claim hierarchy. End with fact-check status.

If the defensibility gate FAILS: explicitly state "no defensible claim available — KILL or pivot to non-claim positioning." Do not soften this with hedging.

If the score is 1-3 but the founder insists on the idea: explicitly recommend running a $250-450K Tier-4 RCT on the finished product (12-20 month timeline) before scaling — the substantiation ceiling will not lift without it.
