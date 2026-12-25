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
| [improve-codebase-architecture](third-party/improve-codebase-architecture/SKILL.md) | 扫描代码库并生成 HTML 报告，帮助选择值得重构的模块。 |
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
| [research](third-party/research/SKILL.md) | 查阅官方文档、源码等一手资料，生成附来源的 Markdown 调研报告。 |
| [tdd](third-party/tdd/SKILL.md) | 用测试驱动开发，依次完成失败测试、实现和重构。 |

## 安装

克隆或下载本仓库，将需要的单个 Skill 目录完整复制到 Codex 的个人 Skills 目录。保留其中的 `agents`、`references` 或 `scripts` 等子目录。若存在同名目录，先检查已有版本，避免覆盖本地修改。

```sh
git clone https://github.com/Meruemz0/meruem_skills.git
```

例如安装教学 Skill 时，复制 `customize/step-by-step-learning` 目录。安装后在新会话中调用。

### 配套 Skill

部分第三方 Skill 会调用其他 Skill。除本仓库已有的 `codebase-design` 外，下列链接指向上游仓库，按需另行安装。

- `grill-me` 需要 [grilling](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/productivity/grilling)，`grill-with-docs` 还需要 [domain-modeling](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/domain-modeling)。
- `improve-codebase-architecture` 需要 [codebase-design](third-party/codebase-design/SKILL.md)。它和 `wayfinder` 的追问与文档维护环节也会用到 `grilling` 和 `domain-modeling`。
- 如果项目尚未配置 Issue 跟踪方式、标签和领域文档，可参考 [setup-matt-pocock-skills](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/setup-matt-pocock-skills)。

## 来源与许可

自制教学 Skill 由 Meruemz0 整理。第三方目录选自 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills) 的 [vinvcn 简体中文版本](https://github.com/vinvcn/mattpocock-skills-zh-CN)，保留 [MIT 许可证及版权声明](third-party/LICENSE)。该许可证仅适用于第三方目录。
