# Citation Verification Guide (scite MCP)

## Goal

Make sure every citation and every factual claim about prior work is real, sound, not retracted, and
correctly characterized. The **scite** MCP server (`mcp__claude_ai_Scite__*`) is the primary engine:
it searches peer-reviewed literature and returns full-text excerpts and Smart Citation snippets you
verify claims against. Never fabricate a citation; never cite a paper you have not retrieved through
this tool.

## Tools (scite)

- `mcp__claude_ai_Scite__search_literature` — search scientific literature and read full-text
  content/excerpts from peer-reviewed papers. This is the only tool used for citation verification;
  there is no separate reference-validator, retraction-checker, or BibTeX generator — all of that is
  done by reading the fields this tool returns.

## When to Run

Run this pass after drafting any section that carries citations or factual claims about prior work:

1. Abstract (claims about the field/state of the art).
2. Introduction (task framing, prior-method failure claims).
3. Related Work (every competitor characterization).
4. Method (statements about how prior methods behave).
5. Experiments (factual claims about baselines, datasets, metrics).

## Workflow (scite primary)

1. **Extract** each claim and its attached citation/reference from the draft into a list.
2. **Retrieve** — for each reference, call `search_literature` (by title, author, or DOI, whichever
   is most specific) and confirm a matching record exists with the right authors/year/venue/DOI:
   - Found, fields match — keep.
   - Found, a field is wrong (year/author/venue/DOI) — correct it from the retrieved record.
   - Not found — likely fabricated or mistyped; drop the citation or replace it with a real paper you
     can retrieve.
3. **Retraction / editorial notices** — before citing, check the record's `editorialNotices` field.
   Any retraction or correction notice is a hard stop: remove the citation and the dependent claim
   (or, for a correction, verify the claim still holds against the corrected version).
4. **Claim support** — call `search_literature` with a query built from the claim's key terms
   (optionally scoped to the paper's DOI/title) and read the returned full-text excerpts / Smart
   Citation snippets:
   - The snippet text directly supports the claim — `SUPPORTED`.
   - No retrieved excerpt backs the claim — `NO_DIRECT_EVIDENCE`.
   Always read the actual snippet text; the presence of a search hit is not proof by itself.
5. **Deep characterization (fallback)** — when an excerpt cannot settle fine-grained misattribution
   (overstatement, wrong mechanism), pull additional excerpts with a more targeted `term` (e.g.
   "methods methodology", "results findings") or compare against the cited paper's full text from the
   user's PDFs. If the full text is still unavailable, mark the claim `unverified` — do not guess.
6. **Bibliography discipline** — take a careful look at the bibliography and how each paper in it is
   cited. Keep it current and cite recent work; cite a variety of sources rather than concentrating on
   one venue or preprint server; do not over-cite arXiv or a single conference series; do not cite
   large groups of papers without individually commenting on them (avoid "In prior work
   [1,2,3,4,5,6] …").

## Discovery While Drafting

Use `search_literature` to attach real citations as you write, not only to audit afterward: search by
topic/keywords to find candidate papers for a claim or for Related Work background, read the
excerpts to confirm the paper actually supports the point, then cite it. Never cite a paper you have
not retrieved this way.

## Output: Citation-Verification Table

Return a table for every claim checked:

```
Claim | Cited paper (DOI) | scite verdict (reference + support) | Evidence (snippet/excerpt + source) | Status
```

Status is one of:

- `supported` — reference found and matches, and claim is `SUPPORTED`.
- `misattributed` — reference is real but the claim mischaracterizes it; fix the characterization or
  swap to a correct citation.
- `unsupported` — `NO_DIRECT_EVIDENCE` and no supporting source found; add a citation or
  weaken/remove the claim.
- `not_found` — no matching record retrieved; likely fabricated, remove or replace.
- `retracted` — record carries a retraction editorial notice; hard stop, remove the citation and
  dependent claim.
- `unverified` — scite unavailable or the full text needed for a characterization check is
  missing.

## Citation Conventions

1. Use APA in-text format: `(Smith, 2023)`, `(Smith & Jones, 2023)`, `(Smith et al., 2023)`.
2. Build paper links as `https://doi.org/{doi}`.
3. Quote the snippet (or the cited paper's actual text) as evidence.
4. Provide a References section listing every paper cited, in APA reference-list format, built from
   the author/year/title/venue/DOI fields `search_literature` returned for that paper.
5. Never cite a paper that was not retrieved through `search_literature`; treat a retraction editorial
   notice as a hard stop.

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
