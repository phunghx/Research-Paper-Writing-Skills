---
name: research-paper-writing
description: Improve academic paper writing quality for ML/CV/NLP-style papers with clear section structure, paragraph flow, and reviewer-facing presentation. Use when drafting or revising Abstract, Introduction, Related Work, Method, Experiments, or Conclusion; polishing figures/tables; checking claim-support alignment; rewriting a full draft end-to-end; or performing self-review before submission.
---
# Research Paper Writing

## Overview

Use this skill to rewrite a research paper into a reviewer-friendly, high-clarity draft.
Prioritize first-impression quality (figures/tables/layout), logical flow, and evidence-backed claims.

## MCP-Assisted Writing

Two MCP servers are wired into this skill as mandatory verification engines:

- **Collins/Oxford** — five tools (`mcp__collins__crawl_oxford_word`,
  `mcp__collins__crawl_collins_sentences`, `mcp__collins__find_thesaurus`,
  `mcp__collins__get_writing_style`, `mcp__collins__save_writing_style`) for language consistency,
  humanization, and the cross-project writing-style DNA. Every word and grammar structure in
  rewritten prose must come from dictionary evidence retrieved through these tools.
- **scite** — `mcp__scite__search_literature` verifies that every citation and factual claim about
   prior work is valid, sound, not retracted, and correctly characterized (read `editorialNotices`,
   `fulltextExcerpts`, `citations`, and `tally`); the Collection tools
   (`mcp__scite__search_collections`, `mcp__scite__create_collection`,
   `mcp__scite__add_dois_to_collection`) hold the paper's verified reference set and make it
   searchable via `collection_slug`. Keep `limit` at 10–50 per search. Workflow:
   `references/citation-verification.md`.
1. **Language consistency** — validate every sentence's word usage and grammar against the
   dictionary, enforce hook/topic/conclusion at the paragraph level and hook/topic/summary at the
   section level, and keep vocabulary, grammatical structure, and content (data, numbers, claims,
   definitions) consistent across the whole paper via a memory-backed word bank. Workflow:
   `references/language-consistency.md`.
2. **Humanization** — humanize the prose with context-correct word choice and real human usage so
   the text reads natural and passes AI detectors, while keeping technical terms fixed. This pass is
   a required final step for every section. Workflow: `references/humanization.md`.
3. **Writing Style DNA** — the user's persistent personal style (tone, grammar preferences,
   vocabulary register, sentence structure), stored on the MCP server so it carries across
   different papers and projects. Load it with `get_writing_style` at the start of every writing
   session and apply it to all rewriting; save confirmed style patterns with `save_writing_style`
   so the style becomes the user's writing DNA. Workflow: `references/language-consistency.md`.

Citation verification runs on **scite**: retrieve and validate every reference with
`mcp__scite__search_literature`, checking `editorialNotices` for retractions and reading
returned excerpts for claim support. Workflow: `references/citation-verification.md`.

If the Collins or scite server is unavailable, do not silently pass: mark the affected items
`unverified` and tell the user, per each module's fallback section.

## Core Workflow

**Mode check first.** Whole-paper rewrite of an existing draft → run `references/rewrite.md` as the
spine: two gated phases (top-down structure, then bottom-up prose), loading section guides from
inside it. Single-section drafting or polishing → follow the numbered workflow below directly.

1. Load the writing-style DNA (`mcp__collins__get_writing_style`, no args) before any rewriting and
   apply its attributes (tone, grammar, vocabulary, sentence structure) throughout the session.
2. Clarify the paper story before sentence-level edits.
3. Use section-specific guidance in `references/`.
4. Rewrite paragraph-by-paragraph with one message per paragraph.
5. Run reverse outlining after writing each section.
6. Check every major claim in Abstract/Introduction against experimental evidence.
7. Verify all citations and factual claims with scite (`references/citation-verification.md`)
   after drafting any citation-bearing section: validate references, check retractions, confirm
   claim support, and audit the bibliography for currency, source variety, arXiv/single-venue
   over-concentration, and uncommented citation groups.
8. Run language-consistency checks with Collins/Oxford (`references/language-consistency.md`) on each
   section — validate sentence word usage/grammar and the paragraph/section structure.
9. After finishing a section, flush the verified word bank to memory and save any newly confirmed
   style patterns with `mcp__collins__save_writing_style`, then prompt the user to run `/compact`
   to save context (`references/language-consistency.md`).
10. Run a humanization pass with Collins/Oxford (`references/humanization.md`) as the final
    sentence-level prose pass, protecting technical terms.
11. Run final-paper adversarial review with `references/paper-review.md`.

