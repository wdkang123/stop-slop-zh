# Usage Guide

`stop-slop-zh` is a Chinese writing Skill for LLMs. It guides writing and editing behavior. It does not detect whether a text was written by AI.

## Minimal Use

Put `SKILL.md` into a system prompt, custom instructions, Claude Skill, or project knowledge base.

Claude Code Skills can also use the repository folder directly. A more complete packaging guide may be added later; for now, the most reliable setup is to make `SKILL.md` and `references/` available together.

One-off prompt:

```text
Please clean the AI-like Chinese prose below according to stop-slop-zh. Only change expression; do not change facts or genre.
```

Direct rewrite:

```text
Only output the revised text.
```

Analyze then rewrite:

```text
First identify the main predictable AI patterns, then provide a revised version.
```

## Genre-Specific Use

Technical blogs:

```text
This is a Chinese technical blog. Prioritize references/genres/tech-blog.zh.md and preserve versions, environment, code, logs, errors, and limits.
```

Project reports:

```text
This is a project report. Prioritize references/genres/report.zh.md and turn vague progress language into objects, actions, owners, dates, risks, and acceptance criteria.
```

Personal essays:

```text
This is a personal essay. Prioritize references/genres/personal-essay.zh.md and preserve voice, emotion, hesitation, and concrete scenes.
```

Product analysis:

```text
This is product analysis. Prioritize references/genres/product-analysis.zh.md and replace strategy jargon with users, scenarios, alternatives, costs, metrics, and risks.
```

Social posts:

```text
This is a social post. Prioritize references/genres/social-media.zh.md and preserve fragmented, natural voice instead of turning it into PR copy.
```

## Avoid False Positives

For formal writing, technical docs, API docs, academic abstracts, or official material:

```text
Check references/false-positives.zh.md before removing formal expressions.
```

If you want to avoid mechanically translating English anti-AI-writing rules into Chinese:

```text
Judge by native Chinese internet, report, public-account, knowledge-blogger, product-plan, and formal-document patterns instead of copying English AI-writing rules.
```

## Recommended Workflow

1. Read `SKILL.md`.
2. Identify the genre.
3. Load only the relevant reference file.
4. Identify high-confidence patterns.
5. Rewrite only what needs rewriting.
6. Check facts, genre fit, author voice, and false positives.
