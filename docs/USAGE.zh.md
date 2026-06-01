# 使用指南

`stop-slop-zh` 是给 LLM 加载的中文写作 Skill。它约束模型写作和改写行为，不判断文本是不是 AI 写的。

## 最小用法

把 `SKILL.md` 放进 system prompt、custom instructions、Claude Skill 或项目知识库。

Claude Code Skills 也可以直接使用仓库目录。后续会补更完整的打包和安装说明；当前最稳妥的方式仍然是把 `SKILL.md` 和 `references/` 一起放入可读取上下文。

单次使用：

```text
请按照 stop-slop-zh 的规则清洗下面这段中文文本的 AI 味。只改表达，不改变事实，不要改变体裁。
```

直接改：

```text
请直接输出改写后的文本，不要解释。
```

先分析再改：

```text
请先指出主要问题，再给出改写版本。重点看是否有空泛开头、假深刻、报告套话、过度结构化和无信息增量表达。
```

## 按体裁调用

技术博客：

```text
这是一篇技术博客。请优先参考 references/genres/tech-blog.zh.md，保留版本、环境、代码、日志、错误现象和限制条件。
```

项目汇报：

```text
这是一段项目汇报。请优先参考 references/genres/report.zh.md，把“推进、闭环、赋能、持续优化”改成对象、动作、负责人、时间点、风险和验收标准。
```

个人随笔：

```text
这是一篇个人随笔。请优先参考 references/genres/personal-essay.zh.md，保留作者语气、情绪、犹豫和具体场景，不要强行升华。
```

产品分析：

```text
这是一篇产品分析。请优先参考 references/genres/product-analysis.zh.md，把战略空话落到用户、场景、替代方案、成本、指标和失败风险。
```

社交媒体：

```text
这是一段社交媒体文本。请优先参考 references/genres/social-media.zh.md，保留碎片感和真实口吻，不要改成公众号或公关稿。
```

## 需要谨慎清洗时

如果文本是正式材料、技术文档、API 文档、学术摘要或公文，先检查误伤：

```text
请先参考 references/false-positives.zh.md，避免把正常正式表达误删。
```

如果你担心模型套用英文去 AI 味规则：

```text
请按中文互联网、中文汇报、公众号、知识博主、产品方案和正式文书的真实语境判断，不要照搬英文 AI writing rules。
```

## 推荐工作流

1. 读取 `SKILL.md`。
2. 判断体裁。
3. 只加载相关 reference。
4. 找出高置信 AI 味。
5. 改写必要部分。
6. 检查事实、体裁、作者语气和误伤风险。

## 不建议

- 不要要求它判断“是不是 AI 写的”。
- 不要要求它删除所有可疑词。
- 不要要求它把所有文本改成短句。
- 不要要求它把正式材料改成口语文章。
