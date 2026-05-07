# opps — Chad Janis DTC plugin

Claude Code plugin for DTC consumer-product idea generation and evaluation, in the voice and operating model of Chad Janis (Grüns founder/CEO, sold to Unilever ~$1.2B in April 2026). One agent + eight MECE skills, pressure-tested against real categories (NAD+ patches, fiber-cholesterol, GLP-1 companion, nootropics, creatine for women, men's testosterone, natural ED).

## Architecture (plugin layout, May 2026)

```
opps/
├── .claude-plugin/plugin.json   ← manifest
├── agents/
│   └── chad-janis-evaluator.md  ← the operator voice; routes to skills
└── skills/
    ├── tam-analyzer/            ┐
    ├── ltv-cac-analyzer/        │  5 dedicated criterion skills
    ├── format-wedge-analyzer/   │  (one job each, MECE)
    ├── substantiation-analyzer/ │
    ├── pubmed-research/         ┘
    ├── fact-check/              ← verification gate (mandatory)
    ├── idea-screener/           ┐  2 orchestrators
    └── dtc-white-space-finder/  ┘
```

**Flow:** Chad agent → routes to orchestrator (`idea-screener` for batch, `dtc-white-space-finder` for deep) → orchestrator calls criterion skills → every output runs through `fact-check` before scores lock.

## Agent in this plugin

| Agent | Purpose | Status |
|---|---|---|
| `chad-janis-evaluator` | Operator voice modeled on Chad Janis. Two modes: **idea generation** (5-axis format-flip lens, $10B TAM filter, personal-friction test) and **idea evaluation** (routes to skills, synthesizes verdict in Chad's voice). Refusal patterns and operating principles encoded. | v1 |

## Skills in this plugin

| Skill | Purpose | Lines | Status |
|---|---|---|---|
| `tam-analyzer` | Multi-pool TAM analysis with mandatory authoritative-source verification (10-K filings, named CEO interviews, named industry-research firms; third-party trackers flagged unreliable). Outputs TAM /10. | ~200 | v1 |
| `ltv-cac-analyzer` | 36-mo cohort math, CAC ceiling vs industry-floor channel benchmarks, sister-SKU bundle math. Hard 3x LTV/CAC gate. Outputs LTV/CAC /10. | ~210 | v1 |
| `format-wedge-analyzer` | Format moat depth (Step 3b 0-9), 5-axis flip framework (Speed × Visibility × Sociality × Framing × Aesthetic), Step 4c palatability gate (mandatory for daily ingestibles), manufacturing/COGS estimation. Outputs Format wedge /10 + Taste-retention /10 + COGS. | ~290 | v1 |
| `substantiation-analyzer` | Maps evidence (via `pubmed-research`) to defensible claim language. ICP-match scoring, dose/form match, banned-phrase check (FDA/FTC). Outputs PubMed substantiation /10 + binary defensibility gate. | ~240 | v1 |
| `pubmed-research` | NCBI E-utilities wrapper with 1–5 evidence quality scoring. Returns API-verified studies; never fabricates citations. | ~274 | v1 |
| `fact-check` | Verification gate. Re-fetches URLs, re-resolves PMIDs, cross-checks numerical claims against public-statement constraints, flags fabricated Reddit threads. Mandatory after every other skill output. | ~210 | v1 |
| `idea-screener` | Batch orchestrator. Spawns parallel agents per (idea × criterion), calls the 5 criterion skills + fact-check, writes per-idea Notion sub-page under "💡 Idea Pipeline" parent, outputs ranked comparison matrix. | ~250 | v1 |
| `dtc-white-space-finder` | Deep 6-gate audit on ONE idea. v6 thin orchestrator: delegates Steps 1a/3a/3b/4a/4b/4c/5 to dedicated skills; native logic for Step 1b (incumbent teardown), Step 2 (friction scan), Step 6 (positioning frames). 8 laws encoded. | ~310 | v6 |

## Install

This is a Claude Code plugin. Two install options:

**Option A — symlink (keeps repo at `~/Desktop/opps` as source of truth):**

```bash
ln -s ~/Desktop/opps ~/.claude/plugins/opps
```

**Option B — copy:**

```bash
cp -R ~/Desktop/opps ~/.claude/plugins/opps
```

Then restart Claude Code. The plugin auto-loads:
- The `chad-janis-evaluator` agent (invokable via the Agent tool, triggered by phrases like "what would Chad do," "Chad-eval," "screen these ideas")
- All 8 skills (auto-discovered from `skills/` via SKILL.md frontmatter keywords)

Verify with `/plugin list` (you should see `opps` enabled) or by invoking Chad with "what would Chad do."

## Two entry points

**For batch idea screening (10-30 ideas at a time):**
```
"Screen these 12 ideas: [list]"
→ idea-screener
→ spawns 60 parallel agents (12 ideas × 5 criteria each)
→ writes 12 sub-pages under "💡 Idea Pipeline" parent
→ outputs ranked comparison matrix
→ recommends top 3 for deep audit
```

**For deep audit on ONE idea:**
```
"Should I build [specific idea]?"
→ dtc-white-space-finder v6
→ runs all 6 gates (delegating to dedicated skills + native synthesis)
→ outputs GREEN/YELLOW/KILL verdict
→ hands off to mckinsey-consultant (business case) or offer-positioning (wedge messaging)
```

## The eight laws (encoded in dtc-white-space-finder)

1. **Format is the moat, not features.** Greens → gummies. Soap → cold-process bars. New format > better incumbent.
2. **The origin signal is friction with the ritual, not the molecule.** Sensory, ritual, identity, compliance — not functional gaps.
3. **LTV:CAC ≥3 ceiling, set on day one.** Work backward from the ceiling, not forward from launch.
4. **Position as best friend, not replacement.** Grüns + GLP-1, not Grüns vs GLP-1.
5. **Format-claim mismatch is the silent killer.** Format must physically deliver the dose required for the claim. NAD+ patches died here.
6. **Saturated ≠ early-but-noisy.** Many entrants ≠ good entrants. Default to teardown of incumbent execution before declaring KILL.
7. **Format gap ≠ format moat.** A 6-month-to-copy format is a window, not a wedge. Score moat depth (time/capital/IP); name a second moat if format is shallow.
8. **Taste IS the retention engine for daily-use ingestibles.** AG1's $1.2B valuation is built on flavor execution. Bitter actives (Tongkat Ali, KRG, ashwagandha, Pycnogenol, fenugreek) require microencapsulation or concentrate-extracts; afterthought flavoring kills daily-ritual products at day 30.

## The six sequential gates

| Step | Gate | Native or delegated |
|---|---|---|
| 1a | Category surface scan + TAM | Delegated to `tam-analyzer` |
| 1b | Incumbent execution teardown (MANDATORY — 9 layers per incumbent) | Native to `dtc-white-space-finder` |
| 2 | Friction scan (sensory / ritual / identity / compliance) | Native to `dtc-white-space-finder` |
| 3a | Format candidate generation | Delegated to `format-wedge-analyzer` |
| 3b | Format moat depth scoring (MANDATORY — 0-9 scale) | Delegated to `format-wedge-analyzer` |
| 4a | Manufacturing & COGS feasibility | Delegated to `format-wedge-analyzer` |
| 4b | Evidence feasibility + claim defensibility | Delegated to `substantiation-analyzer` (which calls `pubmed-research`) |
| 4c | **Flavor / palatability gate (MANDATORY for daily-use ingestibles)** | Delegated to `format-wedge-analyzer` |
| 5 | LTV:CAC ceiling math | Delegated to `ltv-cac-analyzer` |
| 6 | Best-friend positioning frames (ranked, not binary) | Native to `dtc-white-space-finder` |
| Fact-check | Verification of every delegated and native output | Wrapped by `fact-check` |

## What's been pressure-tested

| Category audited | Verdict | Skill version | Key learning |
|---|---|---|---|
| NAD+ patches for energy | KILL | v1 | Format-claim mismatch: passive transdermal can't deliver clinical dose. Drove fifth law. |
| Sour multivitamin gummies | KILL | v1 | Single-axis differentiation isn't friction resolution. Gimmick filter. |
| Nootropics (broad) | KILL | v2 | FTC enforcement risk + saturation + sub-clinical evidence patterns. |
| Nootropics (perimenopause cognition narrow) | YELLOW with timing risk | v2 | Window closing — Qualia trial registered. |
| Fiber for cholesterol | GREEN with paths A/B/C | v2 | Strongest evidence base of any audit; FDA-qualified health claim. |
| Creatine for women | YELLOW (Bloom moat) | v2 | Brand-layer scan revealed Bloom is at $400M revenue — drove sixth law on saturation classification. |
| GLP-1 companion (initial) | KILL | v2 | Wrong verdict — surface-level brand count, no execution teardown. Drove sixth law. |
| GLP-1 companion (rerun) | GREEN with conditions | v3 | Mandatory teardown surfaced sub-clinical doses + execution gaps in SoWell, Whole Health Rx, Lemme. |
| GLP-1 companion (RTD shot) | Shallow moat — needs second moat | v4 | Drove seventh law: format gap ≠ format moat. RTD shot copies in 6-9 months. |
| Testosterone DTC for men 35-55 | YELLOW → CONDITIONAL GREEN (daily morning ritual powder, AG1-template) | v4-v5 | Recursive self-check caught RTD shot KSM-66 stability problem at Step 4b; converged on cacao + yerba mate ritual powder. Surfaced Tongkat Ali / KSM-66 bitterness as a flavor-engineering risk that drove eighth law. Round 4 verification audit found systematic Reddit-verbatim fabrication in Wave 1C — drove `fact-check` skill creation. |
| Natural ED for men 35-55 (sister SKU) | CONDITIONAL GREEN (daily evening dark chocolate) | v4-v5 | 5-axis flip framework (Slow + Visible + Shared + Ritual + Pleasurable). Bitter actives (KRG 600mg, Pycnogenol) flagged as flavor risk; cacao matrix itself evidenced via Srivastava 2025 RCT. Drove eighth law. Drove the broader skill suite reorganization (TAM/LTV-CAC/format/substantiation as standalone skills + idea-screener for batch). |

## Skill design principles

- **MECE between skills.** Each criterion has one source-of-truth skill. No overlap.
- **Refuse to KILL on activity alone.** Many entrants ≠ saturated. Always teardown incumbent execution.
- **Refuse to GREEN on format alone.** Score moat depth. Name the second moat if format is shallow.
- **Refuse to GREEN a daily-use ingestible without palatability work.** Bitter actives need microencapsulation or capsule fallback.
- **Refuse to fabricate evidence.** PMIDs must trace to API responses or user-supplied URLs. Reddit verbatims must be Google-indexed.
- **Refuse to ship a graded score without `fact-check` PASS.** Verification is mandatory.
- **Refuse to default to "more research needed."** State the verdict, name the conditions, hand off to next skill.
- **Refuse to nod at founder enthusiasm.** The skills exist to be the unbiased filter.

## Authorship

Built with Claude Opus 4.7. Iterations driven by real audits, not theoretical category review. Each version's patches trace back to a specific failure mode caught in a specific audit run.