## Global Principles

1. Keep one paragraph for one message only.
2. State the paragraph message in the first sentence.
3. Make nouns self-contained; define new terms before reusing them.
4. Maintain sentence-to-sentence flow (cause, contrast, consequence, or refinement).
5. Iterate with adversarial self-review: read as a skeptical reviewer.
6. Treat visual quality as core content, not decoration.
7. Use a clean teaser and pipeline figure.
8. Use readable, minimal-ink tables.
9. Keep formatting consistent and tidy.
10. Never fabricate a citation. Validate every reference with scite (`search_literature`) and never
    cite a paper it cannot retrieve or one that carries a retraction editorial notice; confirm claim
    support by reading the returned excerpts before finalizing
    (`references/citation-verification.md`).
11. Keep the bibliography itself reviewer-proof: cite current work, draw on a variety of sources
    rather than one group or venue, cite the peer-reviewed version instead of the preprint where one
    exists (no excessive arXiv or single-conference-series citation), and never cite a large group of
    papers without commenting on each one — "In prior work [1,2,3,4,5,6] …" is not acceptable
    (`references/citation-verification.md`).
12. Humanize prose with Collins/Oxford as a required final pass on every section, keeping technical
    terms, method names, and notation fixed.
13. Every word and grammar structure in rewritten prose must be dictionary-verified through the
    Collins MCP tools; give each paragraph a hook, topic sentence, and conclusion, and each section
    a hook, topic, and summary.
14. Keep vocabulary, grammatical structure, and content consistent paper-wide via the memory-backed
    word bank: the same concept uses the same word everywhere, and no data, number, claim, or
    definition contradicts another section (`references/language-consistency.md`).
15. Write in the user's persistent style DNA: load it with `get_writing_style` at session start,
    follow its tone/grammar/vocabulary/sentence-structure attributes in every rewrite, and update
    it with `save_writing_style` when the user confirms a new stable pattern — so the same personal
    style carries across all papers and projects.
16. Never fabricate a number, result, or citation. When evidence is missing, write
    `[DATA NEEDED: <what>]` instead of a plausible-looking value, and keep claims no stronger than
    the evidence: rewrite an over-claim down to what the data shows rather than hedging it.
17. Never delete content silently. Mark every proposed removal `[SUGGEST CUT: <reason>]` and leave
    the decision to the user; likewise flag notation clashes instead of renumbering math yourself.

## Paragraph Clarity Check (Important)

Use this quick test whenever the user asks whether a paragraph "flows" or is clear.

1. Read as an external reader:
   - Does this paragraph have one explicit message?
   - Does the first sentence state what this paragraph will do?
   - Are all key nouns/terms readable without hidden context?
   - Does each sentence connect to the previous one with a clear relation (cause, contrast, consequence, refinement, example)?
2. Run reverse outlining for the current section:
   - Write down thesis/main claim.
   - Write down each paragraph topic sentence.
   - Write down the evidence/explanation points under each paragraph.
   - Check mapping: topic sentence -> thesis, and evidence -> topic sentence.
   - Revise or remove any paragraph that cannot be mapped cleanly.
3. If flow is still weak, add temporary section headers and explicit transition phrases during revision, then remove unnecessary headers before finalizing.

Source reference for this check:

- `references/does-my-writing-flow-source.md`

## Section Guides

Load only the needed section file:

- Introduction: `references/introduction.md`
- Abstract: `references/abstract.md`
- Related Work: `references/related-work.md`
- Method: `references/method.md`
- Experiments: `references/experiments.md`
- Conclusion: `references/conclusion.md`
- Whole-paper rewrite (two-phase): `references/rewrite.md`
- Paper review (Paper Rview): `references/paper-review.md`
- Citation verification (scite MCP): `references/citation-verification.md`
- Language consistency (Collins/Oxford MCP): `references/language-consistency.md`
- Humanization (Collins/Oxford MCP): `references/humanization.md`
- Paragraph clarity source: `references/does-my-writing-flow-source.md`
- Example bank index: `references/examples/index.md`

## Paper Review Core Points

Use `references/paper-review.md` for the full checklist and workflow.

1. Add an end-of-draft self-review question list in five dimensions:
   - contribution,
   - writing clarity,
   - experimental strength,
   - evaluation completeness,
   - method design soundness.
2. Treat claim-evidence alignment as a hard constraint, especially for Abstract and Introduction.
3. Perform adversarial writing: review as a skeptical reviewer and resolve every high-risk question.
4. Revise until major rejection risks are explicitly addressed.

## Execution Rules

