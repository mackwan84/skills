# Solution Design & Solution Review

两份可以单独使用的 Codex 技能。开发前，先查清哪些能力可以复用。拆分任务和交付代码后，再回到原始决定，检查有没有遗漏或走样。

| 技能 | 什么时候用 | 会得到什么 |
| --- | --- | --- |
| [`$solution-design`](skills/solution-design/SKILL.md) | 选框架、引入复杂功能、重新评估自研模块 | 候选方案、关键证据、复用与自研边界、需要你决定的取舍 |
| [`$solution-review`](skills/solution-review/SKILL.md) | 规格写完、任务拆完或代码实现后 | 每项决定在各阶段的落实情况、最早出现偏差的位置、最小修正建议 |

两份技能都在 Codex 中显式调用。可以只装其中一个，无需修改 `AGENTS.md`，也无需安装其他技能。技能本身只包含 Markdown 和 Codex 配置。

## 安装

在目标项目目录中使用 [Vercel Skills CLI](https://github.com/vercel-labs/skills)。下面的命令需要 Node.js 和 npx，默认安装到当前项目。

```sh
npx skills add mackwan84/skills -a codex --skill solution-design solution-review
```

只装一个时，在 `--skill` 后保留对应名称即可。希望所有项目都能用时，加上 `-g`。也可以直接复制 [skills](skills) 下需要的完整子目录到项目的 `.agents/skills/`，保留其中的 `agents/` 和 `references/`。

## 试一次

在已有项目里，给出目标和真正影响选择的约束。

```text
$solution-design 我们要给桌面应用加一个离线发票导出功能。
请先看现有报表组件能做什么，再判断是否需要新引擎。
中文长行跨页不能丢失，合计只能在最后一页出现一次。
```

确认方案后，在同一个会话里审查规格和任务。

```text
$solution-review 对照刚才确认的决定，检查导出功能的规格和任务。
```

换会话后，提供原始决定和需要检查的对象。例如项目已有架构决策记录（ADR）时，可以这样用。

```text
$solution-review 对照 docs/adr/002-report-engine.md 和导出规格，
检查当前分支及未提交改动。单独列出缺少证据的部分。
```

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
$grill-with-docs
$solution-design
$to-spec
$to-tickets
$solution-review
$implement-spec
$solution-review
```

以上是逐步调用的顺序。按任务需要选择步骤，每一步由你启动。设计技能不会自动安装项目依赖或启动开发，审查技能默认只读。它们不会自动拦截后续工作流。

## 设计参考

- [Matt Pocock Skills](https://github.com/mattpocock/skills) 的独立技能与工作交接方式
- [ECC Search First](https://github.com/affaan-m/ECC/blob/main/skills/search-first/SKILL.md) 的复用优先策略
- GSD 的[项目调研](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-project-researcher.md)与[阶段调研](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-phase-researcher.md)
- [BMAD Deep Recon](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/core-tools/bmad-deep-recon/references/selection.md) 的约束筛选与方案比较方法

[MIT License](LICENSE) · mackwan84
