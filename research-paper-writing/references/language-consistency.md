# Language Consistency Guide (Collins / Oxford MCP)

## Goal

Make every sentence dictionary-grounded and keep the paragraph, section, and whole paper
structurally and lexically consistent. Use the **Collins/Oxford** MCP as the evidence base: every
word must be used in a sense, part of speech, and grammar pattern the dictionary actually supports,
and the same idea must always be expressed with the same vocabulary and grammatical structure.

This module is about **correctness and consistency**. The `references/humanization.md`
(`[[humanization]]`) module is about **naturalness / AI-detector evasion**. Run both: this one
first to make the language correct and consistent, humanization last to make it read naturally.

Tools (the only MCP tools this skill uses):

- `mcp__collins__crawl_oxford_word` — returns numbered senses, each with part of speech, a
  `[transitive]`/`[intransitive]` grammar label, a definition, and many example sentences (plus
  occasional per-sense synonyms and nearby derived words). There is no separate
  complementation-pattern or register field: confirm patterns (verb complementation such as
  `enable X to do` / `result in X`, preposition collocations, countability, article use) **from the
  example sentences**.
- `mcp__collins__crawl_collins_sentences` — returns a flat list of ~20 real-world sentences with no
  sense grouping. Filter for the sentences that match the intended sense before treating them as
  collocation evidence.
- `mcp__collins__find_thesaurus` — returns synonyms **grouped by context/meaning** (e.g., for
  "demonstrate": "prove — to reveal the existence of" vs "march — public protest"). Pick candidates
  only from the group matching the intended sense, then always re-verify the chosen candidate with
  `crawl_oxford_word`.
- `mcp__collins__get_writing_style` — returns the user's stored writing-style profile as
  `[aspect] (updated date)` blocks (e.g., `tone`, `grammar`, `vocabulary`, `sentence_structure`);
  call with no arguments to load all attributes, or pass `aspect` for one.
- `mcp__collins__save_writing_style` — saves or updates one style attribute per call
  (`aspect` + `value`); use it to persist the user's confirmed style patterns across projects.

## Level 1 — Sentence (word usage + grammar)

Rewrite every sentence so its words and grammar match dictionary evidence. No rewritten word or
grammar structure ships unverified: every content word's sense and every sentence pattern must be
confirmed through the MCP calls and logged in the word bank.

1. Flag each content/function word whose sense, part of speech, or grammar is uncertain.
2. `crawl_oxford_word` to confirm part of speech and intended sense, and to confirm the grammar
   pattern (verb complementation, preposition collocations, countability, article use) from the
   sense's example sentences and `[transitive]`/`[intransitive]` label.
3. `crawl_collins_sentences` to confirm the collocation appears in real human writing (use only the
   returned sentences that match the intended sense).
4. Fix any misuse. If a better-fitting word is needed, `find_thesaurus` for candidates from the
   matching context/meaning group, then re-verify the chosen one with `crawl_oxford_word` before
   using it (never pick a wrong-sense synonym).
5. Record the verified word in the word bank (below) so it is reused consistently.

## Level 2 — Paragraph

Every paragraph must have:

