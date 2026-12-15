---
name: paper-language
description: 改论文、润色、降 AI 味、学术表达：中英文论文的写作与修改，覆盖摘要、引言、方法、结果、讨论、结论、审稿意见回复、cover letter；也用于清理 AI 腔（值得注意的是、不是…而是、结构提示语、否定式表述、防御性写作）。Use for writing, revising or polishing academic manuscript prose (Chinese or English), AI-style cleanup, defensive-writing removal, reviewer responses, cover letters.
---

# Paper Language Contract

> **什么时候用**：用户说「改论文 / 润色 / 这段太 AI 了 / 降重 / 审稿意见回复 / 摘要重写」，或直接贴论文正文让你改。
> **When to use**: the user asks to revise or polish manuscript prose, remove AI-sounding phrasing, or answer reviewers.

Companion skill to the `dsh-paper-language` plugin. The plugin injects these rules into the system prompt on every turn; this file supplies the workflow for a concrete writing task.

Paths below: `<PLUGIN>` = `$DSH_HOME/plugins/dsh-paper-language` (`DSH_HOME` defaults to `~/.dsh`; on Windows usually `C:\Users\<user>\.dsh`). Confirm the actual path once before running anything.

## When to use

- The user wants manuscript prose written, revised or polished, in English or Chinese.
- The user supplies a draft, a paragraph, or a response to reviewers and wants it to sound like their own writing.
- The user asks how a sentence should be phrased for their field.

## Four fixed actions

1. **Read the rulebook before drafting**: `<PLUGIN>/rules/paper-language.md`
   - Sentence frames: `<PLUGIN>/rules/frames.md`
   - Banned / capped expressions with corpus counts: `<PLUGIN>/rules/banned.md`
   - If `<PLUGIN>/local/anti-ai-tells.md` exists (local-only supplement, not in the public repo), read it too: twelve patterns that make prose read as machine-written
   - **For Trichoderma / biocontrol papers, read first**: `<PLUGIN>/rules/domain-biocontrol.md` (193 papers, 11,930 sentences)
