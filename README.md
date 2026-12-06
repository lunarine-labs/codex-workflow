# Codex 工作流

这套配置用于开放式研发和代码审查。自主研发 Skill 指导调研、设计取舍、实验和验证。工作配置模板约定怎样推进工作、核对实际结果，并用自然的中文汇报。

| 文件 | 用途 |
| --- | --- |
| [自主研发 Skill](skills/autonomous-research-development/SKILL.md) | 从目标出发，推进调研、实现和验证 |
| [Review 指引](skills/autonomous-research-development/references/review.md) | 专项审查的证据、影响分级和后续处理 |
| [工作配置模板](templates/AGENTS.md) | 工程决策、交付汇报和 Human Communication 规则 |

## 安装

1. 把整个 `skills/autonomous-research-development` 文件夹复制到目标项目的 `.agents/skills/`。希望所有项目都能使用时，复制到用户目录下的 `~/.agents/skills/`。保留文件夹里的 `references/`。
2. 将 [工作配置模板](templates/AGENTS.md) 中需要的规则合并到目标项目根目录的 `AGENTS.md`。希望跨项目使用时，可以合并到 `~/.codex/AGENTS.md`。已有配置建议保留，再按项目补充具体约定。
3. 开启新的 Codex 会话，输入 `$autonomous-research-development`，再描述目标、已有约束和希望验证的结果。

Skill 适合需要自主探索的研发任务。普通小改和常规排障沿用项目原有做法。需要专项审查时，明确提出 Review 或审计要求。

[Codex Skills 文档](https://developers.openai.com/codex/skills) · [AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md)
