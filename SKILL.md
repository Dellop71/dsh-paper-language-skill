---
name: paper-language
description: 改论文、润色、降 AI 味、学术表达：中英文论文的写作与修改，覆盖摘要、引言、方法、结果、讨论、结论、审稿意见回复、cover letter；也用于清理 AI 腔（值得注意的是、不是…而是、结构提示语、否定式表述）。Use for writing, revising or polishing academic manuscript prose (Chinese or English), AI-style cleanup, reviewer responses, cover letters.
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

## Three fixed actions

1. **Read the rulebook before drafting**: `<PLUGIN>/rules/paper-language.md`
   - Sentence frames: `<PLUGIN>/rules/frames.md`
   - Banned / capped expressions with corpus counts: `<PLUGIN>/rules/banned.md`
   - If `<PLUGIN>/local/anti-ai-tells.md` exists (local-only supplement, not in the public repo), read it too: twelve patterns that make prose read as machine-written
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

**Author-specified rules (highest priority, fourteen)**

A1. Delete any sentence whose only job is to pre-empt criticism. Test: remove it — does the argument get weaker? If not, cut it.
A2. Conclusion first: the first sentence of a paragraph states the claim; reasons and examples follow.
A3. Never use 值得注意的是 / 需要强调的是 / 这并不意味着 / 不能简单地认为 / 综上所述 (or "it is worth noting", "it should be noted", "this is not to say", "to be clear").
A4. Replace hedges (可能 / 在一定程度上 / 某种程度上) with a concrete condition; if no condition can be stated, delete the hedge — and the sentence if it then collapses.
A5. Do not answer objections nobody raised. Sample, period and context boundaries are stated once, at the end of the Discussion.
A6. Add no new facts, data or citations. Mark missing content `[to supply]` and hand it back to the author.
A7. No antithesis. Not "not X but Y" (不是……而是 / 并非……而是), and not its variants: "no A, no B, what changed is C", "what really matters is", "looks like X, actually Y", "surface vs substance", "X is the real cause". Judge by meaning: two clauses saying what something is not, with the verdict last. No exceptions.
A8. No colons in body prose (captions and front-matter fields excepted).
A9. Avoid negation-as-defence: no "we do not / we cannot / not identified / not claimed" chains. State what the evidence shows.
A10. Methods serve the argument: every method or indicator states which claim it supports; no procedural inventory.
A11. No spaces in body text: 10.7℃ not 10.7 ℃, 63mm not 63 mm, pH8.3 not pH 8.3. Only figure/table captions and headings keep typesetting spaces.
A12. Indent body paragraphs 2 characters (paragraph setting, not typed spaces); figures, tables and captions are not indented; figure/table names use Word's Insert Caption (SEQ field), never typed manually.
A13. Vary the method frame: never open a sentence with "用 X" / "由 X 量化". Use 采用 X 法 or make the indicator the subject. Four lines of the same frame read as an inventory, not an argument.
A14. No rhetorical questions in body text: no sentence ending in 能否 / 如何 / 是否, no question marks, no self-answered questions. Headings are noun phrases.
A15. No paired negation: never "not A, and not B either" (不…，也不…). Split into two sentences, each stating one fact.
A16. No rhetorical devices: no simile (如同/犹如/仿佛), no tricolon (既…又…还…), no personification, no hyperbole. State facts; do not describe.

**Other constraints**

