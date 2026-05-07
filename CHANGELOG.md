# Changelog

## Repo-level architecture

### v3 of the skill suite (May 2026)

**The major reorganization:** moved from a single mega-skill (`dtc-white-space-finder` v5, 553 lines) to a MECE architecture with **5 dedicated criterion skills + 2 orchestrators + 1 verification gate**.

- **NEW: `tam-analyzer`** (v1) — multi-pool TAM analysis with mandatory authoritative-source verification
- **NEW: `ltv-cac-analyzer`** (v1) — unit economics with hard 3x LTV/CAC gate
- **NEW: `format-wedge-analyzer`** (v1) — format moat + 5-axis flip + Step 4c palatability + COGS
- **NEW: `substantiation-analyzer`** (v1) — evidence-to-claim-defensibility mapping (calls `pubmed-research`)
- **NEW: `fact-check`** (v1) — mandatory verification gate after every other skill output
- **NEW: `idea-screener`** (v1) — batch orchestrator that spawns parallel agents per (idea × criterion), writes per-idea Notion sub-pages under "💡 Idea Pipeline" parent
- **REFACTORED: `dtc-white-space-finder`** (v5 → v6) — now a thin orchestrator that delegates Steps 1a/3a/3b/4a/4b/4c/5 to dedicated skills; native logic retained for Step 1b (incumbent teardown), Step 2 (friction scan), Step 6 (positioning frames)
- **UNCHANGED: `pubmed-research`** (v1) — raw PubMed evidence retrieval, called by `substantiation-analyzer`

**Triggers that drove this version:**
- Round 4 verification audit on the testosterone Notion doc found systematic Reddit-verbatim fabrication in the Wave 1C friction-scan agent — drove `fact-check` skill creation as a non-negotiable verification gate
- ED-chocolate audit + testosterone audit revealed taste-as-retention as a top-priority law — already drove Law 8 (v5) but needed to be operationalized in a dedicated skill (`format-wedge-analyzer`)
- User wanted to screen multiple ideas in batch (10-30 at a time) without running a 4-6 hour deep audit on each — drove `idea-screener` orchestrator
- User wanted strict MECE between skills so future audits / screenings are deterministic and consistent — drove the dtc-white-space-finder v6 refactor into thin orchestrator

---

## dtc-white-space-finder

### v6 (current)
- **Refactored from monolithic mega-skill (553 lines) into thin orchestrator (~310 lines).**
- Steps 1a / 3a / 3b / 4a / 4b / 4c / 5 now delegate to dedicated criterion skills (`tam-analyzer`, `format-wedge-analyzer`, `substantiation-analyzer`, `ltv-cac-analyzer`).
- Native logic retained for Step 1b (incumbent execution teardown — synthesis-heavy 9-layer scoring), Step 2 (friction scan — synthesis-heavy aggregator-source mining), Step 6 (positioning frames — synthesis-heavy ranked best-friend frame generation).
- Mandatory `fact-check` wrapper on every delegated output AND every native output before verdict ships.
- Updated frontmatter description to clarify v6 architecture and disambiguate from `idea-screener` (batch screening).
- 8 laws preserved verbatim.
- Output template updated to lead with multi-criterion summary table (5 scores /10) before the per-step breakdown.

### v5

- **Added eighth law:** Taste IS the retention engine for daily-use ingestibles. Capsule products skip this gate trivially; ritual-format products (powder, chocolate, RTD, sachet, gummy, chewable, bar, gum, lozenge, hot tonic, functional food) live or die by whether subscribers actually want to consume them daily.
- **Added Step 4c — Flavor / palatability gate** as a mandatory third Step 4 sub-gate for daily-use ingestibles. Operationalizes the eighth law via a 7-question checklist covering bitter-active inventory, microencapsulation plan, bitter-suppression masking system, extract-grade selection, flavor R&D budget, blind taste-test panels with ICP, and format-flavor comp validation.
- **Added bitter-active flavor-difficulty reference table** for 11 common supplement-category actives (Tongkat Ali, KRG, KSM-66, Pycnogenol, maca, citrulline, raw protein, shilajit, fenugreek, horny goat weed, fadogia) with mitigation difficulty and named workarounds.
- **Added two new hard rules:** "Always run Step 4c for daily-use ingestible products" + "Bitter active ingredient + no microencapsulation plan + no capsule alternative = KILL."
- **Updated hierarchy** to: Format white space > Friction resolution > Format-claim match > Format moat depth > **Palatability** > Math viability > Positioning angle.
- **Updated output template** with Step 4c verdict row and Palatability plan in the Top format candidate block.
- **Trigger that drove this version:** ED chocolate audit identified KRG bitterness as a real flavor-engineering challenge; testosterone-scoop audit had Tongkat Ali + KSM-66 ashwagandha bitterness without a flavor plan. The user surfaced taste-as-retention as a top factor; review of AG1, LMNT, Magic Mind, Hu Kitchen all confirmed flavor R&D was their single largest retention investment.

