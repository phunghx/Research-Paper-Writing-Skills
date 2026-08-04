# Citation Verification Guide (scite MCP)

## Goal

Make sure every citation and every factual claim about prior work is real, sound, not retracted, and
correctly characterized. The **scite** MCP server is the primary engine: it validates references
against authoritative records, checks retractions, and finds/verifies claim support.
Never fabricate a citation; never cite a paper that scite reports as `NOT_FOUND` or `RETRACTED`.

## Tools (scite)

- `mcp__scite__search_literature` — Search scientific literature and read full-text content from peer-reviewed papers.

## When to Run

Run this pass after drafting any section that carries citations or factual claims about prior work:

1. Abstract (claims about the field/state of the art).
2. Introduction (task framing, prior-method failure claims).
3. Related Work (every competitor characterization).
4. Method (statements about how prior methods behave).
5. Experiments (factual claims about baselines, datasets, metrics).

## Workflow (scite primary)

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

7. ****Take a careful look at your bibliography and how you cite papers listed in it. Make sure it is current, and cites recent work. Please cite a variety of different sources of literature. Please do not make excessive citation to arXiv papers, or papers from a single conference series. Do not cite large groups of papers without individually commenting on them. So we discourage " In prior work [1,2,3,4,5,6] …"

## Discovery While Drafting

Use scite to attach real citations as you write, not only to audit afterward:
Take a careful look at your bibliography and how you cite papers listed in it. Make sure it is current, and cites recent work. Please cite a variety of different sources of literature. Please do not make excessive citation to arXiv papers, or papers from a single conference series. Do not cite large groups of papers without individually commenting on them. So we discourage " In prior work [1,2,3,4,5,6] …"

## Output: Citation-Verification Table

Return a table for every claim checked:

```
Claim | Cited paper (DOI) | scite verdict (reference + support) | Evidence (snippet/excerpt + source) | Status
```

Status is one of:

- `supported` — reference `VALID` and claim `SUPPORTED`.
- `misattributed` — reference is real but the claim mischaracterizes it; fix the characterization or
  swap to a correct citation.
- `unsupported` — `NO_DIRECT_EVIDENCE` and no supporting source found; add a citation or
  weaken/remove the claim.
- `not_found` — reference `NOT_FOUND`; likely fabricated, remove or replace.
- `retracted` — reference `RETRACTED`; hard stop, remove the citation and dependent claim.
- `unverified` — scite unavailable or the full text needed for a characterization check is
  missing.

## Citation Conventions

1. Use APA in-text format: `(Smith, 2023)`, `(Smith & Jones, 2023)`, `(Smith et al., 2023)`.
2. Build paper links as `https://doi.org/{doi}`.
3. Quote the snippet (or the cited paper's actual text) as evidence.
4. Provide a References section listing every paper cited; generate entries with `generate_bibtex`.
5. Never cite a `NOT_FOUND` paper; treat `RETRACTED` as a hard stop.

## Fallback

If the scite server is unavailable, do not silently pass. Mark the affected claims `unverified`,
fall back to a manual comparison against any cited-paper text the user has provided, and tell the
user which references still need automated checks, so the pass can be re-run once the server is
connected.

## Relation to Paper Review

This pass operationalizes the claim-evidence hard constraint in `references/paper-review.md`
(`[[paper-review]]`): a major claim in Abstract/Introduction is acceptable only when
citation-verified against the cited paper's actual text or backed by this paper's own experimental
evidence.
