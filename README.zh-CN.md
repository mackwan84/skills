# Solution Design & Solution Review

[English](README.md) · **简体中文**

两份面向编程智能体的 [Agent Skills](https://agentskills.io/specification)。开发前，先查清哪些能力可以复用。拆分任务和交付代码后，再回到原始决定，检查有没有遗漏或走样。

| 技能 | 什么时候用 | 会得到什么 |
| --- | --- | --- |
| [`solution-design`](skills/solution-design/SKILL.md) | 选框架、引入复杂功能、重新评估自研模块 | 候选方案、关键证据、复用与自研边界、需要你决定的取舍 |
| [`solution-review`](skills/solution-review/SKILL.md) | 规格写完、任务拆完或代码实现后 | 每项决定在各阶段的落实情况、最早出现偏差的位置、最小修正建议 |

两份技能可以独立使用。每份技能的入口是 `SKILL.md`，配套资料放在同目录的 `references/`。无需修改项目指令、安装其他技能或运行脚本。

## 安装与调用

[下载仓库 ZIP](https://github.com/mackwan84/skills/archive/refs/heads/main.zip) 并解压，或使用已有的仓库副本。将 [skills](skills) 下需要的技能目录完整复制到客户端识别的位置。只想在一个项目中用，选项目目录。希望跨项目使用，选个人目录。

| 客户端 | 项目目录（相对项目根目录） | 个人目录 | 调用设计技能 |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/solution-design` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$solution-design` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | `~/.config/opencode/skills/` | `@solution-design` |
| [VS Code（Copilot 执行环境）](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/` | `~/.copilot/skills/` | 在聊天中输入 `/`，选择 `solution-design` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` | 用 `/skills list` 确认已发现，再明确要求使用 `solution-design` |

例如，Claude Code 的项目级入口应为 `.claude/skills/solution-design/SKILL.md`。调用审查技能时，把名称换成 `solution-review`。其他兼容客户端按各自文档选择安装目录和调用方式。

两份技能都要求用户主动点名。Codex 还会读取 `agents/openai.yaml` 关闭隐式调用。其他客户端可以忽略这个文件，能否从客户端层面禁止自动加载取决于各自的设置。

### 可选的命令行安装

已安装 Node.js 和 npx 的用户也可以使用 [skills](https://github.com/vercel-labs/skills) 命令。以下示例将两份技能装到当前项目的 Claude Code 目录。

```sh
npx skills add mackwan84/skills -a claude-code --skill solution-design solution-review
```

按需把 `claude-code` 换成 `codex`、`opencode` 或其他[客户端标识](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。加 `-g` 可安装到个人目录。只装一份时，在 `--skill` 后保留对应名称。复制目录和命令行安装任选一种即可。

安装工具可能选择多个客户端共用的 `.agents/skills/`。如果客户端未列出技能，请对照上表核实它实际读取的目录。例如 VS Code 的 Copilot 执行环境可直接使用 `.github/skills/`。

## 试一次

在已有项目里，给出目标和真正影响选择的约束。

```text
请使用 solution-design。我们要给桌面应用加一个离线发票导出功能。
请先看现有报表组件能做什么，再判断是否需要新引擎。
中文长行跨页不能丢失，合计只能在最后一页出现一次。
```

确认方案后，在同一个会话里审查规格和任务。

```text
请使用 solution-review，对照刚才确认的决定检查导出规格和任务。
```

换会话后，提供原始决定和需要检查的对象。例如项目已有架构决策记录（ADR）时，可以这样用。

```text
请使用 solution-review，对照 docs/adr/002-report-engine.md 和导出规格，
检查当前分支及未提交改动。单独列出缺少证据的部分。
```

如果客户端没有技能菜单，但可以读取项目文件，也可以在请求里直接指定 `SKILL.md` 的路径，并让它按需读取同目录的参考资料。联网调研、运行实验和读取任务系统都受当前客户端的工具与授权范围限制。

## 为什么要留一份原始决定

假设团队已经确认由现有引擎分页，合计只出现在末页。后来规格漏写了合计规则，任务又要求每一页都打印合计。只看任务，可能会把正确的代码改坏。

| 原始决定 | 完整规格 | 导出任务 | 实际输出 |
| --- | --- | --- | --- |
| 由现有引擎分页 | 已保留 | 已保留 | 已验证使用现有引擎 |
| 合计只出现在末页 | 遗漏 | 错写为每页 | 仅末页，符合原决定 |

这个例子应当先补规格、纠正任务，保留已经正确的实现。即便实际导出耗时超过选型时的预期，也要分别判断实现是否合规、选型依据是否仍成立。

简单决定可以留在当前会话里。跨会话审查时，保留能找回的已确认记录。只有规格时，仍可核对后续工作，但无法据此证明规格没有遗漏更早的决定。

## 配合 Matt Pocock 的技能

如果你在使用 [Matt Pocock 的工作流](https://github.com/mattpocock/skills)，可以在需求谈清后、写规格前插入设计，在拆完任务和完成开发后分别做一次审查。

```text
grill-with-docs
solution-design
to-spec
to-tickets
solution-review
implement-spec
solution-review
```

以上是技能名称，按客户端的调用方式逐步使用。按任务需要选择步骤，每一步由你启动。设计技能不会自动安装项目依赖或启动开发，审查技能默认只读。它们不会自动拦截后续工作流。

## 设计参考

- [Matt Pocock Skills](https://github.com/mattpocock/skills) 的独立技能与工作交接方式
- [ECC Search First](https://github.com/affaan-m/ECC/blob/main/skills/search-first/SKILL.md) 的复用优先策略
- GSD 的[项目调研](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-project-researcher.md)与[阶段调研](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-phase-researcher.md)
- [BMAD Deep Recon](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/core-tools/bmad-deep-recon/references/selection.md) 的约束筛选与方案比较方法

[MIT License](LICENSE) · mackwan84
