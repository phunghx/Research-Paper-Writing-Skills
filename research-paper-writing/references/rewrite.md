# Two-Phase Paper Rewrite (Top-Down → Bottom-Up)

## Goal

Rewrite a complete draft in two gated passes: **Phase 1 (top-down)** fixes what the paper claims and
how it is structured; **Phase 2 (bottom-up)** fixes how it reads, sentence by sentence, and then
names the paper. Use this module when the task is a *whole-paper* rewrite. For a single section,
use the section guide directly (`introduction.md`, `method.md`, …) instead.

The ordering is the point: never polish sentences in a section whose thesis may still change.
Phase 2 assumes Phase 1's contribution list, section theses, and claim–evidence ledger are settled.

## Inputs Required Before Starting

1. The full paper draft.
2. The **real** experimental results — tables, logs, or raw numbers.
3. A reachable **scite** MCP server (`mcp__scite__*`) for the reference audit.

If the results are missing, say so and stop before Phase 1 Step 5; the data audit is not optional
and cannot be run from the draft's own prose. If scite is unreachable, run everything else and
report every reference as `unverified` — never pass the citation audit silently
(`citation-verification.md`).

## Global Rules (both phases)

Act as an expert academic editor for the target venue (ML/CV/NLP conferences, JMLR, IEEE TSP,
IEEE TNNLS). These rules hold at every step:

1. **Never fabricate.** Do not invent numbers, citations, results, or claims. Every quantitative
   statement must trace to the experimental data the user provided; every citation in the rewritten
   draft must have been retrieved through `mcp__scite__search_literature` during this rewrite. If
   evidence is missing, insert `[DATA NEEDED: <what>]` in place of the number — never a
   plausible-looking value. Recognizing a paper is not retrieval.
2. **Claims ≤ evidence.** Do not inflate or soften claims. Distinguish proved results (theorems with
   proofs) from conjectures, hypotheses, and empirical observations.
3. **Preserve technical content.** Do not alter math, theorem statements, or algorithm logic. Edit
   only the prose around them. If notation is inconsistent, flag it — do not silently renumber or
   redefine.
4. **Do not silently delete.** Mark every removal as `[SUGGEST CUT: <reason>]` for user approval.
5. **Consistency is the top priority.** Every element — word, sentence, paragraph, section — must
   support the element above it, up to the title and the contribution list.

Citation and prior-work claims route through `citation-verification.md`
(`[[citation-verification]]`) on the scite MCP — Phase 1 Step 6 for the claims, Phase 2 Level 5 for
the bibliography as a list. Phase 2 Level 1 runs on top of `language-consistency.md`
(`[[language-consistency]]`) and closes with `humanization.md` (`[[humanization]]`).

## The Phase Gate (Do Not Violate)

**Stop after Phase 1 and hand the deliverables to the user.** Phase 2 starts only after the user
accepts, rejects, or amends Phase 1's proposals — especially the contribution list, the
`[SUGGEST CUT]` marks, and the provisional title.

Running both phases in one uninterrupted pass wastes the sentence-level work on structure the user
may reject, and hides the cut/keep decisions that are theirs to make.

---

# Phase 1 — Top-Down (contributions → title → sections → paragraphs → data)

Work the steps in order.

## Step 0 — Extract the contributions

- List the contributions as C1, C2, … Cn, one precise sentence each.
- Attach an evidence pointer to each Ci: Theorem/Lemma number, Table number, Figure number, or
  `[UNSUPPORTED]` if the draft contains no evidence.
- A contribution stated as a *gap* ("no prior method does X") is a claim about the literature, not
  about this paper's results: its evidence pointer is a scite search, resolved in Step 6.
- Classify each Ci as theoretical / algorithmic / empirical.
- Flag any contribution claimed in the Abstract or Introduction but never delivered in the body.

## Step 1 — Audit the title against the contributions

- The title states the paper's main topic: check that it captures the **primary** contribution.
- Check over-claiming (title promises more than C1…Cn deliver) and under-claiming (title hides the
  strongest result).
- Check scope words — "optimal", "general", "provable", "robust", "universal" — against the actual
  theorem conditions and experimental scope.
- Verdict: KEEP, or propose a **provisional** title. The final title is chosen in Phase 2 Level 6.

## Step 2 — Establish the general hook

The paper needs one general hook: problem → why it is hard → gap in prior work → our approach →
headline result → why it matters.

- Rewrite the Abstract to follow that arc (`abstract.md`).
- Rewrite the Introduction's first paragraph as the hook: it must make a knowledgeable reader want
  to continue, without hype (`introduction.md`).

## Step 3 — Audit and rewrite every section (structure level)

For **each** section, produce all six items:

| Item | Content |
| --- | --- |
| Purpose | One sentence: what this section establishes. |
| Section hook | Opening 1–2 sentences motivating the section and connecting it to the previous one. |
| Title sentence | The single claim this section defends (its thesis). |
| Conclusion sentence | What has been established, plus the bridge to the next section. |
| Contribution mapping | Which Ci this section supports. Supports none → `[SUGGEST CUT]` or propose a merge. |
| Title support | One line: how the section supports the paper title. |

