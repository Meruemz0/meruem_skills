# Meruem Skills

我的 Codex Skill 合集。自制 Skill 放在 [customize](customize/)，第三方作品放在 [third-party](third-party/)。

## User-invoked · 手动调用

| 自制 Skill | 用途 |
| --- | --- |
| [step-by-step-learning](customize/step-by-step-learning/SKILL.md) | 先调整学习路线，每次只实践一步。完成 MVP 后复盘生产方案，结束时保存完整笔记。 |

安装后可以这样开始学习：

```text
$step-by-step-learning
我想学习 Docker 怎么用。
```

可以说「合并第 1、2 步」「下一步」「展开学习 X」「返回主线」。说「结束学习」时，公开版默认将完整教学步骤保存到当前项目的 `learning-notes/<技术名>.md`，也可以指定其他目录。查看 [MinerU 教学示例](customize/step-by-step-learning/references/few-shot-examples.md)。

| 第三方 Skill | 用途 |
| --- | --- |
| [grill-me](third-party/grill-me/SKILL.md) | 通过持续追问，发现计划或设计中尚未想清楚的问题。 |
| [grill-with-docs](third-party/grill-with-docs/SKILL.md) | 在追问过程中记录领域术语和架构决策。 |
| [handoff](third-party/handoff/SKILL.md) | 将工作进度、关键决策和后续任务整理为新会话可用的临时交接文档。 |
| [implement](third-party/implement/SKILL.md) | 按规格或工单实现功能，运行测试和代码审查，最后提交到当前分支。 |
| [improve-codebase-architecture](third-party/improve-codebase-architecture/SKILL.md) | 扫描代码库并生成 HTML 报告，帮助选择值得重构的模块。 |
| [loop-me](third-party/loop-me/SKILL.md) | **实验性**。通过访谈梳理重复工作，生成可供实现的工作流规格。 |
| [setup-matt-pocock-skills](third-party/setup-matt-pocock-skills/SKILL.md) | 为项目配置 Issue 跟踪方式、领域文档和适用的分类标签。 |
| [to-spec](third-party/to-spec/SKILL.md) | 将已讨论的需求、实现和测试决策整理成规格说明，按项目配置发布到 Issue 跟踪系统。 |
| [to-tickets](third-party/to-tickets/SKILL.md) | 把需求拆成可以独立验证的开发任务，标明任务间的依赖。 |
| [wayfinder](third-party/wayfinder/SKILL.md) | 梳理大型项目中待解决的决策，记录依赖和已确定的方案。 |

使用 `to-spec`、`to-tickets` 或 `wayfinder` 前，请确认项目的 Issue 跟踪方式。若只想生成本地草稿，请明确要求「只写 Markdown，不发布 Issue」。

## Model-invoked · 可自动选用，也可以手动调用

| 第三方 Skill | 用途 |
| --- | --- |
| [code-review](third-party/code-review/SKILL.md) | 按项目规范与需求审查代码变更。 |
| [codebase-design](third-party/codebase-design/SKILL.md) | 设计模块接口与测试边界，用简单的接口封装复杂逻辑。 |
| [diagnosing-bugs](third-party/diagnosing-bugs/SKILL.md) | 复现、定位并验证复杂缺陷和性能回退。 |
| [domain-modeling](third-party/domain-modeling/SKILL.md) | 统一项目术语，维护领域词汇表和架构决策记录。 |
| [frontend-design](third-party/frontend-design/SKILL.md) | Anthropic 的界面设计指南，帮助选择符合产品特点的布局、配色和字体。 |
| [grilling](third-party/grilling/SKILL.md) | 分轮追问设计问题，给出建议并根据回答继续梳理决策。 |
| [prototype](third-party/prototype/SKILL.md) | 用可交互的单文件 HTML 验证业务逻辑，或在同一页面切换多套 UI 方案。 |
| [research](third-party/research/SKILL.md) | 查阅官方文档、源码等一手资料，生成附来源的 Markdown 调研报告。 |
| [tdd](third-party/tdd/SKILL.md) | 用测试驱动开发，依次完成失败测试、实现和重构。 |
| [web-design-guidelines](third-party/web-design-guidelines/SKILL.md) | 按 Vercel 随附的界面规范检查可访问性、键盘操作、表单和交互。 |

## 安装

克隆或下载本仓库，将需要的单个 Skill 目录完整复制到 Codex 的个人 Skills 目录。保留其中的 `agents`、`references` 或 `scripts` 等子目录。若存在同名目录，先检查已有版本，避免覆盖本地修改。

```sh
git clone https://github.com/Meruemz0/meruem_skills.git
```

例如安装教学 Skill 时，复制 `customize/step-by-step-learning` 目录。安装后在新会话中调用。

### 配套 Skill

下列配套目录已收录在 `third-party/`。手动复制时，请一并复制需要的目录。

- `implement` 使用 `tdd` 和 `code-review`。执行前确认当前分支适合提交。
- `grill-me` 和 `loop-me` 使用 `grilling`。`grill-with-docs` 同时使用 `grilling` 和 `domain-modeling`。
- `improve-codebase-architecture` 使用 `codebase-design`、`grilling` 和 `domain-modeling`。`tdd` 也会参考 `codebase-design`。
- `wayfinder` 按决策类型使用 `grilling`、`domain-modeling`、`research` 和 `prototype`。
- 首次在项目中使用 `code-review`、`to-spec`、`to-tickets` 或 `wayfinder` 时，如缺少项目配置，请手动运行 `$setup-matt-pocock-skills`。其中的标签配置仅在另装可选的 `triage` 时启用。

## 来源与许可

自制教学 Skill 由 Meruemz0 整理。第三方内容按各自来源授权。

- [Anthropic 的 frontend-design](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design) 保留原版 [Apache 2.0 许可证](third-party/frontend-design/LICENSE.txt)。
- [Vercel 的 web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines) 包含配套审查规则，按[上游声明](https://github.com/vercel-labs/agent-skills/blob/18e8440f8e9eebe072fe1617bf19af957e942a97/README.md#license)采用 [MIT 许可证](third-party/web-design-guidelines/LICENSE)。
- 其余第三方 Skill 选自 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills) 的 [vinvcn 简体中文版本](https://github.com/vinvcn/mattpocock-skills-zh-CN)，保留 [MIT 许可证及版权声明](third-party/LICENSE)。
