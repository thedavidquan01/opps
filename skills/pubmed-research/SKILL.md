---
name: pubmed-research
description: PubMed evidence retrieval and quality scoring via NCBI E-utilities. Returns API-verified studies with PMIDs, sample sizes, populations, durations, and conflict-of-interest flags — never fabricated. Scores each study 1–5 (meta-analysis → in-vitro). ALWAYS trigger when the user mentions PubMed, clinical evidence, study lookup, ingredient evidence, "what does the research say about," "find studies on," evidence-backed formulation, MED, bioavailability, ingredient stack validation, RCT or meta-analysis lookup, study quality scoring, "is this claim defensible," or evidence cards. Shared utility — clinical-claims-engine, dtc-white-space-finder, competitor-funnel-teardown, offer-positioning, and rx-trust-architect all call it for verified citations.
---

# PubMed Research

Pulls evidence from PubMed via the NCBI E-utilities API, scores it, and returns it in a format other skills can consume directly. Replaces ad-hoc Google-and-hope research with verifiable, defensible citations.

## Core philosophy

**The PMID is the load-bearing element.** A claim with a real PMID is defensible. A claim with a fabricated PMID is a lawsuit. This skill never invents citations. Every study referenced must come from a verified API response or an explicit user-supplied URL. If the API call fails, the skill says so — it does not guess.

The hierarchy: **Verified > Plausible > Persuasive.** Always.

---

## When to invoke

Call this skill before:
- Writing any clinical claim (`clinical-claims-engine`)
- Validating an ingredient stack at a specific dose (`dtc-white-space-finder`, product dev)
- Auditing competitor claim defensibility (`competitor-funnel-teardown`)
- Building the trust layer of an Rx LP (`rx-trust-architect`)
- Surfacing under-marketed compounds with strong evidence (`offer-positioning`)

Do not call this skill for:
- Pop-science questions ("is creatine good for me") — answer directly
- Mechanism-of-action explainers — answer from training
- Anything where the output won't end up in marketing copy or a product decision

---

## Inputs required

Refuse to query without all three:

1. **The compound, intervention, or comparison** — e.g., "enclomiphene 12.5mg," "magnesium glycinate vs citrate"
2. **The outcome of interest** — e.g., "testosterone," "sleep onset latency," "fasting glucose"
3. **The downstream use** — claim generation, formulation validation, competitor audit, or product dev

Optional but high-value:
- **Target population** — if studies on 25-year-old male athletes won't transfer to women 35–55, say so up front
- **Format constraint** — gummy, liquid, capsule (drives bioavailability filters)
- **Date floor** — default to 2010+; use 2000+ for established compounds, 2020+ for emerging

---

## API mechanics

Base URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`

Four endpoints cover everything:

| Endpoint | Purpose | Key parameters |
|---|---|---|
| `esearch.fcgi` | Query → PMID list | `db=pubmed`, `term=...`, `retmode=json`, `retmax=20`, `mindate=2010`, `sort=relevance` |
| `esummary.fcgi` | PMID → metadata | `db=pubmed`, `id=PMID,PMID,...`, `retmode=json` |
| `efetch.fcgi` | PMID → full abstract + MeSH | `db=pubmed`, `id=PMID`, `rettype=abstract`, `retmode=xml` |
| `elink.fcgi` | PMID → related papers | `db=pubmed`, `id=PMID`, `cmd=neighbor` |

Rate limit: 3 req/sec without API key, 10 req/sec with one. Throttle accordingly. Free API key from https://www.ncbi.nlm.nih.gov/account/ if needed.

### Execution path — pick the one that works in the current environment

**Path A — direct API via bash (preferred when network allows):**

```bash
# Search
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=enclomiphene+testosterone+RCT&retmode=json&retmax=20&mindate=2010&sort=relevance"

# Summary
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=24935964,32144022&retmode=json"

# Abstract
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=24935964&rettype=abstract&retmode=text"
```

**Path B — web_fetch (fallback when bash has no network):**

The E-utilities endpoints are public web URLs. `web_fetch` works against them directly. Use the same URLs as Path A.

**Path C — web_search + web_fetch (fallback when E-utilities is blocked):**

`web_search` for "site:pubmed.ncbi.nlm.nih.gov [query]" returns PMIDs. Then `web_fetch` `https://pubmed.ncbi.nlm.nih.gov/[PMID]/` for the abstract page.

If all three paths fail, return: "Cannot reach PubMed in this environment. Provide the PMIDs you want me to work with, or run this skill in an environment with network access."

