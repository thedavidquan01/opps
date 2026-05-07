---
name: idea-screener
description: Batch idea-screening orchestrator. Takes a list of N consumer-product ideas, spawns parallel agents per (idea × criterion) cell, calls the 5 dedicated assessment skills (tam-analyzer, ltv-cac-analyzer, format-wedge-analyzer, substantiation-analyzer, pubmed-research) with mandatory fact-check gating after each, and writes a per-idea Notion sub-page under the "💡 Idea Pipeline" parent page. Each idea graded out of 10 on five dimensions (TAM, LTV/CAC, Format wedge, Taste-retention, PubMed substantiation). Outputs a comparison matrix ranking ideas by weighted total. ALWAYS trigger when user says "screen these ideas," "compare ideas," "rank these consumer-product opportunities," "which idea should we pursue," "evaluate ideas in batch," "build an idea pipeline," "I have N ideas to triage." Designed for fast triage (10-20 ideas in 1-2 hours) before committing a full dtc-white-space-finder deep audit on top 1-3.
---

# Idea Screener

Batch orchestrator. Takes N consumer-product ideas as input, runs the 5 dedicated criteria skills in parallel per idea, fact-checks every output, and writes a structured Notion sub-page per idea under the "💡 Idea Pipeline" parent page. Outputs a ranked comparison matrix.

## Core philosophy

**Most founders waste time deep-auditing one idea at a time. The screener is the triage layer that runs above the deep audit.**

Workflow:
- 10-20 ideas → idea-screener (1-2 hours, parallel agents) → ranked top 3
- Top 3 → `dtc-white-space-finder` v6 deep audit (4-6 hours per idea)
- Final 1 → execution (`mckinsey-consultant` business case, `offer-positioning` wedge messaging, etc.)

Without the screener, the founder either runs a deep audit on a low-conviction idea (wasted hours) or skips audit entirely on the high-conviction idea (formulation/regulatory/unit-economics blind spots ship to launch).

## When to invoke

Run this skill when:
- User says "screen these ideas" / "compare these ideas" / "rank these opportunities"
- User has 5-30 consumer-product ideas to triage
- User wants a structured Notion pipeline for ongoing idea evaluation

Do NOT use this skill for:
- Deep single-idea audit → use `dtc-white-space-finder` v6 directly
- Fewer than 3 ideas → just run the 5 dedicated skills sequentially; the orchestration overhead isn't worth it for 1-2 ideas
- Non-consumer / B2B SaaS / services / marketplaces — out of scope for this entire skill set

## Inputs required

For each idea in the batch:

1. **Idea name** — short label (e.g., "Men's testosterone daily morning powder")
2. **Category** — consumer category (e.g., "men's testosterone supplement")
3. **ICP** — target consumer (e.g., "men 35-55 TRT-curious")
4. **Format hypothesis** — proposed format (e.g., "daily morning powder, AG1-template")
5. **Formulation** — ingredient stack with doses if known (e.g., "KSM-66 600mg + tongkat 200mg + ...")
6. **Claim hypothesis** — what the product would claim (e.g., "supports healthy testosterone in men 40-70")
7. **Channel mix** — primary acquisition channel (e.g., "creator-led + Meta + Amazon")
8. **Capital level** — total available capital for launch (e.g., "$1M sister-SKU launch")
9. **Optional context** — sister-SKU dynamics, founder audience, existing brand, etc.

Free-form descriptions are acceptable; the skill will extract the structured fields.

## Methodology — five-pass orchestration

### Pass 1 — Pre-screen filter

Before spawning agents, run these instant-kill checks:

| Filter | Kill criterion |
|---|---|
| Non-consumer category (B2B SaaS, marketplace, service) | KILL — out of scope |
| TAM clearly <\$100M (e.g., "supplement for left-handed men over 80") | KILL — non-viable for venture-grade |
| Format already saturated by 3+ at-scale incumbents AND the idea offers no format / claim / brand differentiation | KILL — pre-screen as "better incumbent" trap |
| Ingredient base has zero human RCT evidence | KILL — substantiation gate fails before evaluation |

