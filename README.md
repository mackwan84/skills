# Solution Design & Solution Review

**English** · [简体中文](README.zh-CN.md)

Two [Agent Skills](https://agentskills.io/specification) for coding agents. Before you build, decide what to reuse. As you plan and implement, check that the spec, tickets and code still reflect the decisions you made.

| Skill | When to use it | What you get |
| --- | --- | --- |
| [`solution-design`](skills/solution-design/SKILL.md) | Choosing a framework, adding a complex feature or reconsidering a custom implementation | A comparison of viable options, evidence for the recommendation, what to reuse or build, and trade-offs that need your input |
| [`solution-review`](skills/solution-review/SKILL.md) | After writing a spec, splitting work into tickets or implementing a feature | A check of each decision against the available work, the earliest point where it went off course, and the smallest suggested fix |

Use either skill on its own or both together. Each directory contains a `SKILL.md` entry point and supporting material in `references/`. No changes to project instructions, additional skills or setup scripts are required.

## Install and use

[Download and extract the ZIP](https://github.com/mackwan84/skills/archive/refs/heads/main.zip) or use an existing checkout. Copy each skill directory you want from [skills](skills) into a location your client reads. Choose the project directory for a single repository or the personal directory to use the skill across projects.

| Client | Project directory (relative to the project root) | Personal directory | Invoke the design skill |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/solution-design` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$solution-design` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | `~/.config/opencode/skills/` | `@solution-design` |
| [VS Code (Copilot harness)](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/` | `~/.copilot/skills/` | Type `/` in chat and select `solution-design` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` | Check `/skills list`, then ask for `solution-design` by name |

For example, a project installation for Claude Code should contain `.claude/skills/solution-design/SKILL.md`. To run a review, substitute `solution-review` for `solution-design`. For other compatible clients, follow the client's documentation for skill locations and invocation.

Both skills instruct the agent to wait for an explicit request. Codex also reads `agents/openai.yaml` to disable implicit invocation. Other clients can ignore that file. Whether you can prevent automatic loading depends on the client's settings.

### Optional CLI installation

If you have Node.js and npx, you can also use the [skills CLI](https://github.com/vercel-labs/skills). This example installs both skills for Claude Code in the current project.

```sh
npx skills add mackwan84/skills -a claude-code --skill solution-design solution-review
```

Replace `claude-code` with `codex`, `opencode` or another [client identifier](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Add `-g` for a personal installation. To install one skill, list only its name after `--skill`. Choose either manual copying or the CLI.

The CLI may use the shared `.agents/skills/` directory. If a skill doesn't appear, check the directory your client reads against the table above. For example, the Copilot harness in VS Code can read `.github/skills/` directly.

## Try it

Start with a goal and the constraints that matter to the decision.

```text
Use solution-design to plan offline invoice export for our desktop app.
Check what our existing reporting component can do before proposing a new engine.
Long lines of Chinese text must survive page breaks. Show the total exactly
once, on the last page.
```

After agreeing on an approach, review the spec and tickets in the same conversation.

```text
Use solution-review to check the export spec and tickets against the decisions
we just approved.
```

In a new conversation, point the agent to the original decisions and the work to review. For example, if the project has an architecture decision record (ADR), try this prompt.

```text
Use solution-review to check the current branch and uncommitted changes against
docs/adr/002-report-engine.md and the export spec. List any gaps in the evidence.
```

If your client can read project files but has no skills menu, give it the path to `SKILL.md` and ask it to read the supporting files as needed. Web research, experiments and access to issue trackers depend on the client's tools and permissions.

## Why keep the original decision?

Suppose the team agrees to let the existing engine paginate invoices and show the total only on the last page. The spec omits the rule about totals. A ticket then asks for a total on every page. Following that ticket alone could break a correct implementation.

| Original decision | Spec | Export ticket | Implementation |
| --- | --- | --- | --- |
| Use the existing engine for pagination | Preserved | Preserved | Verified in the export path |
| Show the total only on the last page | Missing | Requires a total on every page | Correctly shows it only on the last page |

Here, restore the missing rule in the spec, fix the ticket and keep the working code. If the export also takes longer than expected, examine that separately. The implementation can follow the decision even when the assumptions behind it no longer hold.

A simple decision can stay in the current conversation. For later reviews, keep an approved record you can retrieve. With only a spec, you can still check downstream work, but you can't tell whether the spec dropped an earlier decision.

## Using these skills with Matt Pocock's workflow

If you use [Matt Pocock's skills](https://github.com/mattpocock/skills), run design after clarifying requirements and before writing the spec. Review once after splitting the work into tickets and again after implementation.

```text
grill-with-docs
solution-design
to-spec
to-tickets
solution-review
implement-spec
solution-review
```

These are skill names. Run the steps you need using your client's invocation syntax. You start each step. The design skill won't install project dependencies or begin implementation. The review skill is read-only by default. Neither skill automatically blocks later work.

## Design influences

- [Matt Pocock Skills](https://github.com/mattpocock/skills) for independent skills and handoffs
- [ECC Search First](https://github.com/affaan-m/ECC/blob/main/skills/search-first/SKILL.md) for finding existing solutions before building
- GSD for [project research](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-project-researcher.md) and [phase research](https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-phase-researcher.md)
- [BMAD Deep Recon](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/core-tools/bmad-deep-recon/references/selection.md) for screening options against constraints and comparing trade-offs

[MIT License](LICENSE) · mackwan84
