# Humanization Guide (Collins / Oxford MCP)

## Goal

Make the prose read like natural human academic writing — varied, idiomatic, and free of robotic
templated cadence — so the content is natural and passes AI detectors, while preserving exact
meaning and technical terminology. Use the **Collins/Oxford** MCP tools as the evidence base for
word choice and natural usage.

Tools:

- `mcp__collins__find_thesaurus` — candidate synonyms for a weak/robotic word, grouped by
  context/meaning; pick only from the group matching the intended sense.
- `mcp__collins__crawl_oxford_word` — numbered senses with definitions, grammar labels, and example
  sentences; judge whether a candidate fits the academic context from its definition and examples.
- `mcp__collins__crawl_collins_sentences` — a flat list of real human example sentences that model
  natural collocations and phrasing; use the ones matching the intended sense.
- `mcp__collins__get_writing_style` — the user's stored style-DNA profile (tone, grammar,
  vocabulary, sentence structure). It defines the target voice: humanize toward the user's own
  style, not a generic human style.

## When to Run

Run this as the final sentence-level pass on every section, after structure and citations are
settled. Humanize connective and explanatory prose only.

## Workflow

1. **Scan for AI-tell signals:**
   - Repetitive, templated cadence and uniform sentence length.
   - Stacked generic connectives (`Moreover`, `Furthermore`, `Additionally` in sequence).
   - Generic intensifiers (`very`, `significantly`, `crucial`) used without content.
   - Unnatural or off-register collocations.
2. **Find a better word (context-correct synonym):**
   - `mcp__collins__find_thesaurus` to list candidates; choose only from the context/meaning group
     that matches the intended sense.
   - `mcp__collins__crawl_oxford_word` on a candidate to confirm from its definition and example
     sentences that it fits the academic context — never pick a wrong-sense synonym.
3. **Model natural usage:**
   - `mcp__collins__crawl_collins_sentences` (plus `mcp__collins__crawl_oxford_word` example
     sentences) to see how the word is actually used by humans, then rewrite to match real
     collocations and phrasing.
4. **Vary rhythm:** mix sentence lengths and replace templated transitions with context-driven ones
   (cause, contrast, consequence, refinement) drawn from `references/does-my-writing-flow-source.md`.
5. **Match the style DNA:** check every rewrite against the loaded `get_writing_style` profile
   (tone, sentence structure, vocabulary register) so the humanized prose sounds like the user, and
   consistently so across all their papers.

## Guardrails (Mandatory)

1. **Protect technical terms.** Never thesaurus-swap defined technical terms, method names, metrics,
   datasets, or notation. Keep terminology stable across the whole paper.
2. **Preserve meaning and claim scope.** Do not introduce any new claim, and do not strengthen a
   claim that `references/citation-verification.md` (`[[citation-verification]]`) has not cleared.
3. **Connective/explanatory prose only.** Humanize the glue between technical statements, not the
   technical statements themselves.

## Output: Word-Choice Log

Return a log for every change made:

```
Original | Candidates | Source (Collins/Oxford) | Chosen | Reason
```

## Fallback

If the Collins MCP server is unavailable, apply manual de-templating (vary rhythm, break stacked
connectives, cut empty intensifiers) and note in the log that example-backed verification was
skipped, so the user can re-run it once the server is connected.