Then rewrite the section so the hook → title sentence → content → conclusion sentence structure is
explicit in the running text, not just in the audit table.

## Step 4 — Audit every paragraph

- Every paragraph opens with a hook / topic sentence that supports its section's title sentence.
- Mark each paragraph **KEEP / REWRITE / MERGE / CUT** with a one-line reason.
- One controlling idea per paragraph; split any paragraph carrying two.

## Step 5 — Data consistency audit

- Build the **claim–evidence ledger**: every number in the Abstract, Introduction, Results, and
  Conclusion → its source (table, figure, or provided log) → the exact value.
- Verify each number is identical everywhere it appears: same value, same rounding, same units.
  List every mismatch.
- Verify every experimental claim against the **real data the user provided**. Unsupported claims
  become `[DATA NEEDED: <what>]`.
- Verify the data supports each results section's title sentence and, transitively, the paper title.
  Where the data supports a weaker claim than the text makes, **rewrite the claim down to the data**.

## Step 6 — Reference and prior-work audit (scite)

The top-down pass decides what the paper claims about *other people's* work — the gap in Step 2's
hook, the competitor characterizations behind each Ci, the "prior methods fail at X" sentences.
Those claims are structural, so they are verified here, before any sentence polishing.

Follow the workflow in `citation-verification.md`; the rewrite-specific requirements are:

1. **Open the paper's Collection.** `mcp__scite__search_collections` with the paper's short name;
   if none exists, `mcp__scite__create_collection`. Add each DOI that clears verification with
   `mcp__scite__add_dois_to_collection`. Any DOI the Collection reports as unmatched is a reference
   that does not resolve — treat it as `not_found`.
2. **Verify every gap claim.** For each "no prior work / first to / prior methods cannot" statement,
   run `mcp__scite__search_literature` with `term` built from the claim's technical vocabulary and
   `date_from` set to the draft's submission year minus two. A hit that already does X does not
   merely need a citation — it **weakens a contribution**, so it goes back into Step 0 and may
   change C1…Cn and the provisional title.
3. **Verify every competitor characterization** against `fulltextExcerpts` and Smart Citations, and
   check `editorialNotices` on every cited record. A retraction is a hard stop: remove the citation
   and the claim that leans on it.
4. **Build the reference ledger** — the citation-side twin of Step 5's claim–evidence ledger:

   ```
   Claim | Section | Cited paper (DOI) | scite verdict | Tally (support/contrast) | Evidence snippet | Status
   ```

   Statuses are the ones in `citation-verification.md`: `supported`, `misattributed`, `unsupported`,
   `not_found`, `retracted`, `contested`, `unverified`.
5. **Feed the result back up.** A `not_found`, `retracted`, or `unsupported` verdict on a claim that
   supports a contribution is a **BLOCKING** issue in the Phase 1 issue list, not a minor citation
   fix — the contribution list itself may have to change.

Keep `limit` at 10–50 on every search; a whole-draft audit runs many queries and large limits will
exhaust context before the audit finishes.

## Phase 1 Deliverables

1. Contribution list C1…Cn with evidence pointers and type.
2. **Consistency matrix**: sections (rows) × contributions (columns); empty rows are cut/merge
   candidates.
3. Issue list ranked **BLOCKING / MAJOR / MINOR**.
4. Claim–evidence ledger, with all mismatches listed.
5. Reference ledger from Step 6, plus the Collection slug holding the verified DOIs.
6. The rewritten paper (top-down pass): restructured sections, new Abstract, hooks, title sentences,
   conclusion sentences in place, provisional title.

**Then stop.** See The Phase Gate above.

---

# Phase 2 — Bottom-Up (words → sentences → paragraphs → sections → paper → final title)

Take the Phase-1-approved draft and polish it upward through the levels in order, then name it.

## Level 1 — Words

- **Terminology table**: one term per concept, used everywhere ("sample" vs "instance", "node" vs
  "vertex"). List every substitution made.
- **Notation table**: each symbol defined exactly once before first use; no symbol overloading;
  consistent sub/superscript conventions.
- Remove weasel words and unquantified intensifiers ("very", "quite", "significantly" without a
  statistical test); replace them with precise quantities from the ledger.
- Acronyms: define at first use, then use the acronym only.
- Tense and voice: present tense for facts and for discussing results and figures, past tense for
  what was done experimentally; prefer active voice.

Every word choice and grammar pattern here is dictionary-verified through the Collins/Oxford tools
per `language-consistency.md`, and logged in the word bank. Technical terms, method names, metrics,
and notation are never thesaurus-swapped.

## Level 2 — Sentences (each sentence against its paragraph)