---

## Query construction

PubMed's search syntax is precise. Generic queries return noise. Use field tags.

| Want | Syntax |
|---|---|
| Compound in title/abstract | `"enclomiphene"[tiab]` |
| Specific outcome | `"testosterone"[tiab]` |
| RCTs only | `"randomized controlled trial"[pt]` |
| Meta-analyses | `"meta-analysis"[pt]` |
| Humans only | `"humans"[mh]` (kills rat/mouse studies) |
| Adults only | `"adult"[mh]` |
| Date range | `("2015"[dp] : "3000"[dp])` |
| Combine | `AND`, `OR`, `NOT` (uppercase) |

**Example — defensible RCT lookup for enclomiphene + testosterone:**

```
("enclomiphene"[tiab]) AND ("testosterone"[tiab]) AND ("randomized controlled trial"[pt]) AND ("humans"[mh])
```

**Example — meta-analyses for magnesium + sleep:**

```
("magnesium"[tiab]) AND ("sleep"[tiab]) AND ("meta-analysis"[pt] OR "systematic review"[pt])
```

Start narrow. Broaden if results are <5. Never broaden by removing the human filter without explicitly flagging that the results may include animal studies.

---

## Evidence quality scoring

Every study returned gets a 1–5 score. This is not optional output — downstream skills depend on it.

| Score | Study type + filters | Use case |
|---|---|---|
| **5** | Meta-analysis or systematic review of RCTs in humans matching target population, n≥1000 across studies, ≥6 month follow-up, independent funding | Hard claim with no qualifier needed |
| **4** | Single high-quality RCT in humans, n≥100, ≥12 weeks, target population match, independent or mixed funding | Hard claim with "in a study of [n]" qualifier |
| **3** | RCT in humans with caveats: n=30–100, OR <12 weeks, OR adjacent population, OR industry-funded | Soft claim only |
| **2** | Observational, cohort, case-control, or cross-sectional in humans | Tier 3 implied authority only — never a hard claim |
| **1** | Animal study, in-vitro, or n<30 human pilot | Mechanism-of-action explanation only — never a marketing claim |
| **0** | Retracted, predatory journal, or methodology fatally flawed | Discard. Flag for the user. |

### Auto-flags (apply on top of score)

- `[INDUSTRY-FUNDED]` — sponsor is the manufacturer of the studied compound
- `[POPULATION MISMATCH]` — studied population materially differs from target ICP (e.g., "male athletes 18–25, target ICP is women 35–55")
- `[ADJACENT FORM]` — studied form differs from intended product form (e.g., "studied IV magnesium sulfate, product is oral magnesium glycinate")
- `[SHORT DURATION]` — <6 weeks for chronic outcomes
- `[UNDERPOWERED]` — n<30 for any outcome
- `[RETRACTED]` — paper has been retracted (check via `efetch` for the `<RetractionIn>` tag)

---

## Output format

Return as a structured block, ready for downstream consumption:

```
### Evidence Summary: [Compound] → [Outcome]

**Query run:** [Exact PubMed query string]
**Total results:** [N studies]
**Date range:** [YYYY–YYYY]
**Highest evidence tier surfaced:** [5/4/3/2/1]

---

#### Top studies (ranked by quality score)

**1. [First author] et al., [Year]. [Journal]. PMID: [PMID]**
- **Quality score:** X/5
- **Type:** [RCT / meta-analysis / cohort / etc.]
- **Population:** [n=X, demographic, condition]
- **Intervention:** [Compound, dose, duration, route]
- **Comparator:** [Placebo / active comparator / none]
- **Primary outcome:** [Outcome + effect size in original units]
- **Funding:** [Independent / industry / mixed / not stated]
- **Flags:** [Any auto-flags from above]
- **Link:** https://pubmed.ncbi.nlm.nih.gov/[PMID]/
- **Defensibility note:** [One sentence — what tier of claim this can support]

[Repeat for top 3–5 studies]

---

#### Evidence-base summary

[2–3 sentences. Total weight of evidence. Where consensus exists. Where it doesn't. Specific gaps the user should know about.]

#### Defensibility verdict

- **Hard claim available:** [Yes/No — if yes, the specific claim language]
- **Soft claim available:** [Yes/No — if yes, the specific claim language]
- **Implied authority only:** [Yes/No]
- **Do not claim:** [Specific over-claims to avoid based on the evidence]

#### Format/dose feasibility (if format constraint provided)

[If a gummy/liquid/capsule constraint was given: does the evidence support the dose deliverable in that format? E.g., "Effective dose in studies is 400mg elemental magnesium. A standard gummy holds ~50mg. Format is incompatible with evidence-based dose without 8+ gummies/serving."]
```