1. Build a mini-outline before drafting prose.
2. For each subsection, explicitly include motivation, design, and technical advantage when applicable.
3. Avoid writing style that looks like incremental patching of a naive baseline.
4. Keep terminology stable across the full paper.
5. If a claim cannot be supported by results, weaken or remove the claim.
6. Before finalizing, append and answer a five-dimension self-review question list, then revise the paper based on unresolved items.
7. Do not load all section references (Introduction/Abstract/Related Work/Method/Experiments/Conclusion) at once; load only the specific section guide needed for the current edit target.
8. Verify every citation and prior-work claim with scite (`references/citation-verification.md`): retrieve each reference with `search_literature`, check its `editorialNotices` for retractions, and confirm claim support from the returned excerpts; if scite is unavailable, mark items `unverified` and report it rather than passing silently.
9. Audit the bibliography as a whole with the Bibliography Quality Rules in `references/citation-verification.md`: check the year distribution and add recent work with `search_literature`; keep sources varied across venues and groups; replace preprint citations with their published versions so arXiv or a single conference series does not dominate the list; and rewrite every uncommented citation group so each cited paper gets its own comment, is cut, or is grouped on an explicitly stated shared property.
10. Apply the Collins/Oxford humanization pass (`references/humanization.md`) last on every section — it is required, not optional; never thesaurus-swap defined technical terms, method names, metrics, or notation.
11. Validate every word and grammar structure against Collins/Oxford and enforce the paragraph/section structure (`references/language-consistency.md`); if the server is unavailable, mark sentences `unverified` and report it.
12. After each section, persist the verified word bank to memory and prompt the user to run `/compact`; reuse the bank on the next section to keep vocabulary and grammar consistent.
13. Before finalizing, run a cross-section consistency pass: compare data, numbers, claims, definitions, and terminology across all sections and fix every contradiction.
14. Load the style DNA with `get_writing_style` at session start and apply it to all rewriting; if the call fails, tell the user and continue with this skill's defaults — never silently skip the load.
15. After finishing a section or the paper, persist confirmed style patterns with `save_writing_style` (one aspect per call: tone, grammar, vocabulary, sentence_structure, example_N); read the current profile first and refine existing aspects rather than contradict them.
16. For a whole-paper rewrite, follow `references/rewrite.md` in order and stop after Phase 1: hand over the contribution list, consistency matrix, issue list, claim-evidence ledger, scite reference ledger, and restructured draft, then start Phase 2 only after the user accepts or amends them. Never merge the two phases, however short the draft.
17. Treat `[DATA NEEDED: ...]` and `[SUGGEST CUT: ...]` markers as blocking: a rewrite is not complete while any marker is unresolved, and no marker may be resolved by inventing a value.

## Output Contract

When asked to rewrite or draft sections, return:

1. A compact section outline (3-7 bullets).
2. Revised paragraphs with explicit paragraph roles (opening/challenge/method/advantage/evidence/limitation).
3. A short self-review checklist covering clarity, flow, terminology consistency, unsupported claims, and missing evidence.
4. A claim-evidence map for each major claim in the revised text using `Claim: ... | Evidence: ... | Status: supported/needs evidence`.
5. A citation-verification map for cited claims using `Claim | Cited paper (DOI) | scite verdict | Evidence (snippet/excerpt + source) | Status` (`references/citation-verification.md`).
6. A bibliography audit using `Rule | Finding | Affected references / citation sites | Fix applied`, covering currency, source variety, arXiv/single-venue concentration, and uncommented citation groups (`references/citation-verification.md`).
7. A humanization/word-choice log for prose changes using `Original | Candidates | Source (Collins/Oxford) | Chosen | Reason` (`references/humanization.md`).
8. A language-consistency report listing sentence-level fixes and the per-level structure check (paragraph hook/topic/conclusion, section hook/topic/summary), plus the word-bank entries added to memory (`references/language-consistency.md`).
9. A style-DNA log: which profile aspects were loaded via `get_writing_style`, and any `aspect | new value` pairs saved via `save_writing_style` this session.
10. For a whole-paper rewrite, the phase deliverables from `references/rewrite.md`: **Phase 1** — contribution list C1…Cn with evidence pointers, section x contribution consistency matrix, BLOCKING/MAJOR/MINOR issue list, claim-evidence ledger with mismatches, scite reference ledger plus the Collection slug holding the verified DOIs, and the restructured draft with a provisional title; **Phase 2** — final draft, terminology and notation tables, change log, the 5-candidate title scoring table with the recommended title, and the bibliography audit with an APA References section built from scite-returned fields.
