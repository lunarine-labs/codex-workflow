# Codex 工作流

Skill 是放在 `SKILL.md` 里的可复用任务指引。这套 Skill 用于开放式研发，帮助 Codex 调研、设计、实现和验证。`AGENTS.md` 模板提供日常工程协作和交付沟通规则。

| 文件 | 用途 |
| --- | --- |
| [自主研发 Skill](skills/autonomous-research-development/SKILL.md) | 从目标出发，推进调研、实现和验证 |
| [Review 指引](skills/autonomous-research-development/references/review.md) | 专项审查的证据、影响分级和后续处理 |
| [工作配置模板](templates/AGENTS.md) | 工程决策、交付汇报和 Human Communication 规则 |

## 安装

1. 下载或克隆本仓库。将 `skills/autonomous-research-development/` 完整复制到目标项目的 `.agents/skills/`，使入口位于 `.agents/skills/autonomous-research-development/SKILL.md`。希望所有项目都能使用时，复制到 `~/.agents/skills/`。
2. 如需工作配置，把 [模板](templates/AGENTS.md) 中需要的规则合并到项目根目录的 `AGENTS.md`。全局配置默认位于 `~/.codex/AGENTS.md`。如果设置了 `CODEX_HOME`，使用该目录。已有 `AGENTS.override.md` 时，将规则合并到实际生效的文件。
3. 在目标项目打开 Codex 会话，输入 `$autonomous-research-development` 选择 Skill，再描述目标、约束和验收条件。如果列表里找不到该 Skill，重启 Codex。

Skill 适合需要自主探索的研发任务。普通小改和常规排障沿用项目原有做法。需要专项审查时，明确提出 Review 或审计要求。

[Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills) · [AGENTS.md 指南](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## 许可证

本仓库的 README、自主研发 Skill、Review 指引和 AGENTS.md 工作配置模板（含 Human Communication）均采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。完整条款见 [LICENSE](LICENSE)。

许可允许分享和改编，包括商业使用。再分发时，请适当署名、附上许可链接，并标注所做的修改。推荐署名为 [lunarine-labs/codex-workflow](https://github.com/lunarine-labs/codex-workflow)。第三方名称、商标及外链内容按其各自的权利与条款处理。
