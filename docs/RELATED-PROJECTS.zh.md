# 相关项目与取舍

`stop-slop-zh` 不是孤立项目。它参考了英文 `stop-slop` 的 Skill 形态，也关注中文社区里类似的 Humanizer 项目。

本文件说明我们从其他项目吸收什么，以及刻意不吸收什么。

## hardikpandya/stop-slop

可借鉴：

- 轻量 Skill 形态。
- `SKILL.md` 作为入口。
- `references/` 按需加载。
- 不把项目做成复杂工具链。

不照搬：

- 英文 AI writing tells 不能直接翻译成中文规则。
- 中文场景需要单独处理公众号腔、汇报腔、知识博主腔、产品方案黑话和社交媒体语气。

## op7418/Humanizer-zh

Humanizer-zh 是 Humanizer 的汉化版本，README 中说明核心文件翻译自 `blader/humanizer`，并参考了 `hardikpandya/stop-slop` 和 Wikipedia 的 AI writing signs。

可借鉴：

- 安装和使用说明写得很直接，例如 Claude Code Skills 的安装方式。
- 使用场景示例清楚，能让新用户快速理解“输入/输出”。
- 把模式分类成内容、语言、风格、交流模式，有利于用户扫描。
- 强调改写后要有真实声音，而不是只删词。
- 有快速检查清单，适合人工 review。

保持距离：

- 它的叙事更接近“去除 AI 生成痕迹 / Humanizer”。`stop-slop-zh` 避免把自己包装成 AI detector 或规避检测工具。
- 它继承了较多英文写作特征，例如破折号、标题大小写、英文式语法模式。`stop-slop-zh` 优先处理中文本土表达习惯。
- 它把大量规则塞进单个 `SKILL.md`。`stop-slop-zh` 采用 progressive disclosure：主 Skill 短，细节放 references。
- 它适合“人性化改写”入口。`stop-slop-zh` 更强调体裁保真：技术博客、汇报、个人随笔、产品分析和社交媒体应该保留各自的写法。

## 我们可以吸收的下一步

1. 更清晰的安装说明。
   - 例如 Claude Code Skills、手动复制、Cursor/Codex 引用方式。

2. 更多输入/输出短例子。
   - README 可以保持短，但 docs 可以增加“按场景复制 prompt”。

3. 快速人工 review checklist。
   - 不做检测器，只给作者或维护者检查是否过度模板化。

4. 场景化使用页。
   - 技术博客、项目汇报、社交媒体、产品分析分别给最小 prompt。

5. 公开比较说明。
   - 明确 stop-slop-zh 和 Humanizer-zh 都在解决 AI 味，但目标、结构和中文本土化深度不同。

## 不应该吸收的部分

- 不使用“绕过 AI 检测”叙事。
- 不把项目宣传成能判断 AI 来源。
- 不复制 Humanizer-zh 的长规则文本。
- 不把英文规则逐条翻译成中文规则。
- 不把所有文本统一改成“更有人味”的单一风格。

## 当前定位

`stop-slop-zh` 的优势应该是：

- 中文本土表达规则。
- 误伤边界明确。
- Skill 入口短，references 按需加载。
- 体裁保真。
- 不检测作者来源，只改善 LLM 输出。
