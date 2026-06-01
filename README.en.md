# stop-slop-zh

[中文](README.md) | [English](README.en.md)

[![Validate docs](https://github.com/wdkang123/stop-slop-zh/actions/workflows/validate.yml/badge.svg)](https://github.com/wdkang123/stop-slop-zh/actions/workflows/validate.yml)

A Chinese LLM writing skill for reducing predictable model voice, template prose, public-account rhetoric, report boilerplate, fake depth, and vague abstraction.

`stop-slop-zh` is not an AI detector. It does not judge who wrote the text. It helps LLMs write and edit Chinese prose with fewer predictable AI patterns.

Inspired by [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop), but not a direct translation. Chinese AI slop has different patterns.

You may also compare it with [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh). This project can learn from its installation guide, usage examples, and quick review checklist while keeping a different boundary: native Chinese Skill, not an AI detector, and not a mechanical translation of English rules.

## What This Is

`stop-slop-zh` is a Chinese writing Skill for LLMs. It guides models when drafting, editing, rewriting, polishing, or reviewing Chinese prose.

It is useful for:

- Chinese technical blogs
- Project reports and weekly updates
- Product analysis and strategy documents
- Personal essays and retrospectives
- Social posts
- README files, docs, and formal material

Chinese AI slop is not only about a few suspicious words. It is often a habit of expression: no scene, no actor, no object, no constraint, but a familiar structure that creates a false sense of completeness.

## What This Catches

- Empty openings
- Fake depth
- Chinese report boilerplate
- Business jargon
- Vague technical-blog introductions
- Empty product-strategy language
- Public-account style elevation
- Fake conversational fillers
- Mechanical article structures
- Sentences without actors, actions, constraints, or tradeoffs

These are not banned words. The question is whether the expression replaces facts, actions, boundaries, or judgment.

## What This Is Not

- Not an AI detector
- Not a Chinese banned-word list
- Not a polishing tool
- Not a paraphrasing tool
- Not a viral-title generator
- Not a shortening tool
- Not a tool that forces every Chinese text into one sharp style

Formal writing can remain formal. Technical terms should stay. Personal writing can keep emotion and hesitation.

## Quick Start

Option 1: Copy `SKILL.md` into your LLM system prompt or custom instructions.

Option 2: Use the whole repository as a Claude Skill. `SKILL.md` is the entry point, and `references/` is loaded only when needed.

Option 3: In Cursor or Codex:

```text
Please read stop-slop-zh/SKILL.md and follow the rules under references/ when editing Chinese text.
```

Option 4: One-off prompt:

```text
Please clean the AI-like Chinese prose below according to stop-slop-zh. Only change expression; do not change facts or genre.
```

See [docs/USAGE.en.md](docs/USAGE.en.md), [docs/USAGE.zh.md](docs/USAGE.zh.md), and [docs/SKILL-DESIGN.zh.md](docs/SKILL-DESIGN.zh.md) for more detail.
GitHub repository setup notes are in [docs/GITHUB-SETUP.zh.md](docs/GITHUB-SETUP.zh.md).
Related project notes are in [docs/RELATED-PROJECTS.zh.md](docs/RELATED-PROJECTS.zh.md).

## Example

Before:

> 随着人工智能技术的快速发展，越来越多的开发者开始关注 AI Agent 的应用落地。不可否认的是，AI Agent 不仅是一种技术趋势，更是未来软件开发范式的重要变革。本文将从多个维度出发，系统分析 AI Agent 的核心价值、应用场景与发展路径。

After:

> 最近很多开发者开始试 AI Agent。问题不在于它是不是“趋势”，而在于它能不能真的替你完成一段工作：读文件、改代码、跑测试、提交结果。本文只讨论一件事：AI Agent 在开发场景里到底能落到哪一步。

## Skill Structure

```text
stop-slop-zh/
  SKILL.md
  README.md
  README.en.md
  LICENSE
  references/
    phrases.zh.md
    structures.zh.md
    examples.zh.md
    false-positives.zh.md
    scoring.zh.md
    genres/
      tech-blog.zh.md
      report.zh.md
      personal-essay.zh.md
      product-analysis.zh.md
      social-media.zh.md
  samples/
    tech.before.md
    tech.after.md
    report.before.md
    report.after.md
    personal.before.md
    personal.after.md
  docs/
    USAGE.zh.md
    USAGE.en.md
    SKILL-DESIGN.zh.md
```

## Chinese-Specific Patterns

This project does not mechanically translate English AI-writing rules. It focuses on patterns that appear in Chinese prose:

- Chinese internet headline voice
- Public-account rhetoric
- Report boilerplate
- Product-plan jargon
- Fake conversational fillers
- Correct but empty formal statements

See [references/phrases.zh.md](references/phrases.zh.md), [references/structures.zh.md](references/structures.zh.md), and [references/false-positives.zh.md](references/false-positives.zh.md).

## Contributing

Please do not submit “this word is AI” by itself. A good contribution explains why the expression may be a problem, when it should be removed, when it should be kept, and includes before/after examples.

See [CONTRIBUTING.md](CONTRIBUTING.md).

GitHub issue and PR templates are included. Suggested repository About metadata is in [.github/REPOSITORY-METADATA.yml](.github/REPOSITORY-METADATA.yml).
Release notes are in [docs/RELEASE.zh.md](docs/RELEASE.zh.md), and label notes are in [docs/LABELS.zh.md](docs/LABELS.zh.md).

## License

MIT.
