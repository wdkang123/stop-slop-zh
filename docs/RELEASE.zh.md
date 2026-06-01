# 发布流程

`stop-slop-zh` 是文档型 Skill 项目，发布重点是规则稳定性和加载结构，不是包管理。

## 版本含义

- Patch：错别字、链接、示例小修、说明补充。
- Minor：新增体裁规则、误伤规则、示例集、Skill 行为调整。
- Major：目录结构或 Skill 加载方式出现破坏性变化。

## 发布前检查

1. `SKILL.md` 仍保持 60-100 行。
2. `SKILL.md` 仍声明项目不是 AI detector。
3. `references/false-positives.zh.md` 不少于 20 条。
4. README 中的目录结构和真实文件一致。
5. `docs/USAGE.zh.md` 中的路径可用。
6. `samples/` 仍然保留 tech / report / personal 三组。
7. 没有旧路径残留。
8. GitHub Actions `Validate docs` 通过。
9. `CHANGELOG.md` 更新。

## 发布步骤

```bash
git status
git log --oneline -5
git tag v0.2.0
git push origin main
git push origin v0.2.0
```

然后在 GitHub Releases 中创建 release。

## Release Notes 模板

```md
## Highlights

- TODO

## Added

- TODO

## Changed

- TODO

## Removed

- TODO

## Migration Notes

- TODO

## Review Focus

- TODO
```

## 不发布什么

不要把普通规则实验立即发成正式版本。先用 Discussions 或 issue 收集真实中文样本，再合并到 reference。
