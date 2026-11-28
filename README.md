# paper-language · academic writing skill

[English](README.md) · [中文](README.zh.md) · [Español](README.es.md)

An academic-writing skill for [DeepSeek Harness](https://github.com/Dellop71) (DSH): it turns "how your own corpus actually says it" into an executable workflow for the model.

Companion plugin: [dsh-paper-language](https://github.com/Dellop71/dsh-paper-language). The plugin **injects the rules into the system prompt on every turn**; this skill supplies the **workflow** for a long writing task (read rules → query corpus → draft → lint).

## What it fixes

Default academic writing drifts into generic AI register: `It is worth noting that…`, `plays a crucial role`, `值得注意的是`, `具有重要的理论意义和实践价值`. In the author's target-journal corpus these appear **zero times**. The skill pulls the prose back to how researchers in the field actually write, using measured baselines:

| Metric | English | Chinese |
|---|---|---|
| Sentence length, median / p90 | 24 / 38 words | 59 / 100 characters |
| Frequent claim verbs | indicate, suggest, demonstrate | 表明 (425), 说明 (109), 结果表明 (98) |
| Frequent transitions | In contrast, However, Compared with | 然而, 此外, 因此, 与…相比 |

## Three layers of rules

1. **Lexical** — banned expressions (`delve`, `shed light on`, `值得注意的是`, `赋能`), each with its count in the corpus.
2. **Mechanical** — sentence length, colon use, figure-citation placement, "significant" without a test.
3. **Rhetorical** — structural signposting ("this unfolds along two lines", "divided into two branches") and antithesis ("measured by A, not by B"). Both appear **zero times** in 16,403 Chinese sentences; they are the constructions that read most like machine-written prose.

## Install

```bash
# 1) the skill
cp -r paper-language ~/.dsh/skills/          # Windows: %USERPROFILE%\.dsh\skills\

# 2) the companion plugin (otherwise the script paths in the skill do not exist)
git clone https://github.com/Dellop71/dsh-paper-language.git
cd dsh-paper-language
python scripts/build_corpus.py --sci "<EN PDF dir>" --zh "<ZH PDF dir>"
node scripts/install.mjs --check             # health check
```

## Contents

- `SKILL.md` — English: trigger conditions, three fixed actions, hard constraints, output conventions
- `SKILL.zh.md` — Chinese, same content
- `manifest.yaml` — skill manifest

The full rulebook, sentence frames and banned list live in the plugin's `rules/`; corpus search and lint are the plugin's two CLIs.

## Usage

Once installed, no commands are needed — say "write/revise this section" and the skill runs the workflow. Explicit form:

```
/paper-rules result          # sentence frames for the results section only
/paper-corpus increased yield --fn result
/paper-lint @draft.md
```

## Loading the Chinese version by default

`SKILL.md` is the default entry point, so agents load the English text. To make the Chinese version the default, swap the filenames inside the skill folder:

```bash
cd ~/.dsh/skills/paper-language
mv SKILL.md SKILL.en.md      # keep the English file under a new name
mv SKILL.zh.md SKILL.md      # the Chinese file takes over the default entry
```

**Order matters.** Running `mv SKILL.zh.md SKILL.md` first overwrites the English file and it is gone. To delete the English version instead: `rm SKILL.md && mv SKILL.zh.md SKILL.md`.

`manifest.yaml` needs no change — it declares name and description, not filenames.

## Licence

MIT
