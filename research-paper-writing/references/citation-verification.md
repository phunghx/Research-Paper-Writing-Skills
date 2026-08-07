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
6. **Bibliography audit** — run the Bibliography Quality Rules below over the whole reference list
   and every in-text citation site, then fix what fails.

## Bibliography Quality Rules

Verifying that each citation is real is necessary but not sufficient. Take a careful look at the
bibliography as a whole and at how each paper listed in it is actually cited. Reviewers read the
reference list as a signal of how well the authors know the field, so audit it against these four
rules and fix every violation.

### 1. Currency — cite recent work

The bibliography must show the paper engages with the current state of the art, not a snapshot from
several years ago.

- Check the year distribution of the reference list. A survey-heavy or all-older list reads as a
  stale literature review.
- For every core topic (task, competing method family, dataset/benchmark), confirm the most recent
  significant work is cited — use `search_literature` on the topic to find what has appeared since
  the newest reference you already have.
- If a cited method has been superseded, cite the newer work too and say how the newer result
  changes the picture; do not silently rely on the older number.

### 2. Variety — cite a diverse range of sources

Draw from a range of the literature rather than one corner of it.

- Mix venues (different conferences and journals), groups, and communities. Do not build the
  bibliography around a single research group's line of work.
- Include the sources that fit the claim type: journal articles, conference papers, benchmark and
  dataset papers, surveys, and standards/technical reports where relevant.
- Use `search_literature` with several differently-phrased queries per topic; a single query
  returns a narrow slice and quietly produces a lopsided bibliography.

### 3. No over-concentration in arXiv or one conference series

- **Do not make excessive citation to arXiv papers.** When a work has been peer-reviewed, cite the
  published version, not the preprint — use `search_literature` to retrieve the published record
  (venue + DOI) and update the entry. Reserve arXiv-only citations for work that genuinely has no
  peer-reviewed version yet, and keep those to a small minority of the list.
- **Do not draw the bibliography predominantly from a single conference series.** A list that is
  nearly all CVPR, or nearly all NeurIPS, signals a narrow reading of the field. If one venue
  dominates, search for equivalent work published elsewhere and cite it.
- Scan the reference list by source before finalizing; if arXiv entries or one venue dominate, that
  is a finding to fix, not a stylistic preference.

### 4. No uncommented citation groups

**Do not cite large groups of papers without individually commenting on them.** Constructions like
"In prior work [1,2,3,4,5,6] …" are discouraged: they tell the reader nothing about what each paper
did or how it relates to this work.

Fix a citation dump one of three ways:

- **Comment individually** — give each cited work its own clause or sentence stating its specific
  contribution, assumption, or failure mode (this is the preferred fix in Related Work and
  Introduction).
- **Cut** — drop the citations that are not actually load-bearing for the claim.
- **Group with a stated basis** — if several works genuinely share one property, name that property
  explicitly ("Diffusion-based approaches [1,2,3] all assume a fixed noise schedule, which …") so the
  group citation carries information rather than padding.

### Bibliography Audit Output

Report the audit alongside the citation-verification table:

```
Rule | Finding | Affected references / citation sites | Fix applied
```

Cover all four rules — currency, variety, source concentration (arXiv / single venue), and
uncommented citation groups — and state the counts that back each finding (e.g. "18 of 41 references
are arXiv preprints; 9 have published versions, now cited as such").

## Discovery While Drafting

Use `search_literature` to attach real citations as you write, not only to audit afterward: search by
topic/keywords to find candidate papers for a claim or for Related Work background, read the
excerpts to confirm the paper actually supports the point, then cite it. Never cite a paper you have
not retrieved this way.

Build a bibliography that satisfies the quality rules from the start rather than repairing it at the
end:

1. Run several differently-phrased searches per topic so candidates span venues and groups, not one
   cluster.
2. Prefer the peer-reviewed record when `search_literature` returns both a preprint and a published
   version of the same work.
3. Check for newer work before settling on a citation for a "state of the art" or "prior methods"
   claim.
4. When you attach more than two citations to one sentence, either write the per-paper comment then
   and there or cut the extras — do not leave a citation group to be fixed later.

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
6. Cite the peer-reviewed version when one exists; keep arXiv-only citations to work with no
   published version.
7. Every citation site must say something about the work it cites — no uncommented citation groups.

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