1. One claim per sentence — but the claim must carry a mechanism or evidence, not chop the content into short verdicts. The subject is the measured object or the mechanism under discussion, never "this study / this paper / we", and never an abstract noun such as "the two literatures" or "existing treatments".
2. Data before interpretation: object + change + magnitude and unit + comparison base, then at most one calibrated interpretation.
3. Figure and table citations belong in parentheses, attached to the statement they support: … (Fig. 1). Never "see Fig. 1", "as shown in Fig. 1", or "Fig. 1 shows".
4. No "as for X" / "in terms of X" / "with respect to X" framing. Put the object in the subject position. (Chinese: no 就……而言.)
5. Claim strength follows evidence: demonstrate/show > indicate > suggest > imply > may be associated with. Correlation is never written as causation or mechanism.
6. Closed transition set: However / Moreover / In addition / In contrast / Conversely / Therefore / Thus / Collectively (Chinese: 然而 / 此外 / 同时 / 因此 / 综上 / 从而 / 进而). At most one contrastive opener per paragraph.
7. Every significant / 显著 carries a test and a level (P<0.05, LSD, Duncan), otherwise write higher/lower.
8. Sentence length: English 15–32 words (corpus median 24), split above 45; Chinese 35–80 characters (median 59), split above 120.
9. No writing-about-writing, no self-praise, no defensive sentences. Limitations are stated as one fact.
10. **Do not perform structure.** No "this unfolds along two lines", "divided into two branches", "on the output side… on the distribution side…", "both literatures share a premise", "first… second…", "the descriptive stage answers what happened". State the content directly; paragraph relations should emerge from the content.
11. Do not alter numbers, units, statistics, citations, figure numbers, negation, causal strength or scope. To make a stronger claim, add evidence — do not swap the verb.

## Style profile: your own results-heavy paper

Volume `xiuzhi` (117 sentences from 修枝2-12.4.docx). Query it with `/paper-corpus "保留枝数" --fn result`.

**Sentences**: median 48 characters, p90 106 — tighter than the general corpus (59 / 100). One fact per sentence: indicator + treatment + value + significance.

**Dense with numbers**: `提高 12.8%`, `20—25 个/株`, `4.0m×5.0m`, `（P<0.05）`. A claim is almost always followed by a checkable quantity.

**Treatment codes inline**: `BP, LP, MP, HP` as subject or object — not "the light-pruning group". Consistency matters more than the label.

**Indicator as subject**: `枝量采用两套口径`, `可溶性固形物用手持糖度计测定`. Never "we measured…".

**Avoid 本文**: nine instances were flagged in the source draft. Use the indicator or the action as subject.

**Limits of this voice**: it is a results paper — only six interpretation sentences. Do not copy this density into a Discussion; that section needs mechanisms and dialogue with the literature.

## AI-favourite words (checked against the corpus)

Corpus: 16,403 Chinese sentences + 3,199 English sentences. Rule: **if the corpus barely uses it, do not use it.**

**Not banned** (real terms in this field; banning them damages good prose): 核心 246 hits (all substantive: core factor, core mechanism), 生态 745, 系统 734, 协同 514, 显著 4019 (a statistical term — just carry the test level).

**Banned (0–5 hits)**: 换句话说, 不难发现, 赋能, 抓手, 闭环, 痛点, 底层逻辑, 颗粒度, 顶层设计, 颠覆, 对齐, 多模态, 生成式, 大模型, 数字化, 智能化, 范式, 无缝, 鲁棒, 负责任, 在某种程度上, 取决于具体情况, 需要综合考虑, 没有唯一答案, 因人而异, 总的来说.

**Capped (7–20 hits, once per paragraph)**: 迭代, 升级, 与此同时, 助力, 场景, 维度, 落地, 可解释, 可信.

**Paragraph scaffolding**: do not open with 首先, 其次, 再次, 最后, 总之 — state the claim; if enumeration is needed, keep it inside one sentence.

**Banned in English (0–2 hits)**: delve, tapestry, testament, seamless, realm, navigate, leverage, landscape, holistic, nuanced, paradigm, underscore, pivotal, intricate, foster, multifaceted.

## Output conventions

- Deliver usable prose, not a list of suggestions (unless only suggestions were asked for).
- Rewriting is CUT → PRUNE → RECAST → SPLIT, never synonym substitution.
- If a sentence must break a rule (journal requires passive voice, or the author has fixed wording), say why in one line at the end.
- Never weaken or strengthen the scientific claim for style. If a stronger claim is needed, ask for evidence first.

---

*中文版见 [SKILL.zh.md](SKILL.zh.md)。*
