# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Claude Code plugin** named `opps` — one agent (`chad-janis-evaluator`) plus eight MECE skills. Markdown-only; no build, no test runner, no package manager. Everything ships as prose; the "runtime" is a Claude session that auto-discovers `agents/*.md` and `skills/*/SKILL.md` once the plugin is enabled.

```
opps/
├── .claude-plugin/plugin.json   ← manifest (name=opps, v1.0.0)
├── agents/
│   └── chad-janis-evaluator.md  ← Chad operator voice; routes to skills via the Skill tool
└── skills/                      ← all 8 SKILL.md files live here
```

**v3 of the skill suite + Chad agent layer (May 2026)** — MECE architecture with **5 dedicated criterion skills + 2 orchestrators + 1 verification gate**, all invokable via Chad or directly:

| Component | Role |
|---|---|
| `agents/chad-janis-evaluator.md` | Operator voice modeled on Chad Janis (Grüns founder). Two modes: idea generation (5-axis format-flip lens) and idea evaluation (routes to skills). v1. |
| `skills/tam-analyzer/SKILL.md` | Dedicated criterion: multi-pool TAM analysis with authoritative-source verification. v1. |
| `skills/ltv-cac-analyzer/SKILL.md` | Dedicated criterion: unit economics + hard 3x LTV/CAC gate. v1. |
| `skills/format-wedge-analyzer/SKILL.md` | Dedicated criterion: format moat + 5-axis flip + palatability gate + COGS. v1. |
| `skills/substantiation-analyzer/SKILL.md` | Dedicated criterion: evidence-to-claim-defensibility mapping. v1. Calls `pubmed-research` as a sub-tool. |
| `skills/pubmed-research/SKILL.md` | Sub-tool: raw PubMed evidence retrieval via NCBI E-utilities. v1. |
| `skills/fact-check/SKILL.md` | Verification gate: mandatory after every other skill output. Re-fetches URLs, re-resolves PMIDs, cross-checks numerical claims. v1. |
| `skills/idea-screener/SKILL.md` | Orchestrator: batch screen N ideas, parallel agents per (idea × criterion), per-idea Notion sub-page. v1. |
| `skills/dtc-white-space-finder/SKILL.md` | Orchestrator: deep 6-gate audit on ONE idea. v6 — thin orchestrator that calls the 4 dedicated criterion skills + native logic for Step 1b/2/6. 8 laws encoded. |

`README.md` is the public-facing index. `CHANGELOG.md` is the version history with the **trigger** that drove each bump.

## Build / test / lint commands

**There are none.** This is a markdown-only plugin — no package.json, no Makefile, no test runner. Don't search for one. The only "linting" is human review of the YAML frontmatter and prose against the load-bearing invariants below.

## Install / "run"

This is a Claude Code plugin. Symlink (preferred — keeps this repo as source of truth) or copy into the plugins directory:

```bash
ln -s ~/Desktop/opps ~/.claude/plugins/opps
```

Restart Claude Code. The `chad-janis-evaluator` agent and all 8 skills auto-load. Trigger Chad with phrases like "what would Chad do," "Chad-eval," or "screen these ideas." Skills are auto-discovered from `skills/*/SKILL.md` frontmatter keywords.

## How to "test" a plugin component

Skills and the agent are tested by running them against real categories, not by automated tests:

1. Confirm plugin is installed (`ls ~/.claude/plugins/opps/`) and enabled (`/plugin list`).
2. Open a fresh Claude session.
3. Use one of the trigger phrases listed in the skill's `description:` frontmatter field (every phrase is a discovery surface — preserve all of them when editing).
4. Walk through a real consumer-category audit end-to-end. Watch for: did the skill refuse what it should refuse? Did it run all mandatory sub-gates? Did `fact-check` catch fabrications?
5. If a real audit run exposes a failure mode, that's a **named trigger** — bump the version and document it in `CHANGELOG.md` and the README pressure-test table.

The pressure-test history in `README.md` (table at the bottom) is the canonical record of which audit drove which version bump. Read it to understand why each invariant exists.

## Two entry points (this is the load-bearing UX distinction)

**For batch screening (10-30 ideas):** invoke `idea-screener`. Spawns parallel agents per (idea × criterion). Writes per-idea Notion sub-page under "💡 Idea Pipeline" parent. Outputs ranked comparison matrix with 5 scores /10 per idea (TAM, LTV/CAC, Format wedge, Taste-retention, PubMed substantiation). 1-2 hours for 10 ideas.

**For deep single-idea audit:** invoke `dtc-white-space-finder` v6. Runs all 6 gates by delegating to dedicated skills + native synthesis. Outputs GREEN/YELLOW/KILL verdict. 2-4 hours per idea.

The screener is the triage layer above the deep audit. Workflow: 10-20 ideas → screener → top 3 → deep audit → final 1 → execution.

## Cross-skill dependencies

```
idea-screener
  └── tam-analyzer ──── fact-check
  └── ltv-cac-analyzer ─ fact-check
  └── format-wedge-analyzer ─ fact-check
  └── substantiation-analyzer
       └── pubmed-research ─── fact-check

dtc-white-space-finder (v6)
  ├── Step 1a: tam-analyzer ─── fact-check
  ├── Step 1b: NATIVE (incumbent teardown) ─── fact-check
  ├── Step 2: NATIVE (friction scan) ─── fact-check
  ├── Step 3a/3b/4a/4c: format-wedge-analyzer ─── fact-check
  ├── Step 4b: substantiation-analyzer
  │              └── pubmed-research ─── fact-check
  ├── Step 5: ltv-cac-analyzer ─── fact-check
  └── Step 6: NATIVE (positioning frames) ─── fact-check
```

