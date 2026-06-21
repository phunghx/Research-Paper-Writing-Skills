# Citation Verification Guide (scite-ddg MCP)

## Goal

Make sure every citation and every factual claim about prior work is real, sound, not retracted, and
correctly characterized. The **scite-ddg** MCP server is the primary engine: it validates references
against authoritative records (Crossref/arXiv), checks retractions, and finds/verifies claim support.
Never fabricate a citation; never cite a paper that scite-ddg reports as `NOT_FOUND` or `RETRACTED`.

## Tools (scite-ddg)

- `mcp__scite-ddg__search_title` — locate a known paper by title; returns ranked candidates with
  DOI, authors, year, venue, abstract, and link.
- `mcp__scite-ddg__search_by_content` — discover papers by topic/keywords (optional `year_from`
  filter); same fields as above.
- `mcp__scite-ddg__get_related_work` — ranked reading list for a topic/abstract, for Related Work
  or background.
- `mcp__scite-ddg__find_citations_for_claim` — candidate papers that could support a claim, each
  with a ready BibTeX entry and a snippet.
- `mcp__scite-ddg__validate_content` — claim-support verdict `SUPPORTED` / `NO_DIRECT_EVIDENCE`
  plus source snippets. Decision support, not proof: always read the snippets.
- `mcp__scite-ddg__validate_reference` — validate BibTeX entries; per-entry verdict
  `VALID` / `MISMATCH` (a field such as year/author/DOI is wrong — corrected value supplied) /
  `NOT_FOUND` (likely fabricated or erroneous) / `RETRACTED`, plus a summary count.
- `mcp__scite-ddg__validate_paper` — audit a whole `.tex`/`.bib`: validates every reference, flags
  any `\cite` key that lacks a matching entry, returns per-reference verdict + summary.
- `mcp__scite-ddg__check_retraction` — `RETRACTED` / `OK` / `UNKNOWN` for a `doi` (preferred) or
  `title`.
- `mcp__scite-ddg__generate_bibtex` — ready-to-paste BibTeX from a `doi` (most reliable) or `title`.

## When to Run

Run this pass after drafting any section that carries citations or factual claims about prior work:

1. Abstract (claims about the field/state of the art).
2. Introduction (task framing, prior-method failure claims).
3. Related Work (every competitor characterization).
4. Method (statements about how prior methods behave).
5. Experiments (factual claims about baselines, datasets, metrics).

## Workflow (scite-ddg primary)

1. **Extract** each claim and its attached citation/reference from the draft into a list.
2. **Reference correctness** — run `validate_reference` on the BibTeX (or `validate_paper` on the
   whole `.tex`/`.bib` to audit every `\cite` at once):
   - `VALID` — keep.
   - `MISMATCH` — apply the corrected field the tool supplies.
   - `NOT_FOUND` — likely fabricated or wrong; drop or replace with a real paper.
   - `RETRACTED` — hard stop; remove the citation and the claim that depended on it.
3. **Retraction** — run `check_retraction` (DOI preferred) on every surviving reference. Any
   `RETRACTED` verdict is a hard stop.
4. **Claim support** — run `validate_content` (or `find_citations_for_claim`) on each factual claim:
   `SUPPORTED` or `NO_DIRECT_EVIDENCE`. Always read the returned snippets; the verdict is a
   heuristic, not proof.
5. **Deep characterization (fallback)** — when an abstract/snippet cannot settle fine-grained
   misattribution (overstatement, wrong mechanism), compare the draft's claim against the cited
   paper's full text from the user's PDFs. If the full text is unavailable, mark the claim
   `unverified` — do not guess.
6. **Generate BibTeX** — use `generate_bibtex` (DOI preferred) to produce a clean entry for any new
   or corrected citation.

## Discovery While Drafting

Use scite-ddg to attach real citations as you write, not only to audit afterward:

1. `search_title` — locate a specific paper you intend to cite.
2. `search_by_content` / `get_related_work` — discover competitors and background for Related Work.
3. `find_citations_for_claim` — attach a real citation to a drafted sentence; verify it actually
   supports the claim (step 4 above) before citing.
4. `generate_bibtex` — produce the bibliography entry once a paper is verified.

## Output: Citation-Verification Table

Return a table for every claim checked:

```
Claim | Cited paper (DOI) | scite-ddg verdict (reference + support) | Evidence (snippet/excerpt + source) | Status
```

Status is one of:

- `supported` — reference `VALID` and claim `SUPPORTED`.
- `misattributed` — reference is real but the claim mischaracterizes it; fix the characterization or
  swap to a correct citation.
- `unsupported` — `NO_DIRECT_EVIDENCE` and no supporting source found; add a citation or
  weaken/remove the claim.
- `not_found` — reference `NOT_FOUND`; likely fabricated, remove or replace.
- `retracted` — reference `RETRACTED`; hard stop, remove the citation and dependent claim.
- `unverified` — scite-ddg unavailable or the full text needed for a characterization check is
  missing.

## Citation Conventions

1. Use APA in-text format: `(Smith, 2023)`, `(Smith & Jones, 2023)`, `(Smith et al., 2023)`.
2. Build paper links as `https://doi.org/{doi}`.
3. Quote the snippet (or the cited paper's actual text) as evidence.
4. Provide a References section listing every paper cited; generate entries with `generate_bibtex`.
5. Never cite a `NOT_FOUND` paper; treat `RETRACTED` as a hard stop.

## Fallback

If the scite-ddg server is unavailable, do not silently pass. Mark the affected claims `unverified`,
fall back to a manual comparison against any cited-paper text the user has provided, and tell the
user which references still need automated checks, so the pass can be re-run once the server is
connected.

## Relation to Paper Review

This pass operationalizes the claim-evidence hard constraint in `references/paper-review.md`
(`[[paper-review]]`): a major claim in Abstract/Introduction is acceptable only when
citation-verified against the cited paper's actual text or backed by this paper's own experimental
evidence.
