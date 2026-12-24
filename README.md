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
| [to-spec](third-party/to-spec/SKILL.md) | 将已讨论的需求、实现和测试决策整理成规格说明，按项目配置发布到 Issue 跟踪系统。 |

使用 `$to-spec` 前，请确认项目已配置 Issue 跟踪系统和标签。原版指令提到的 [setup-matt-pocock-skills](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/setup-matt-pocock-skills) 未随本仓库提供。若只想生成本地草稿，请明确要求「只写 Markdown，不发布 Issue」。

## Model-invoked · 可自动选用，也可以手动调用

| 第三方 Skill | 用途 |
| --- | --- |
| [code-review](third-party/code-review/SKILL.md) | 按项目规范与需求审查代码变更。 |
| [diagnosing-bugs](third-party/diagnosing-bugs/SKILL.md) | 复现、定位并验证复杂缺陷和性能回退。 |
| [tdd](third-party/tdd/SKILL.md) | 用测试驱动开发，依次完成失败测试、实现和重构。 |

## 安装

克隆或下载本仓库，将需要的单个 Skill 目录完整复制到 Codex 的个人 Skills 目录。保留其中的 `agents`、`references` 或 `scripts` 等子目录。若存在同名目录，先检查已有版本，避免覆盖本地修改。

```sh
git clone https://github.com/Meruemz0/meruem_skills.git
```

例如安装教学 Skill 时，复制 `customize/step-by-step-learning` 目录。安装后在新会话中调用。

## 来源与许可

自制教学 Skill 由 Meruemz0 整理。第三方目录选自 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills) 的 [vinvcn 简体中文版本](https://github.com/vinvcn/mattpocock-skills-zh-CN)，保留 [MIT 许可证及版权声明](third-party/LICENSE)。该许可证仅适用于第三方目录。