External sibling skills (not in this repo, referenced by name): `mckinsey-consultant` (full business case after GREEN), `offer-positioning` (wedge messaging), `competitor-funnel-teardown`, `creative-strategist`, `clinical-claims-engine`, `rx-trust-architect`. Don't treat these names as broken links.

## How to edit a skill

1. Edit `SKILL.md` directly. Preserve the YAML frontmatter — the `description:` field is the discovery surface (every trigger phrase matters; removing one silently breaks invocation).
2. **Bump the version with a named trigger.** Every prior version was driven by a specific audit that exposed a specific failure mode. Version bumps without a real failure mode behind them dilute this discipline.
3. Update `README.md` (skill table, version history, pressure-test history) and `CHANGELOG.md` (entry per version with the trigger).
4. Keep MECE strict. If you're tempted to add overlap (e.g., put TAM logic into `format-wedge-analyzer`), STOP and figure out which skill owns the criterion. Add a "delegates to" or "out of scope, use X" note instead.

## Load-bearing invariants — do not relax without explicit user instruction

These are the rules each skill exists to enforce. Softening them defeats the skill.

**Cross-skill (architecture-level):**
- **MECE between skills is non-negotiable.** Each criterion has one source-of-truth skill. Don't replicate TAM logic in format-wedge or unit-economics logic in tam-analyzer.
- **`fact-check` runs after every other skill output before any score is locked.** This is the guardrail against agent fabrication (the Round 4 testosterone-audit lesson — Wave 1C agents systematically fabricated Reddit verbatims and thread IDs).
- **Numerical claims ≥$10M trace to Tier 1-3 sources** (10-K filings, named CEO interviews, named industry-research firms). Third-party trackers (RocketReach, Tracxn, ZoomInfo, Crunchbase estimates) are flagged unreliable for private DTC brands.

**`dtc-white-space-finder` (v6 orchestrator):**
- **Never KILL on activity alone.** Step 1b incumbent teardown is mandatory before any KILL verdict.
- **Never GREEN on format alone.** Step 3b moat depth is mandatory; if shallow, second moat must be named.
- **Never GREEN a daily-use ingestible without Step 4c palatability work.** Bitter actives need microencapsulation or capsule alternative.
- **Always run delegated skills for Steps 1a/3a/3b/4a/4b/4c/5.** Don't replicate inline.
- **Always call `fact-check` on every delegated AND native output** before locking the verdict.
- **The six steps run in order.** Don't reorder or skip.

**`idea-screener`:**
- **Pre-screen filter before spawning agents** (B2B SaaS, sub-$100M TAM, etc. — KILL before wasting agent budget).
- **Spawn parallel agents per (idea × criterion); fact-check every output before scoring.** Sequential = wasted hours.
- **Hard gates override scores:** substantiation FAIL = KILL; LTV/CAC <3x with no structural advantage = KILL; bitter active + no microencapsulation = KILL.
- **Each idea gets its own Notion sub-page** under "💡 Idea Pipeline" parent. Markdown fallback if Notion MCP disconnected.

**`fact-check`:**
- **Never let an output ship with a `❌ FABRICATED` claim.** Must be removed or replaced before upstream skill locks score.
- **Reddit verbatims are unverifiable from this environment by default.** Real Reddit threads are heavily Google-indexed; if a thread ID + verbatim phrase don't surface in Google's Reddit index, the quote is presumed fabricated.

**`pubmed-research`:**
- **Never fabricate a PMID.** Every PMID must trace to E-utilities response or user-supplied URL.
- **Never quote >15 words from any abstract.** Paraphrase. The PMID is the citation.
- The 1–5 quality score and auto-flags are required output, not optional.

**`substantiation-analyzer`:**
- **No human RCT (Tier ≥3) for the load-bearing ingredient at studied dose in matching ICP = KILL.**
- **Population qualifier non-negotiable for hard quantitative claims.**
- **Banned-phrase list non-negotiable** (disease claims, drug-comparison claims, restoration / age-reversal language, unsupported quantitative claims).

**`tam-analyzer`:**
- **Multi-pool framework non-negotiable.** Never anchor on single-figure TAM.
- **Public-statement constraints override third-party tracker estimates.** The BlueChew $800M trap.

**`ltv-cac-analyzer`:**
- **3x LTV/CAC is the floor, not a target.** <3x = KILL or CONDITIONAL with structural advantage.
- **Always run four-churn sensitivity table (8% / 10% / 12% / 15%).** Don't anchor on a single churn assumption.

**`format-wedge-analyzer`:**
- **Bitter active + no microencapsulation + no capsule alternative = KILL** (Law 8).
- **Format moat 0-3 requires named second moat** (Law 7).
- **Always run all four sub-analyses** (moat depth, 5-axis flip, palatability, COGS).

## Tone and refusal posture

These skills are written to **refuse** — refuse to KILL on activity, refuse to GREEN on format, refuse to fabricate evidence, refuse to default to "more research needed," refuse to nod at founder enthusiasm, refuse to ship without fact-check verification. The voice is direct, named, and verdict-first. When editing prose, preserve that posture — hedged language ("could potentially," "it depends") undermines what the skills exist to do.
