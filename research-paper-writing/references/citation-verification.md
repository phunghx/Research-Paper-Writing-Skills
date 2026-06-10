# Citation Verification Guide (Manual)

## Goal

Make sure every citation and every factual claim about prior work is real, sound, not retracted, and
correctly characterized. This is a **manual** pass — no MCP tool is used. The evidence base is the
actual cited papers: the user's bibliography, PDFs, abstracts, or pasted excerpts. Never fabricate a
citation; never cite a paper whose actual text you have not read or been given.

## When to Run

Run this pass after drafting any section that carries citations or factual claims about prior work:

1. Abstract (claims about the field/state of the art).
2. Introduction (task framing, prior-method failure claims).
3. Related Work (every competitor characterization).
4. Method (statements about how prior methods behave).
5. Experiments (factual claims about baselines, datasets, metrics).

## Workflow

1. **Extract** each claim and its attached citation from the draft into a list.
2. **Locate** the cited paper's actual text from the user's materials — the bibliography, provided
   PDFs, abstracts, or pasted excerpts. If the text is not available, ask the user to provide it
   (the abstract is often enough for a characterization check); if they cannot, mark the claim
   `unverified` — do not guess.
3. **Read the evidence** in the relevant part of the paper:
   - Introduction/background — motivation and context.
   - Methods — how the study was conducted.
   - Results — what was actually found.
   - Discussion/conclusion — interpretation.
4. **Compare** the draft's claim against the actual cited text. Flag misattribution, overstatement,
   or a citation that does not support the sentence it is attached to.
5. **Check for retraction or correction** before trusting any paper: look at the publisher page or
   ask the user if there is any doubt.
6. **Mark and fix** each item:
   - `supported` — keep as is.
   - `misattributed` — fix the characterization or swap to a correct citation.
   - `unsupported` — add a supporting citation, or weaken/remove the claim.
   - `retracted` — remove the citation and the claim that depended on it.

## Output: Citation-Verification Table

Return a table for every claim checked:

```
Claim | Cited paper (DOI) | Evidence (quoted excerpt + source) | Status
```

Status is one of `supported` / `misattributed` / `unsupported` / `retracted` / `unverified`.

## Citation Conventions

1. Use APA in-text format: `(Smith, 2023)`, `(Smith & Jones, 2023)`, `(Smith et al., 2023)`.
2. Build paper links as `https://doi.org/{doi}`.
3. Quote the actual text of the cited paper as evidence.
4. Provide a References section listing every paper cited.
5. Never cite a paper whose content was not actually verified.

## Fallback

If a cited paper's text is not available, do not silently pass the claim. Mark it `unverified` in
the table and tell the user which papers are missing, so they can supply the text and the check can
be re-run.

## Relation to Paper Review

This pass operationalizes the claim-evidence hard constraint in `references/paper-review.md`
(`[[paper-review]]`): a major claim in Abstract/Introduction is acceptable only when
citation-verified against the cited paper's actual text or backed by this paper's own experimental
evidence.