Surviving ideas advance to Pass 2.

### Pass 2 — Spawn parallel research agents per (idea × criterion)

For each surviving idea, spawn 5 parallel agents:

| Agent | Task | Calls |
|---|---|---|
| **TAM agent** | Pull multi-pool TAM, verify revenue figures against authority hierarchy | `tam-analyzer` |
| **LTV/CAC agent** | Compute unit economics, sensitivity-test by churn, channel-fit verdict | `ltv-cac-analyzer` (takes COGS input from format-wedge agent) |
| **Format-wedge agent** | Score format moat / 5-axis flip / palatability / COGS estimate | `format-wedge-analyzer` |
| **Substantiation agent** | Map evidence to defensible claim language | `substantiation-analyzer` (which calls `pubmed-research`) |
| **Fact-check agent** | Verify every output from the four agents above before scores are locked | `fact-check` |

Total agents per batch run: N ideas × 5 criteria = 5N agents (e.g., 10 ideas = 50 agents in parallel).

### Pass 3 — Mandatory fact-check on every agent output

For every agent return, call `fact-check` BEFORE the score is locked into the comparison matrix. Specifically:

- Every URL re-fetched and quote re-verified
- Every PMID re-resolved via E-utilities
- Every numerical claim cross-checked against public-statement constraints (the BlueChew $1-1.5B category-cap pattern)
- Every Reddit / Trustpilot / Amazon citation flagged as ❓ unverifiable from this environment unless cross-confirmed via aggregator

If fact-check returns HOLD on any agent's output: that score is replaced with `❓ unverified — fact-check failed` in the comparison matrix, and the agent is re-spawned with tighter source-verification protocol.

### Pass 4 — Score aggregation per idea

For each idea, output:

| Dimension | Score /10 | Source skill |
|---|---|---|
| TAM potential | X | `tam-analyzer` |
| LTV/CAC GTM | X | `ltv-cac-analyzer` |
| Format wedge differentiation | X | `format-wedge-analyzer` |
| Taste-retention | X | `format-wedge-analyzer` (sub-score) |
| PubMed substantiation | X | `substantiation-analyzer` |

**Default weighted total:** equal weights (20% per dimension) → 1-10 weighted total per idea.

**Hard gates that override score:**
- Substantiation gate FAIL → idea is KILLED regardless of other scores (no defensible claim = product cannot ship)
- LTV/CAC <3x base case AND no structural-CAC-advantage → idea is KILLED
- Bitter active + no microencapsulation + no capsule alternative → idea is KILLED (Step 4c)
- Format moat 0/9 AND no second moat named → idea downgraded to YELLOW

### Pass 5 — Notion sub-page write + comparison matrix

For each idea, write a sub-page under "💡 Idea Pipeline" parent. Sub-page template below.

If Notion MCP is disconnected: fall back to markdown output in chat with explicit note that user should re-run when Notion is reconnected to write to permanent artifacts.

## Notion sub-page template (per idea)

```
# [Idea name]

## TL;DR

**Weighted total: X.X/10**

| Dimension | Score | Verdict |
|---|---|---|
| TAM potential | X/10 | [PASS / CONDITIONAL / KILL] |
| LTV/CAC GTM | X/10 | [PASS / CONDITIONAL / KILL] |
| Format wedge differentiation | X/10 | [PASS / CONDITIONAL / KILL] |
| Taste-retention | X/10 | [PASS / CONDITIONAL / KILL] |
| PubMed substantiation | X/10 | [PASS / FAIL gate] |

**Recommendation:** ADVANCE TO DEEP AUDIT / HOLD / KILL

---

## Idea inputs

- Category: [...]
- ICP: [...]
- Format hypothesis: [...]
- Formulation: [...]
- Claim hypothesis: [...]
- Channel mix: [...]
- Capital level: [...]

---

## Pass 1 — TAM (from tam-analyzer)

[Full output of tam-analyzer]

## Pass 2 — LTV/CAC (from ltv-cac-analyzer)

[Full output of ltv-cac-analyzer]

## Pass 3 — Format wedge + palatability (from format-wedge-analyzer)

[Full output of format-wedge-analyzer]

## Pass 4 — Substantiation (from substantiation-analyzer)

[Full output of substantiation-analyzer]

## Fact-check log

[Per-claim fact-check status across all four passes — ✅ / 🟡 / ❓ / ❌]

---

## Hand-off

- If ADVANCE: pass to `dtc-white-space-finder` v6 for deep 6-gate audit
- If HOLD: probe specific gap (e.g., "find Tier-1-source revenue figure for X" or "spec microencapsulation plan for Y bitter active")
- If KILL: name the specific kill reason and what would need to change to revive
```

