# Related Work Writing Guide

## Goal

Position your work against the most relevant lines of research, and make your novelty easy to verify.

## Workflow

1. List directly competing and recent baseline papers first.
2. Group literature by technical topic (not by publication year alone).
3. For each topic: summarize common paradigm, then key limitation relevant to your challenge.
4. End each topic by clarifying your distinction.

## Topic Design

Use 2-4 focused topics, for example:

1. Task-specific mainstream methods.
2. Methods closest to your core idea.
3. Auxiliary techniques your method builds on.

## Paragraph Template

1. Topic sentence: define scope of this topic.
2. Representative methods: one compact summary.
3. Limitation tied to your target technical challenge.
4. Transition sentence that leads to your method.

## Do and Don't

1. Do compare mechanisms, assumptions, and failure modes.
2. Do emphasize the exact gap your method fills.
3. Do not make Related Work a citation dump. Every cited paper needs its own comment — what it did,
   what it assumed, or where it fails. Never write "In prior work [1,2,3,4,5,6] …"; if several works
   share one property, name that property explicitly so the grouped citation carries information.
4. Do not hide strongest baselines.
5. Do not build the topic coverage out of one group's papers, one conference series, or a stack of
   arXiv preprints — cite the published version when one exists, and search across venues.

## Verification Checks

1. Citations (scite): Related Work is the strongest citation-verification target. Verify every
   competitor is correctly characterized and not retracted with scite via
   `references/citation-verification.md`; avoid a citation dump by keeping only claims that survive
   verification. Use `search_literature` to discover competitors by topic/keywords and to pull the
   author/year/title/venue/DOI fields for their reference-list entries. Run the Bibliography Quality
   Rules here first — Related Work is where currency gaps, single-venue concentration, excess arXiv
   citation, and uncommented citation groups surface.
2. Humanization (Collins/Oxford): run `references/humanization.md` on the connective prose; keep
   method names and technical terms fixed.
3. Language consistency (Collins/Oxford): run `references/language-consistency.md` to validate
   sentence word usage/grammar and give each paragraph a hook, topic, and conclusion; reuse the
   memory word bank so competitor and method names stay identical throughout.

## Checklist

1. Are all strongest/recent competitors covered?
2. Is each topic connected to your problem setting?
3. Is your difference explained in technical terms, not marketing terms?
4. Is citation coverage complete for all core claims?
5. Is every competitor claim citation-verified (`supported`, not `misattributed`/`retracted`)?
6. Does every citation site comment on the work it cites, with no bare `[1,2,3,4,5,6]` groups?
7. Is the coverage current, and spread across venues and groups rather than concentrated in arXiv
   preprints or a single conference series?
