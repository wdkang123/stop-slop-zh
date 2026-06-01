# 标签说明

`.github/labels.yml` 是建议的 GitHub 标签清单。GitHub 不会自动应用它，需要维护者手动创建，或以后接入标签同步工具。

## 核心标签

- `skill`：`SKILL.md` 或核心行为变化。
- `references`：规则、误伤边界、体裁指南。
- `examples`：before/after 示例或 samples。
- `documentation`：README、docs、CHANGELOG、ROADMAP。
- `false-positive`：误伤反馈。
- `skill-behavior`：加载 Skill 后的行为反馈。
- `phrase`：可疑表达或短语规则。
- `rules`：规则逻辑调整。
- `domain-guide`：体裁规则。
- `github-config`：GitHub Actions、模板、仓库配置。
- `release`：发布相关。
- `maintenance`：维护工作。
- `needs-triage`：需要维护者确认。
- `usage`：使用问题。

## 维护建议

优先处理：

1. `false-positive`
2. `skill-behavior`
3. `references`
4. `examples`

误伤问题优先级高于新增词表，因为误伤会让 Skill 变成“禁用词工具”。