## Comparison matrix output (chat-level)

After all sub-pages are written, output a single comparison matrix:

```
### Idea Pipeline Comparison Matrix — [N ideas screened]

| Rank | Idea | TAM | LTV/CAC | Format | Taste | Substantiation | Total | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | [idea name] | X | X | X | X | X | X.X | ADVANCE |
| 2 | [idea name] | X | X | X | X | X | X.X | ADVANCE |
| 3 | [idea name] | X | X | X | X | X | X.X | HOLD |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

**Top 3 for deep audit:** [list]
**Hold queue (probe specific gap):** [list]
**Killed:** [list] with kill reason

**Notion pipeline:** [link to "💡 Idea Pipeline" parent page]
```

## Hard rules

- **Always run Pass 1 pre-screen.** Don't waste agent budget on pre-filter-killed ideas (B2B SaaS, sub-$100M TAM, etc.).
- **Always run all 5 criteria agents in parallel.** Sequential = wasted hours; parallel = 10-20 min for the batch.
- **Never lock a score without fact-check PASS.** Every agent output goes through `fact-check` before the score is final. Fabricated claims (Reddit verbatims, BlueChew $800M, etc.) cannot enter the comparison matrix.
- **Hard gates override scores:** substantiation FAIL = KILL regardless of other scores. LTV/CAC <3x with no structural advantage = KILL. Bitter active + no microencapsulation = KILL.
- **Each idea gets its own Notion sub-page** (not a row in a database). Sub-page template is mandatory and consistent across ideas.
- **The "Idea Pipeline" parent page is at workspace root**, named "💡 Idea Pipeline" with a 💡 icon. If the Notion MCP is disconnected, fall back to markdown output and flag for the user to re-run when reconnected.
- **Default weights are equal (20% per dimension).** User can specify alternate weights at invocation (e.g., "weight format-wedge at 40%"); skill respects the override but defaults to equal.
- **Sister-SKU economics are surfaced explicitly** when applicable — bundle LTV is computed via `ltv-cac-analyzer`'s Pass 5 and noted in the sub-page.

## What this skill refuses to do

- Run a deep audit on a single idea (use `dtc-white-space-finder` v6)
- Score ideas without fact-check verification
- Skip the substantiation gate (no defensible claim = KILL, regardless of how good TAM/LTV/format/taste look)
- Generate creative copy or marketing positioning for shortlisted ideas (use `offer-positioning`)
- Build a Notion database (the user specified sub-pages under a parent, not a database)
- Score B2B / SaaS / non-consumer-product ideas

If asked to do any of the above: "Out of scope for idea-screener. [Specific corrective.]"

## Communication standard

After the batch run, lead with the comparison matrix and the top 3 for deep audit. Then per-idea sub-page links. End with the kill list with explicit kill reasons.

If 50%+ of the screened ideas are KILLED: explicitly recommend the user re-think the input set (the trigger may be a category misfit or an over-constrained set of frictions / ICPs / formats).

If the top idea's weighted total is <6.0: explicitly recommend the user expand the input set (best of a weak batch is not a reason to advance to deep audit).
