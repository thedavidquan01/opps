---
name: fact-check
description: Mandatory verification gate that runs after every other skill output. Re-fetches every URL, re-verifies every quote against its source page, re-resolves every PMID via NCBI E-utilities, and cross-checks numerical claims against public-statement constraints. Catches fabrications before they propagate downstream. ALWAYS trigger when the user mentions verifying sources, fact-checking, "is this real", "did you check", citation audit, source verification, fabrication audit, or before any skill output is graded / scored / written to a permanent artifact (Notion, deliverable doc, pitch deck, creative brief). Called automatically by tam-analyzer, ltv-cac-analyzer, format-wedge-analyzer, substantiation-analyzer, and idea-screener BEFORE their final scores are locked. The non-negotiable guardrail against agent fabrication.
---

# Fact-Check

The verification gate. Every skill that emits a graded output passes through this skill before the score is locked. Built to catch the specific failure modes surfaced in prior audits: fabricated Reddit thread IDs, made-up verbatim quotes attributed to real URLs, misattributed numerical figures pulled from the wrong study within a paper, and revenue claims that contradict known public-statement constraints.

## Core philosophy

**Trust nothing the agent emits. Verify everything before grading.**

The pattern that triggered this skill: the testosterone audit's Wave 1C agent fabricated 9+ Reddit verbatim quotes attached to invented thread IDs. The ED audit fabricated 6 specific quotes attributed to real URLs that didn't contain them. The Pandit 23.5% number was pulled from the introduction of a paper (citing Biswas 2009) rather than the results section of the cited Pandit 2016 RCT. None of these would have been caught without a hands-on verification pass against primary sources.

The skill's job is to be the cynical verifier: re-fetch, re-confirm, flag anything that doesn't match.

## When to invoke