1. **Hook** — an opening that states the stakes or draws the reader into the paragraph's point.
2. **Topic sentence** — one explicit message (extends the global principle "state the message in the
   first sentence"). The hook and topic sentence may be the same sentence when natural.
3. **Consistent body** — every body sentence supports the topic sentence and connects to its
   neighbour with a clear relation (cause, contrast, consequence, refinement, example).
4. **Conclusion sentence** — a closing sentence that resolves the paragraph's point or bridges to
   the next paragraph.

Check: hook → topic → consistent body → conclusion. Remove or rewrite any sentence that does not
support the topic sentence.

## Level 3 — Section

Every section must have:

1. **Hook** — an opening that motivates the section.
2. **Topic** — a clear statement of what the section establishes.
3. **Summary** — a closing that consolidates the section's takeaway and links forward.

Check: all paragraphs in the section support the section topic and are consistent with each other.

## Level 4 — Paper

Keep the whole paper consistent:

1. **Vocabulary** — express the same concept with the same word everywhere; pull from the word bank
   instead of introducing synonyms for defined terms.
2. **Grammar structure** — keep tense/voice conventions, parallel headings, and recurring phrasing
   patterns consistent across sections.
3. **Content** — no claim, definition, or number contradicts another section. Before finalizing the
   paper, run an explicit cross-section pass: compare data, numbers, claims, definitions, and
   terminology across all sections and fix every contradiction.
4. **Style** — every section conforms to the loaded style-DNA profile (tone, grammar preferences,
   vocabulary register, sentence structure); see "Writing Style DNA" below.

## Word Bank (Claude Memory)

Persist Collins/Oxford-verified words so vocabulary and grammar stay consistent across sections and
survive `/compact`.

1. Store the bank as a single `reference`-type memory file (the paper's controlled vocabulary) in
   this project's memory dir, and add a one-line pointer to `MEMORY.md`.
2. Entry format, one line per term:

   ```
   term | part of speech | chosen sense | collocation/grammar pattern | source (Collins/Oxford)
   ```

3. Before checking or writing new sentences, consult the bank and reuse its terms, senses, and
   patterns. Append each newly verified word as you go.
4. Never overwrite a defined technical term, method name, metric, dataset, or notation with a
   synonym — record it in the bank and keep it fixed everywhere.

## Writing Style DNA (Cross-Project)

Persist the user's personal writing style on the MCP server so it carries across different papers
and projects — the user's writing DNA. The word bank above is per-paper; the style DNA is
permanent and paper-independent.

1. **Load** — at the start of every writing session, call `get_writing_style` with no arguments and
   treat the returned attributes (`tone`, `grammar`, `vocabulary`, `sentence_structure`,
   `example_N`) as binding style constraints for every rewrite, alongside the dictionary checks.
2. **Apply** — Level 1–4 rewrites must conform to the loaded profile: voice and sentence-length
   preferences from `grammar`, register from `vocabulary`, overall tone from `tone`, rhythm and
   construction patterns from `sentence_structure` and the stored examples.
3. **Save** — when the user confirms a style choice or a stable recurring pattern emerges
   (preferred connectives, sentence rhythm, recurring grammar structures, characteristic word
   choices), persist it with `save_writing_style(aspect, value)` — one aspect per call, using the
   standard aspect names above. Read the current profile first and refine or extend existing
   aspects; never save a value that contradicts a stored one without the user's confirmation.
4. **Relation to the word bank** — word bank = this paper's terms, senses, and patterns (Claude
   memory, survives `/compact`); style DNA = the user's voice across all papers (MCP server,
   survives across projects). Technical terms, method names, and notation belong in the word bank,
   never in the style DNA.

## Compact Loop (Token Saving)

After finishing the edits for one section:

1. Flush every newly verified word to the word-bank memory file.
2. Update the `MEMORY.md` pointer line if needed.
3. Prompt the user to run `/compact`. The agent cannot invoke `/compact` itself — it is a user
   command — so always do steps 1-2 first, then ask the user to run it.

On the next section, the word bank reloads automatically (via `MEMORY.md`), so vocabulary and
grammar stay consistent across the compaction boundary without re-reading the earlier draft.

## Fallback

If the Collins MCP server is unavailable, mark the affected sentences `unverified`, apply manual
grammar and structure checks (hook/topic/conclusion at paragraph level, hook/topic/summary at
section level, terminology consistency from the existing bank), and tell the user so they can re-run
the dictionary checks once the server is connected — do not silently pass. The style DNA is also
unavailable in that case: continue with the last profile already loaded into context (or this
skill's defaults if none), tell the user, and defer any `save_writing_style` updates until the
server is back.
