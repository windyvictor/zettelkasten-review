# zettelkasten-review

English | [中文](README.cn.md) · [Research Skillbox](https://github.com/windyvictor/research-skillbox)

Review draft cards in a Zettelkasten. AI checks them against their sources, and you judge only the few that need you.

To write cards, use [zettelkasten-notes](https://github.com/windyvictor/zettelkasten-notes). Keep the two apart: the session that wrote a card does not review it.

## Who does what

- **AI checks** the claim, tone, terms, additions, links, and duplicates. Checked cards get `ai_checked` and stay drafts
- **You judge** the cards you are about to use, the most cited ones, and the disputed ones: accept, change, merge, or drop
- **Spot check**: read 10 random cards per batch. If 2 or more are wrong, the whole batch is checked again

The skill instructions are written in Chinese.

## Try it

```text
Check my 20 most cited drafts and list only the ones I need to judge.
I am writing an introduction next week. Review the related cards first.
Check these 5 cards. Suggest changes but do not edit the files.
```

## Install

Place this folder in your tool's skills directory. If your vault has its own rules, those rules come first.