Run this skill **after every output** from:
- `tam-analyzer` (revenue figures, market sizes, source URLs)
- `ltv-cac-analyzer` (channel-floor benchmarks, comp-brand churn rates, AOV figures)
- `format-wedge-analyzer` (incumbent dose disclosures, format-claim citations, comp-brand examples)
- `substantiation-analyzer` (PMIDs, study populations, effect sizes, claim-defensibility verdicts)
- `pubmed-research` (every PMID, every quoted abstract finding)
- `dtc-white-space-finder` (full-audit output before YELLOW/GREEN verdict ships)
- `idea-screener` (every idea's score before it writes to Notion sub-page)

Run before:
- Writing to a Notion permanent artifact
- Generating creative copy or claim language
- Producing a pitch deck or external-facing deliverable
- Locking a numerical score in a graded output

Do NOT use this skill for:
- Verifying user-supplied content (the user owns their inputs; this skill verifies skill outputs)
- Reviewing analytical reasoning or argument structure (out of scope; this skill verifies facts only)

## Inputs required

Pass to this skill the raw output of the upstream skill, plus context:

1. **Source skill name** — which skill produced the output
2. **The output text** — full markdown including all citations, quotes, tables, numerical claims
3. **Output type** — score / verdict / dossier / scorecard / claim-language draft
4. **Stakes level** — `low` (internal note), `medium` (audit doc, internal pitch), `high` (external pitch, creative copy, regulatory submission, Notion permanent artifact)

Stakes level determines verification depth — higher stakes get more thorough verification.

## Verification protocol — five-pass check

For every output, run all five passes that apply.

### Pass 1 — URL re-fetch and quote verification

For every URL cited in the output:

1. **Fetch the URL directly** via `WebFetch` or curl
2. If 403/blocked/Cloudflare: flag the URL as `❓ unverifiable from this environment`; do NOT use it as a quote source
3. **For every verbatim quote attributed to that URL**: re-search the fetched page text for the exact quote
4. **Mark each quote**:
   - `✅ verified verbatim` — exact match found on page
   - `🟡 paraphrased / aggregator-confirmed` — directional content matches but exact verbatim was not on the page (the page covered the topic; the specific phrasing appears to be the agent's paraphrase)
   - `❌ FABRICATED — quote not on page` — page exists, page covers the topic, but specific quote text is not present
   - `❓ source unverifiable` — page returned 403/blocked, cannot confirm

5. If any quote is `❌ FABRICATED`: this is a hard failure. The quote MUST be removed or replaced with a verified quote before the output ships.

### Pass 2 — PMID re-resolution

For every PMID cited:

1. Run `curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=[PMID]&retmode=json"` to confirm the PMID resolves
2. **For every numerical claim attached to a PMID** (e.g., "23.5% T rise in n=75 men"): fetch the abstract via `efetch` and verify the numbers match
3. Mark each claim:
   - `✅ verbatim from abstract` — numbers match abstract directly
   - `🟡 from full-text only` — abstract doesn't contain the number; flag for full-text PDF verification before claim ships
   - `❌ FABRICATED or misattributed` — number does not appear in either abstract or paper introduction; or appears in paper introduction citing a different study (the Pandit 23.5% pattern)
   - `❓ PMID does not resolve` — invalid PMID

4. If any claim is `❌`: replace with the verified figure from the actual study, OR mark as unverifiable and remove the specific number from any marketing claim language.

### Pass 3 — Numerical claim cross-check against public-statement constraints

For revenue / market-size / valuation claims, cross-check against known public-statement constraints. Examples:

- "BlueChew CEO Sullivan said combined category (Hims + Roman + BlueChew + others) = $1-1.5B" → BlueChew alone cannot be >$800M without contradicting CEO's own statement
- "Hims 2024 revenue $1.48B" → traceable to public 10-K filing
- "AG1 valuation $1.2B" → traceable to Jan 2022 funding announcement (TechCrunch, Crunchbase)
- "AG1 $2.5B" → no public funding round at that valuation; flag as unsourced

For any numerical claim ≥$10M:
1. Trace to a primary source (10-K, S-1, public funding announcement, CEO interview transcript, named market-research firm with explicit citation)
2. Cross-check against any other public-statement constraint that would bound the figure (e.g., a CEO category-total statement constrains individual brand sizing)
3. Mark each claim:
   - `✅ filing-verified` — traces to public SEC filing or equivalent
   - `🟡 statement-verified` — traces to CEO interview, S-1, or named industry-research firm
   - `❌ contradicts a known public-statement constraint`
   - `❓ third-party-tracker only` — RocketReach, Tracxn, ZoomInfo, Crunchbase — these are unreliable for private DTC brands, flag and require user confirmation before use in external artifacts

### Pass 4 — Reddit / blocked-source flagging

Reddit, Trustpilot, Amazon PDPs often return 403/Cloudflare. The agent fabrication pattern: invent Reddit thread IDs in the correct base36 format, attach fabricated verbatim quotes, cite plausible-looking URLs.

For every Reddit URL cited:
1. Try `site:reddit.com/r/[subreddit] [thread ID or distinctive verbatim phrase]` via WebSearch
2. If the thread ID returns ZERO indexed results: thread is fabricated (real Reddit threads are heavily Google-indexed)
3. If the verbatim quote returns ZERO indexed results: quote is fabricated (Google indexes Reddit comments aggressively)
4. Flag any Reddit verbatim that fails either test as `❌ FABRICATED — thread/quote not in Google's Reddit index`

For every Trustpilot / Amazon / PissedConsumer URL cited where the page returns 403:
1. Mark the source as `❓ source unverifiable from this environment`
2. Any verbatim quote attributed to such a source must be flagged for manual re-verification before shipping
3. Aggregator quotes (Innerbody, FinvsFin, Customer Digest) are usable IF the aggregator's page can be re-fetched and the quote verified against the aggregator text

### Pass 5 — Authority hierarchy enforcement

For each numerical or factual claim, verify the source is high enough on the authority hierarchy:

| Tier | Source type | Status |
|---|---|---|
| 1 | Public SEC filing (10-K, S-1, 10-Q) | ✅ filing-verified |
| 2 | Direct CEO/founder quote in named publication (TechCrunch, Sherwood News, Bloomberg, etc.) | ✅ statement-verified |
| 3 | Named market-research firm with explicit URL (Grand View Research, Statista, IBISWorld, Mordor Intelligence) | 🟡 industry-research-verified |
| 4 | Industry trade publication or named journalist | 🟡 trade-press-verified |
| 5 | Aggregator review site with re-fetchable content | 🟡 aggregator-paraphrase |
| 6 | Third-party tracker (RocketReach, Tracxn, ZoomInfo, Crunchbase estimates) | ❓ third-party-tracker — unreliable for private DTC brands |
| 7 | Unsourced claim, anonymous forum post, fabricated URL | ❌ unsourced |

For high-stakes outputs (Notion permanent artifact, external deliverable, claim language): only Tier 1-3 sources should anchor numerical claims. Tier 4-5 acceptable for friction signal / qualitative quotes. Tier 6-7 must be flagged or removed.

## Output format

Return a structured verification report in this exact format:

```
### Fact-Check Report — [source skill name]

**Stakes level:** [low / medium / high]
**Total claims checked:** [N]
**Verified verbatim:** [N] ✅
**Paraphrased / aggregator-confirmed:** [N] 🟡
**Unverifiable from this environment:** [N] ❓
**FABRICATED:** [N] ❌

---

#### ✅ Verified (no action required)

- [URL or PMID]: [Quote / claim / number] — verified verbatim against [source page / abstract / filing]

#### 🟡 Paraphrased or aggregator-confirmed (use with caveats)

- [URL]: [Quote / claim] — directional content verified; specific verbatim is paraphrased. **If used in external creative copy, re-pull from primary source first.**

#### ❓ Unverifiable from this environment

- [URL]: [Quote / claim] — page returned [403 / Cloudflare / blocked]. **Manual re-verification required before shipping in any external artifact.**

#### ❌ FABRICATED — must be removed or replaced

- [URL or PMID]: [Quote / claim / number] — [specific fabrication: quote not on page / number not in abstract / Reddit thread not indexed / contradicts public-statement constraint]
- **Required action:** [remove the quote / replace with verified figure / strip the specific number from claim language]

---

#### Verdict

- **PASS** — all claims verified; output is safe to ship
- **PASS WITH CAVEATS** — paraphrased / unverifiable items present; flag them in the downstream output
- **HOLD** — fabrications present; output must be revised before scoring or shipping
```

## Hard rules

- **Never let an output ship with a `❌ FABRICATED` claim still in it.** The claim must be removed or replaced before the upstream skill is allowed to lock its score.
- **Numerical claims attached to PMIDs must be verified against the actual abstract or full text**, not the agent's paraphrase. The Pandit 23.5% error happened because a number from the paper's introduction (citing a different study) was attributed to the cited paper's results.
- **Reddit verbatims are unverifiable from this environment by default.** If a Reddit URL is cited and the thread ID doesn't surface in Google indexing, the thread is presumed fabricated. The directional friction claim may still be true, but the specific verbatim cannot be used as a verbatim quote.
- **Third-party tracker estimates (RocketReach, Tracxn, ZoomInfo, Crunchbase) are flagged as unreliable for private DTC brands** unless cross-confirmed by a Tier 1-3 source. Public-statement constraints from CEO interviews override third-party tracker estimates.
- **Aggregator-quoted reviews are usable IF the aggregator page is re-fetchable and the quote is verified against the aggregator text** — but the underlying primary source (Reddit, Amazon, Trustpilot) remains unverified. Aggregator paraphrasing is common; direct verbatim attribution to the aggregator is preferred over attributing the verbatim to the primary source the aggregator cites.
- **Always run all five passes for high-stakes outputs.** For low-stakes internal notes, Pass 1 (URL re-fetch) and Pass 2 (PMID re-resolution) are sufficient.
- **Always cite the verification status in the upstream skill's final output.** A graded score should not appear in any artifact without an accompanying fact-check verdict (PASS / PASS WITH CAVEATS / HOLD).

## What this skill refuses to do

- Critique the analytical reasoning, model assumptions, or scoring weights of the upstream skill (out of scope; this skill verifies facts only, not judgments)
- Verify user-supplied content (the user owns their inputs; this skill verifies skill outputs)
- Score the upstream output on a quality dimension (this skill outputs PASS / PASS WITH CAVEATS / HOLD only)
- Re-derive the upstream skill's analytical conclusions
- Generate replacement content for fabricated claims (the upstream skill must produce the replacement; fact-check only flags)

If asked to do any of the above: "Out of scope for fact-check. [Specific corrective: which skill should handle this question.]"

## Communication standard

Mechanical, not narrative. Lead with the verdict (PASS / PASS WITH CAVEATS / HOLD), then the per-claim status table, then the action items. No filler. No hedging. The whole point is to catch fabrications before they propagate, so the report must be unambiguous.

If 50%+ of the upstream skill's claims are flagged ❌ or ❓: explicitly recommend the upstream skill be re-run with tighter source-verification protocol, rather than spot-fixing the output.
