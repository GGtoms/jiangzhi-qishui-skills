# jiangzhi-qishui-skills

战国时代_姜汁汽水的 perspective skill。它把公开视频字幕、动态文本、评论区反馈蒸馏成一个可触发的宏观-地缘-流动性分析视角。

## What This Is

This repository contains a Codex-compatible skill:

- `SKILL.md`: the runnable perspective skill.
- `references/research/`: public research summaries and validation reports.
- No raw transcripts, comments, dynamic posts, or exported platform data are included.

The skill is a framework distillation, not an official or authorized representation of the creator. It is also not financial advice.

## Install

Clone directly into your Codex skills directory:

```bash
git clone https://github.com/<your-user>/jiangzhi-qishui-skills.git ~/.codex/skills/jiangzhi-qishui-skills
```

Or clone anywhere and copy it:

```bash
git clone https://github.com/<your-user>/jiangzhi-qishui-skills.git
mkdir -p ~/.codex/skills
cp -a jiangzhi-qishui-skills ~/.codex/skills/
```

Start a new Codex session after installing.

## Trigger Examples

```text
用姜汁汽水视角看一下黄金和美债的关系
```

```text
姜汁会怎么看中东升级对美元流动性的影响
```

```text
用战国时代模式拆一下产业链和资产风险
```

## Scope And Boundaries

The skill is designed for:

- macroeconomics, liquidity, USD/UST constraints;
- geopolitics and asset-risk linkage;
- industrial-chain and division-of-labor analysis;
- conditional reasoning with triggers, failure conditions, and risk boundaries.

It should not be used for:

- personalized investment advice;
- specific stock recommendations;
- target prices, stop-loss prices, or position sizing;
- factual lookup without checking primary data.

## Public Release Notes

The private build used:

- 176 video subtitles/transcripts;
- 701 Bilibili dynamic/column texts;
- 173,966 cleaned comment texts;
- 976 creator replies.

Those raw materials are intentionally excluded from this public release. The repository only includes distilled skill instructions and public-safe research summaries.

## Verification

Before release:

- `quality_check.py`: 6/6 passed.
- unit tests: 21 passed.
- Phase 5 refinement decision: `complete`.

