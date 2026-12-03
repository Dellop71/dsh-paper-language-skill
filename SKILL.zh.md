---
name: paper-language
description: 改论文、润色、降 AI 味、学术表达：中英文论文的写作与修改，覆盖摘要、引言、方法、结果、讨论、结论、审稿意见回复、cover letter；也用于清理 AI 腔（值得注意的是、不是…而是、结构提示语、否定式表述）。Use for writing, revising or polishing academic manuscript prose (Chinese or English), AI-style cleanup, reviewer responses, cover letters.
---

# 论文语言契约（Paper Language Contract）

> **什么时候用**：用户说「改论文 / 润色 / 这段太 AI 了 / 降重 / 审稿意见回复 / 摘要重写」，或直接贴论文正文让你改。
> **When to use**: the user asks to revise or polish manuscript prose, remove AI-sounding phrasing, or answer reviewers.

本 skill 与插件 `dsh-paper-language` 配套：插件负责把规则常驻注入系统提示，本文件负责在具体写作任务里给出可执行流程。

路径约定：下文 `<PLUGIN>` = `$DSH_HOME/plugins/dsh-paper-language`。
`DSH_HOME` 默认 `~/.dsh`；Windows 上通常是 `C:\Users\<用户名>\.dsh`。动手前先确认一次实际路径。

## 何时用

- 用户要写 / 改 / 润色论文正文（中英文均可），或要"去 AI 味"。
- 用户给了草稿、段落、审稿意见回复，要求"像我自己写的"。
- 用户问某句话该怎么写才符合本领域表达。

## 三个固定动作

1. **起草前读规则**：`<PLUGIN>/rules/paper-language.md`
   - 句式骨架：`<PLUGIN>/rules/frames.md`
   - 禁用/限用表（带语料次数）：`<PLUGIN>/rules/banned.md`
   - 若存在 `<PLUGIN>/local/anti-ai-tells.md`（本地增强，不入库），一并读：AI 腔的十二个来源
   - **木霉 / 生防方向先读**：`<PLUGIN>/rules/domain-biocontrol.md`（193 篇专题语料，11 930 句；筛选鉴定、拮抗、定殖、促生、防效、发酵优化、机理各有成型句式，同一功能下优先于通用骨架）
2. **拿不准就查语料**（语料由 `scripts/build_corpus.py` 从用户自己的 PDF 生成）：
   ```
   node "<PLUGIN>/scripts/corpus_search.mjs" "increased yield" --lang en --fn result
   node "<PLUGIN>/scripts/corpus_search.mjs" "微生物 群落" --lang zh
   ```
   功能标签：background / gap / objective / method / result / interpretation / comparison / limitation / conclusion
   若语料为空，先跑：`python "<PLUGIN>/scripts/build_corpus.py" --sci <英文PDF目录> --zh <中文PDF目录>`
3. **交付前跑 lint**：
   ```
   node "<PLUGIN>/scripts/lint.mjs" --file <草稿路径> --lang auto
   ```
   HIGH 清零；MEDIUM 逐条判断并在回复里说明保留理由。退出码 1 表示仍有 HIGH。

## 写作时的硬约束（摘要）

**作者指定的十六条（优先级最高）**