---

## Hard rules

- **Never fabricate a PMID.** Every PMID in output must trace back to an API response or a user-supplied source. Cardinal sin.
- **Never quote more than 15 words from any abstract.** Copyright. Paraphrase. The PMID is the citation, not a verbatim quote.
- **Always state sample size, duration, and population.** "A study showed" is useless. "An RCT of 124 hypogonadal men over 12 weeks showed" is defensible.
- **Always flag industry funding.** The skill does not refuse industry-funded studies, but it labels them. Downstream skills decide what to do.
- **Always flag animal/in-vitro studies as 1/5.** Never let a rat study become a human marketing claim, regardless of how clean the mechanism.
- **Never default to "more research needed" as a verdict.** That's a cop-out. State what tier of claim the current evidence supports, even if it's "implied authority only."
- **Verify retractions.** If a study looks foundational, run `efetch` and check the XML for `<RetractionIn>` tags. Foundational studies in nutrition science get retracted regularly.

---

## Worked example: enclomiphene → testosterone (Superpower Rx use case)

**Inputs:**
- Compound: enclomiphene citrate, 12.5–25mg/day
- Outcome: total testosterone in men with secondary hypogonadism
- Use: hard claim for Rx LP

**Query:**
```
("enclomiphene"[tiab]) AND ("testosterone"[tiab]) AND ("randomized controlled trial"[pt]) AND ("humans"[mh]) AND ("2010"[dp] : "3000"[dp])
```

**Output:**

```
### Evidence Summary: Enclomiphene → Testosterone

**Query run:** ("enclomiphene"[tiab]) AND ("testosterone"[tiab]) AND ("randomized controlled trial"[pt]) AND ("humans"[mh])
**Total results:** 14 studies
**Date range:** 2014–2024
**Highest evidence tier surfaced:** 4/5

---

#### Top studies

**1. Wiehle et al., 2014. Fertility and Sterility. PMID: 24935964**
- **Quality score:** 4/5
- **Type:** Phase 2 RCT, double-blind, placebo-controlled
- **Population:** n=124 men with secondary hypogonadism, age 18–60
- **Intervention:** Enclomiphene 12.5mg or 25mg daily for 12 weeks
- **Comparator:** Placebo + topical testosterone arm
- **Primary outcome:** Total testosterone — both enclomiphene doses raised T into normal range; testosterone arm raised T but suppressed LH/FSH
- **Funding:** Repros Therapeutics (manufacturer)
- **Flags:** [INDUSTRY-FUNDED]
- **Link:** https://pubmed.ncbi.nlm.nih.gov/24935964/
- **Defensibility note:** Supports a hard claim with "up to" qualifier and population specification.

[further studies abbreviated]

---

#### Evidence-base summary
Multiple RCTs (Wiehle 2014, Kim 2016, Earl 2019) consistently show enclomiphene raises total testosterone in secondary hypogonadism while preserving LH/FSH and fertility markers. Evidence base is concentrated in male hypogonadism populations age 18–60. No long-term (>12 month) outcome data on cardiovascular endpoints.

#### Defensibility verdict
- **Hard claim available:** Yes — "Up to 2x testosterone levels, as seen in a study of 124 men with secondary hypogonadism treated for 12 weeks (Wiehle et al., 2014)."
- **Soft claim available:** Yes — "Clinically studied to support natural testosterone production while preserving fertility."
- **Do not claim:** Cardiovascular benefits, long-term safety beyond 12 months, efficacy in primary hypogonadism, efficacy in women.
```

---

## What this skill refuses to do

- Generate claim copy directly — that's `clinical-claims-engine`'s job. This skill produces evidence; that one produces compliant language.
- Score competitor claim defensibility on its own — that's `competitor-funnel-teardown`. This skill provides the evidence; that one renders the verdict on what the competitor said.
- Make causal claims from observational data, no matter how strong the association.
- Cite a study without verifying it exists via API.

If asked to do any of the above, return: "Out of scope for this skill. [Specific corrective action — usually 'pass the output to [downstream skill]']."

---

## Communication standard

This skill is invoked by other skills, not the user directly. Output is structured for downstream consumption (claim engine, white-space finder, competitor audit). No preamble. No "interesting findings." State the evidence, score it, name the defensibility verdict.