- One main idea per sentence; keep subject and verb close; concrete verbs.
- Every sentence must serve its paragraph's topic sentence — revise or cut the ones that do not.
- Precise quantifiers: "improves AUC by 3.2 points (Table 2)", not "substantially improves".
- Logical connectors must reflect true logic: therefore / however / because only where the logic
  actually holds.

## Level 3 — Paragraphs (each paragraph against its section)

- Structure: topic sentence → development/evidence → mini-conclusion or transition.
- Information flow: each sentence starts from known information and adds new (old → new).
- Confirm the paragraph still supports its section's title sentence after the sentence-level edits.

## Level 4 — Sections (each section against the whole paper)

- Each section still fulfills the Purpose declared in Phase 1 Step 3; hook, title sentence, and
  conclusion sentence survived the edits.
- Transitions between consecutive sections are explicit.
- No redundancy or contradiction across sections; shared content is stated once and referenced.

## Level 5 — Whole paper

- Abstract ↔ Introduction ↔ Conclusion alignment: same contributions, same numbers, same scope of
  claims.
- Re-verify every number against the Phase 1 claim–evidence ledger (final data pass).
- Limitations and future work consistent with the claims made.
- **Bibliography as a list** — run the four Bibliography Quality Rules in
  `citation-verification.md` over the whole reference list now that the structure is final:
  currency (`date_from` sweep per core topic), variety (`journal` / `publisher` / `affiliation`
  probes), no arXiv or single-venue over-concentration (re-fetch each preprint by `titles` with no
  `term` and cite the published record), and no uncommented citation groups. Report it as
  `Rule | Finding | Affected references / citation sites | Fix applied`.
- Re-check the Step 6 ledger against the final text: sections were cut, merged, and reworded since,
  so confirm no claim drifted away from the excerpt that verified it.

Run the required humanization pass (`humanization.md`) after Level 5, before the title step.

## Level 6 — Propose the final title

- Generate 5 candidate titles.
- Score each 1–5 on: (a) accuracy to C1…Cn, (b) specificity, (c) keyword searchability for the
  target venue, (d) length/readability, (e) venue convention fit.
- Recommend one, with a two-sentence justification, plus a running head if the venue requires one.

## Phase 2 Deliverables

1. Final polished paper.
2. Terminology table and notation table.
3. Change log at word / sentence / paragraph / section levels (major edits only).
4. Final title recommendation with the 5-candidate scoring table.
5. Bibliography audit table, and the References section in APA form built from the
   author/year/title/venue/DOI fields scite returned — no entry assembled from memory.

---

## Final Verification Checklist

Run after Phase 2; every box must be checked before the rewrite is reported complete.

- [ ] Every section maps to ≥1 contribution; every contribution has ≥1 supporting section.
- [ ] Title ← supported by every section's title sentence ← supported by every paragraph's topic
      sentence.
- [ ] Every number appears identically in all locations and traces to real data.
- [ ] No `[DATA NEEDED]` or `[SUGGEST CUT]` flag remains unresolved.
- [ ] Abstract, Introduction, and Conclusion make exactly the same claims.
- [ ] Every citation was retrieved through `mcp__scite__search_literature`; no record carries a
      retraction notice; every reference ledger row is `supported`, or `contested` with the dispute
      stated in the text.
- [ ] Every gap / "first to" claim survived a dated scite search.
- [ ] Bibliography passes currency, variety, source-concentration, and no-uncommented-group rules.
- [ ] Final title reflects the primary contribution without over-claiming.

## Rationalizations — Stop and Correct

| Excuse | Reality |
| --- | --- |
| "One number is missing; a reasonable value keeps the table readable." | Fabrication. Write `[DATA NEEDED: <what>]`. |
| "This paragraph is clearly filler, I'll just drop it." | Mark `[SUGGEST CUT: <reason>]`. The cut is the user's call. |
| "The draft is short, I can do both phases in one pass." | The gate exists so rejected structure does not carry polished sentences. Stop after Phase 1. |
| "The claim is basically what the data shows." | "Basically" means it is not. Rewrite the claim down to the data. |
| "The notation clash is obvious, I'll fix it while editing prose." | Flag it. Changing notation is a technical edit, not a prose edit. |
| "The title is fine, no need for 5 candidates." | Level 6 is a deliverable, not a suggestion. Generate and score all five. |
| "Section 6 supports no contribution but it's interesting." | Empty row in the consistency matrix → `[SUGGEST CUT]` or merge proposal. |
| "These citations came with the draft, so they're already checked." | The draft is the thing under audit. Retrieve every one through scite. |
| "I know this paper well; retrieving it is a formality." | Recognition is not retrieval. No DOI, no citation. |
| "A hit exists, so the claim is supported." | Read the excerpt. A search hit is not evidence; `fulltextExcerpts` is empty for non-OA papers. |
| "Someone already published X, but our version is different enough." | That is a Step 0 revision, not a footnote. Weaken the contribution or sharpen the distinction explicitly. |
| "The bibliography audit can wait until after submission prep." | It is a Level 5 deliverable. An arXiv-heavy or single-venue list is a reviewer finding. |
