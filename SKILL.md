---
name: paper-language
description: "Write, revise, or polish academic manuscript prose (English or Chinese) so it matches the author's own corpus rather than generic AI style. Use for abstracts, introductions, methods, results, discussions, conclusions, reviewer responses and cover letters, and for auditing drafts for AI-ish phrasing, structural signposting, antithesis, over-claiming and Chinglish."
---

# Paper Language Contract

Companion skill to the `dsh-paper-language` plugin. The plugin injects these rules into the system prompt on every turn; this file supplies the workflow for a concrete writing task.

Paths below: `<PLUGIN>` = `$DSH_HOME/plugins/dsh-paper-language` (`DSH_HOME` defaults to `~/.dsh`; on Windows usually `C:\Users\<user>\.dsh`). Confirm the actual path once before running anything.

## When to use

- The user wants manuscript prose written, revised or polished, in English or Chinese.
- The user supplies a draft, a paragraph, or a response to reviewers and wants it to sound like their own writing.
- The user asks how a sentence should be phrased for their field.

## Three fixed actions

1. **Read the rulebook before drafting**: `<PLUGIN>/rules/paper-language.md`
   - Sentence frames: `<PLUGIN>/rules/frames.md`
   - Banned / capped expressions with corpus counts: `<PLUGIN>/rules/banned.md`
   - **For Trichoderma / biocontrol papers, read first**: `<PLUGIN>/rules/domain-biocontrol.md` (193 papers, 11,930 sentences; frame banks for screening and identification, antagonism, colonisation, growth promotion, control efficacy, fermentation optimisation and mechanism — preferred over the generic frames)

2. **Query the corpus when unsure** (built from the author's own PDFs):
   ```
   node "<PLUGIN>/scripts/corpus_search.mjs" "increased yield" --lang en --fn result
   node "<PLUGIN>/scripts/corpus_search.mjs" "微生物 群落" --lang zh
   ```
   Function tags: background / gap / objective / method / result / interpretation / comparison / limitation / conclusion.
   If the corpus is empty, build it: `python "<PLUGIN>/scripts/build_corpus.py" --sci <EN PDF dir> --zh <ZH PDF dir>`

3. **Lint before delivering**:
   ```
   node "<PLUGIN>/scripts/lint.mjs" --file <draft> --lang auto
   ```
   HIGH must reach zero. Judge every MEDIUM and state in the reply why any is kept. Exit code 1 means HIGH findings remain.

## Hard constraints (summary)

1. One claim per sentence — but the claim must carry a mechanism or evidence, not chop the content into short verdicts. The subject is the measured object or the mechanism under discussion, never "this study / this paper / we", and never an abstract noun such as "the two literatures" or "existing treatments".
2. Data before interpretation: object + change + magnitude and unit + comparison base, then at most one calibrated interpretation.
3. Figure and table citations belong in parentheses, attached to the statement they support: … (Fig. 1). Never "see Fig. 1", "as shown in Fig. 1", or "Fig. 1 shows".
4. No "as for X" / "in terms of X" / "with respect to X" framing. Put the object in the subject position. (Chinese: no 就……而言.)
5. No colons in body prose. Use commas, or split the sentence. Colons are for captions and front-matter fields only.
6. Claim strength follows evidence: demonstrate/show > indicate > suggest > imply > may be associated with. Correlation is never written as causation or mechanism.
7. Closed transition set: However / Moreover / In addition / In contrast / Conversely / Therefore / Thus / Collectively (Chinese: 然而 / 此外 / 同时 / 因此 / 综上 / 从而 / 进而). At most one contrastive opener per paragraph.
8. Every significant / 显著 carries a test and a level (P<0.05, LSD, Duncan), otherwise write higher/lower.
9. Sentence length: English 15–32 words (corpus median 24), split above 45; Chinese 35–80 characters (median 59), split above 120.
10. No writing-about-writing, no self-praise, no defensive sentences. Limitations are stated as one fact.
11. **Do not perform structure, do not use antithesis.** No "this unfolds along two lines", "divided into two branches", "on the output side… on the distribution side…", "both literatures share a premise", "first… second…", "the descriptive stage answers what happened". And no "not X but Y", "measured by A, not by B", "depends not on A but on B", "rather than". State the claim that holds; if the negative matters, give it its own sentence as a fact.
12. Do not alter numbers, units, statistics, citations, figure numbers, negation, causal strength or scope. To make a stronger claim, add evidence — do not swap the verb.

## Output conventions

- Deliver usable prose, not a list of suggestions (unless only suggestions were asked for).
- Rewriting is CUT → PRUNE → RECAST → SPLIT, never synonym substitution.
- If a sentence must break a rule (journal requires passive voice, or the author has fixed wording), say why in one line at the end.
- Never weaken or strengthen the scientific claim for style. If a stronger claim is needed, ask for evidence first.

---

*中文版见 [SKILL.zh.md](SKILL.zh.md)。*