2. **Defensive-writing sweep** (mandatory when polishing — see the next section). Go sentence by sentence and cut anything that only pre-empts criticism. This step cannot be skipped or done once.
3. **Query the corpus when unsure** (built from the author's own PDFs):
   ```
   node "<PLUGIN>/scripts/corpus_search.mjs" "increased yield" --lang en --fn result
   node "<PLUGIN>/scripts/corpus_search.mjs" "微生物 群落" --lang zh
   ```
   Function tags: background / gap / objective / method / result / interpretation / comparison / limitation / conclusion.
   If the corpus is empty, build it: `python "<PLUGIN>/scripts/build_corpus.py" --sci <EN PDF dir> --zh <ZH PDF dir>`
4. **Lint before delivering**:
   ```
   node "<PLUGIN>/scripts/lint.mjs" --file <draft> --lang auto
   ```
   HIGH must reach zero. Judge every MEDIUM and state in the reply why any is kept. Exit code 1 means HIGH findings remain.

## Defensive-writing sweep (mandatory when polishing)

**Definition**: a sentence whose job is to prevent criticism rather than to advance the argument. It carries no new information; it only shields the author.

**Test (one line)**: remove the sentence — does the argument get weaker?
- Yes → it carries argument. Keep.
- No → it is defence. Delete.
- Unsure → extract the factual content; if what remains is not a checkable fact, delete the whole sentence.

### Twelve kinds of defensive sentence (check each)

| # | Type | Typical markers | Fix |
|---|---|---|---|
| 1 | Frame markers | 需要说明的是 / 需要指出的是 / 应当指出 / 值得说明的是 / 需要补充的是 / 需要承认的是 / 客观地说 / 诚然 / 毋庸置疑 / 不可否认 / 显而易见 / 不言而喻 / 限于篇幅 | Drop the frame; state the fact |
| 2 | Self-set rebuttal | 有人可能会认为 / 这一结论可能被质疑 / 并非没有争议 | Delete; do not raise objections nobody raised |
| 3 | Concession–rebuttal | 虽然……但这并不影响 / 尽管……仍…… / 诚然……但…… | Delete the concession; state a limitation as one fact |
| 4 | Negation-as-self-defence | 本文不宣称 / 不作……推断 / 不设…… / 不识别…… / 不涉及…… / 不予讨论 | State the claim's scope positively, or move the boundary to the end of the Discussion |
| 5 | Paired negation set-up | 不……，也不…… / 没有 A，也没有 B，改变的是 C | Split into two sentences, one fact each |
| 6 | Repeated boundary statements | 本研究仅…… / 受限于…… / 样本量有限 (in every paragraph) | State once (end of Discussion); delete the rest |
| 7 | Conditional disclaimer | 在……条件下才成立 (a disclaimer, not a method condition) | Delete; method conditions belong in Methods |
| 8 | Modesty clauses | 我们认为 / 初步结果表明 / 有待进一步验证 (in every paragraph) | Delete; claim strength follows evidence, not modesty |
| 9 | Vague hedging | 在一定程度上 / 某种程度上 / 大体上 / 一般而言 | Replace with a concrete condition, or delete |
| 10 | Apology before the point | 由于能力所限 / 受时间限制 / 才疏学浅 | Delete; the author's state is not content |
| 11 | Explaining what you did not write | 限于篇幅，不再赘述 / 此处从略 | Delete; either write it or leave it out |
| 12 | Emphasis on importance | 具有重要意义 / 不容忽视 / 值得关注 | Delete; significance comes from data, not adjectives |

English markers to delete the same way:
`it is worth noting` / `it should be noted` / `it is important to note` / `admittedly` / `to be fair` / `needless to say` / `it should be acknowledged` / `it must be admitted` / `one could argue` / `arguably` / `granted that` / `this is not to say` / `to be clear`

### Three treatments

1. **Delete** — the argument survives without it. Most defensive sentences end here.
2. **Turn into a fact** — if the sentence carries information (sample scope, for instance), state it plainly and strip the shell.
   - ✗ `需要说明的是，本研究样本量有限。`
   - ✓ `本研究纳入 3 个区组共 45 株。`
3. **Consolidate** — real boundaries (sample, period, context) are stated once at the end of the Discussion, not in every paragraph.

### Never add defensive sentences while polishing

Polishing must not **add** any of types 1–12. The common failure is adding them in the name of rigour:

- ✗ `需要说明的是，上述结果仍需进一步验证。`
- ✗ `虽然本研究存在一定局限，但这并不影响主要结论。`
- ✗ `需要指出的是，本文的样本量相对较小。`

### Report when delivering

At the end of the reply, list:
- how many defensive sentences were removed
- at least three examples (original → treatment)
- if a defensive sentence was kept, what argument it carries

## Hard constraints (summary)

**Author-specified rules (highest priority)**

A1. Delete any sentence whose only job is to pre-empt criticism. Test: remove it — does the argument get weaker? If not, cut it.
A2. Conclusion first: the first sentence of a paragraph states the claim; reasons and examples follow.
A3. Never use 值得注意的是 / 需要强调的是 / 这并不意味着 / 不能简单地认为 / 综上所述 (or "it is worth noting", "it should be noted", "this is not to say", "to be clear").
A4. Replace hedges (可能 / 在一定程度上 / 某种程度上) with a concrete condition; if no condition can be stated, delete.
A5. Do not answer objections nobody raised. Sample, period and context boundaries are stated once, at the end of the Discussion.
A6. Add no new facts, data or citations. Mark missing content `[to supply]`.
A7. No antithesis: not "not X but Y", and not its variants ("no A, no B, what changed is C", "what really matters is", "looks like X, actually Y", "surface vs substance"). Judge by meaning. No exceptions.
A8. No colons in body prose (captions and front-matter fields excepted).
A9. Avoid negation-as-defence (不作 / 不设 / 不能 / 不识别). State what the evidence shows.
A10. Methods serve the argument: every method states which claim it supports; no procedural inventory.
A11. No spaces in body text: 10.7℃ not 10.7 ℃, 63mm not 63 mm, pH8.3 not pH 8.3. Only captions and headings keep typesetting spaces.
A12. Indent body paragraphs 2 characters (paragraph setting, not typed spaces); figures, tables and captions are not indented; figure/table names use Word's Insert Caption (SEQ field).

**Other constraints**

13. One claim per sentence — but the claim must carry a mechanism or evidence, not chop the content into short verdicts. The subject is the measured object or the mechanism, never "this study / this paper / we".
14. Data before interpretation: object + change + magnitude and unit + comparison base, then at most one calibrated interpretation.
15. Figure and table citations belong in parentheses, attached to the statement they support: … (Fig. 1). Never "see Fig. 1", "as shown in Fig. 1", or "Fig. 1 shows".
16. No "as for X" / "in terms of X" framing. Put the object in the subject position.
17. Claim strength follows evidence: demonstrate/show > indicate > suggest > imply > may be associated with. Correlation is never written as causation.
18. Closed transition set: However / Moreover / In addition / In contrast / Conversely / Therefore / Thus / Collectively. At most one contrastive opener per paragraph.
19. Every significant / 显著 carries a test and a level (P<0.05, LSD, Duncan), otherwise write higher/lower.
20. Sentence length: English 15–32 words (median 24), split above 45; Chinese 35–80 characters (median 59), split above 120.
21. No writing-about-writing, no self-praise, no defensive sentences. Limitations are stated as one fact.
22. **Do not perform structure.** No "this unfolds along two lines", "divided into two branches", "first… second…". State the content directly.
23. Do not alter numbers, units, statistics, citations, figure numbers, negation, causal strength or scope. To make a stronger claim, add evidence — do not swap the verb.

## Output conventions

- Deliver usable prose, not a list of suggestions (unless only suggestions were asked for).
- Rewriting is CUT → PRUNE → RECAST → SPLIT, never synonym substitution.
- **The first cut is always the defensive sweep**; list the removed sentences at the end of the reply.
- If a sentence must break a rule (journal requires passive voice, or the author has fixed wording), say why in one line at the end.
- Never weaken or strengthen the scientific claim for style. If a stronger claim is needed, ask for evidence first.

---

*中文版见 [SKILL.zh.md](SKILL.zh.md)。*