### v4

- **Added seventh law:** Format gap ≠ format moat. A 6-month-to-copy format is a window, not a wedge.
- **Split Step 3** into 3a (candidate generation) + 3b (mandatory moat depth scoring).
- **Added moat depth scoring** across three dimensions (time-to-copy, capital-to-copy, IP/regulatory) summed 0-9.
- **Added four classification buckets:** Deep moat (7-9), Medium (4-6), Shallow (1-3), No moat (0).
- **Added five named second-moat types:** distribution lock-up, brand identity, data flywheel, founder-personality, regulatory/IP.
- **Added calibration table** with seven worked examples (Grüns, Magic Spoon, RTD shot, stick pack, microneedle patch, soft chew, functional soda).
- **Added two hard rules:** "Format gap is never the verdict alone" + "Never confuse first-mover advantage with moat."
- **Updated output template:** Step 3a / 3b split; top candidate block surfaces moat depth + primary moat.
- **Trigger that drove this version:** GLP-1 RTD shot audit revealed format-as-thesis didn't survive a 6-9 month copy timeline.

### v3
- **Added sixth law:** Saturated ≠ early-but-noisy. Many entrants ≠ good entrants.
- **Split Step 1** into 1a (surface scan) + 1b (mandatory incumbent execution teardown).
- **Added 9-layer teardown table** per incumbent: doses, format-claim match, brand identity, ICP coverage, format ceiling, founder/brand risk, distribution, pricing-vs-ingredients, biomarker integration.
- **Added explicit category classification:** Saturated / Early-but-noisy / Genuine white space.
- **Added two hard rules:** "Never declare a category Saturated without an incumbent execution teardown" + "When in doubt, default to Early-but-noisy."
- **Updated output template** with classification line and execution-gaps line.
- **Trigger that drove this version:** GLP-1 companion v2 audit produced wrong KILL verdict by reading press releases instead of tearing down SoWell's actual product.

### v2
- **Restructured format pattern bank** — split ingestible formats by realistic active-load capacity (gummy 50-500mg, soft chew 500mg-1g, chewable 500mg-1.5g, functional bar 2-10g, RTD shot 500mg-5g, etc.). Cross-category formats kept separate.
- **Added fifth law:** Format-claim mismatch is the silent killer. Format must physically deliver the dose required for the claim.
- **Replaced binary best-friend verdict** with ranked frame generation. Four-dimensional scoring (defensibility, CAC implication, tailwind strength, authentic fit).
- **Added kill criteria** for top-ranked frame being "Contested" with 10x larger incumbent ad budget.
- **Trigger that drove this version:** NAD+ patch audit revealed dose-format mismatch as a recurring failure mode the v1 skill couldn't name explicitly.

### v1
- Initial 6-step process: Category map → Friction scan → Format candidates → Viability gates (4a manufacturing + 4b evidence via pubmed-research) → LTV:CAC math → Positioning angle.
- Four core laws: Format > features; friction signal in ritual not molecule; LTV:CAC ≥3 ceiling; best-friend not replacement.

---

## pubmed-research

### v1 (current)
- Wraps NCBI E-utilities API (`esearch`, `esummary`, `efetch`, `elink`).
- Three execution paths: bash curl, web_fetch, web_search fallback.
- Five-tier evidence quality scoring (5 = meta-analysis of RCTs, 1 = animal/in-vitro).
- Four auto-flags: [INDUSTRY-FUNDED], [POPULATION MISMATCH], [ADJACENT FORM], [SHORT DURATION].
- Structured output for downstream skill consumption.
- Hard rule against fabricated PMIDs.
- Worked example: enclomiphene → testosterone (Wiehle 2014).
