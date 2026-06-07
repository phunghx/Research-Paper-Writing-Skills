# Citation Verification Guide (scite MCP)

## Goal

Make sure every citation and every factual claim about prior work is real, sound, not retracted, and
correctly characterized. Use the **scite** MCP server (`mcp__scite__search_literature`) as the
verification engine. Never fabricate a citation; never cite a paper you have not retrieved through
the tool.

## When to Run

Run this pass after drafting any section that carries citations or factual claims about prior work:

1. Abstract (claims about the field/state of the art).
2. Introduction (task framing, prior-method failure claims).
3. Related Work (every competitor characterization).
4. Method (statements about how prior methods behave).
5. Experiments (factual claims about baselines, datasets, metrics).

## Workflow

1. **Extract** each claim and its attached citation from the draft into a list.
2. **Locate** the cited paper with `mcp__scite__search_literature`:
   - Use specific domain vocabulary, Boolean operators (`AND`/`OR`/`NOT`), and phrase search
     (`"exact phrase"`); broad terms return cross-discipline noise.
   - Plan 3-5 diverse, specific queries to cover the claim's topic.
3. **Read the evidence** by passing `dois` (preferred) or `titles` plus a targeted `term`:
   - `"introduction background"` — motivation/context.
   - `"methods methodology"` — how the study was conducted.
   - `"results findings"` — what was actually found.
   - `"discussion conclusion"` — interpretation.
   Each call returns up to ~5 excerpts; vary `term` to read progressively.
4. **Compare** the draft's claim against the actual cited text. Flag misattribution, overstatement,
   or a citation that does not support the sentence it is attached to.
5. **Check `editorialNotices`** for retraction or correction before trusting any paper.
6. **Mark and fix** each item:
   - `supported` — keep as is.
   - `misattributed` — fix the characterization or swap to a correct citation.
   - `unsupported` — add a supporting citation, or weaken/remove the claim.
   - `retracted` — remove the citation and the claim that depended on it.

## Output: Citation-Verification Table

Return a table for every claim checked:

```
Claim | Cited paper (DOI) | scite evidence (quoted excerpt) | Status
```

Status is one of `supported` / `misattributed` / `unsupported` / `retracted` / `unverified`.

## Citation Conventions (from scite MCP)

1. Use APA in-text format: `(Smith, 2023)`, `(Smith & Jones, 2023)`, `(Smith et al., 2023)`.
2. Build paper links as `https://doi.org/{doi}`.
3. Use full-text excerpts and Smart Citation snippets (actual quoted text) as evidence.
4. Provide a References section listing every paper cited.
5. Never cite a paper not retrieved through scite.

## Fallback

If the scite MCP server is unavailable, do not silently pass claims. Mark every unchecked item
`unverified` in the table and tell the user that citation verification could not run, so they can
re-run it once the server is connected.

## Relation to Paper Review

This pass operationalizes the claim-evidence hard constraint in `references/paper-review.md`
(`[[paper-review]]`): a major claim in Abstract/Introduction is acceptable only when scite-verified
or backed by this paper's own experimental evidence.
