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
the dictionary checks once the server is connected — do not silently pass.