1. 只防质疑、不推进论证的句子，删。判据：删掉这句，论证是否变弱？不变弱就删。
2. 结论先行：一段的第一句就是结论，后面才是原因和例子。
3. 不用「值得注意的是 / 需要强调的是 / 这并不意味着 / 不能简单地认为 / 综上所述」。
4. 「可能 / 在一定程度上」换成具体条件，说不出条件就删。
5. 不回应没人提出的反对意见；样本、时段、情境的边界只在讨论章末尾集中交代一次。
6. 不新增事实、数据、文献；缺内容标 `[待补]`，不要自己填。
7. 不做对举：不用「不是……而是」，也不用「没有A，也没有B，改变的是C」「真正…的是」「看似…实则」「表面…实质」「X才是Y」这类变体。判据是语义——两个分句说"不是什么"、判断落在最后，就是对举。
8. 正文不用冒号（：），题注与版面字段除外。
9. 少用「不作 / 不设 / 不能 / 不识别 / 不宣称」这类否定式表述，直接给结论和证据。
10. 方法服务于论点：每个方法都要说明它支撑哪个判断，不做操作清单。
11. 正文不加空格：数字与单位（10.7℃、63mm、205d）、中文与数字（试验区0~40cm）、pH 与数值（pH8.3）之间都不留空格；只有图表题注和标题可以保留排版空格。
12. 正文首行缩进 2 字符（Word 设「首行缩进 2 字符」，不敲空格）；图表、题注、表格内容不缩进；图名表名用「插入题注」生成，不手打编号。
13. 方法句不用同一个框架：句首不用「用 X 检验」「由 X 量化」，改「采用 X 法」或让指标作主语（土壤有机质采用重铬酸钾法测定）；连着几行同一框架就是清单，不是论证。
14. 正文不用设问句：「能否 / 如何 / 是否」结尾、句末问号、自问自答都删；小标题用名词短语（主控因素的判别），不用问句。
15. 不用否定并列：「不……，也不……」「拿不出……也坐不到……」都拆成两句，各说各的；不要用一个"不"起头、再用"也不"收尾。
16. 不用修辞手法：比喻（如同/犹如/仿佛）、排比（既……又……还……）、拟人（诉说/见证/孕育）、夸张（极大/空前）全部删掉。论文陈述事实，不描写。

**其余硬约束**

15. 一句一主张，主语是被测对象，不是"研究/本文/我们"。
16. 先数据后判断：对象 + 变化 + 幅度与单位 + 对照基准，再至多一句解释。
17. 图表引用只放括号里（…（图1）），紧跟被支撑的陈述；不写"见图1""如图1所示""shown in Fig. 1"。
18. 不用"就……而言／就……来说"；直接以该对象作主语。英文不用 as for / in terms of。
19. 判断词按证据取最弱一档：demonstrate/show > indicate > suggest > imply > may be associated with；相关不写成因果。
20. 转折词闭合集：However / Moreover / In addition / In contrast / Conversely / Therefore / Thus / Collectively；中文：然而 / 此外 / 同时 / 因此 / 综上。
21. 每个 significant/显著 必须带检验与水平。
22. 句长守线：英文中位数 24 词、超 45 词必拆；中文中位数 59 字、超 120 字必拆。
23. 禁用"写作动作"与自我评价；不写防御性句子。
24. 不表演结构：不写"沿两条线索展开/分为两支/成效一侧…分配一侧/共享一个前提/第一…第二"。

## AI 高频词黑名单（按语料频次核实）

语料：16 403 句中文 + 3 199 句英文。原则——**语料几乎不用的词，一律不用**。

**不禁**（是本领域实义词，禁了会把论文改坏）：核心 246 次（全是「核心因子」「核心机制」这类实义搭配）、生态 745、系统 734、协同 514、显著 4019（统计词，只需带检验水平）。

**绝对禁用（语料 0–5 次）**：换句话说、不难发现、赋能、抓手、闭环、痛点、底层逻辑、颗粒度、顶层设计、颠覆、对齐、多模态、生成式、大模型、数字化、智能化、范式、无缝、鲁棒、负责任、在某种程度上、取决于具体情况、需要综合考虑、没有唯一答案、因人而异、既有优势也有挑战、总的来说。

**限用（语料 7–20 次，一段最多一次）**：迭代、升级、与此同时、助力、场景、维度、落地、可解释、可信。

**段首脚手架**：`首先，` `其次，` `再次，` `最后，` `总之，` 不作段首序号词，直接给判断；确需列举时写在同一个句子里。

**英文禁用（语料 0–2 次）**：delve、tapestry、testament、seamless、realm、navigate、leverage、landscape、holistic、nuanced、paradigm、underscore、pivotal、intricate、foster、multifaceted。

## 输出约定

- 直接给可用的正文，不给"改写建议清单"（除非用户只要建议）。
- 改写只做 CUT → PRUNE → RECAST → SPLIT，不做同义替换式的"润色"。
- 若某处必须超出规则（例如期刊要求被动语态、或作者指定的固定表述），在回复末尾用一行说明理由。
- 不得因为风格而削弱或加强科学主张；需要更强主张时，先要求补证据。
