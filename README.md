# Skills

A library of agent skills for Cursor and Claude. Each folder is a self-contained skill with a `SKILL.md` describing when it triggers and how it works.

## Skills

| Skill | Description |
|---|---|
| [benchmark](benchmark/SKILL.md) | Benchmarks multi-agent systems for cost, time, and quality. Finds seams between agents and stages to test separately, runs them and the end-to-end workflow across configurations, and writes a Markdown report in a per-system standard format (`.benchmark/standard.json`), committed through a pull request. Requires Node 18+ and the GitHub CLI. |
| [refactor](refactor/SKILL.md) | Behavior-preserving technical debt reduction with a multi-agent harness on the [Cursor SDK](https://cursor.com/docs/sdk/typescript). The find phase analyzes the code through a lens (SOLID for C# today) with an analyst, a doubter, and a judge, and proposes a technical debt register as a pull request. The fix phase resolves register items one at a time: characterization tests first, then a planned refactoring, verification, review, and a pull request per item. Requires Node 24, the .NET 10 SDK, the GitHub CLI, and `CURSOR_API_KEY`. |
| [evaluating-solid-principles](evaluating-solid-principles/SKILL.md) | A quick SOLID risk profile for a C# / .NET repository (Low/Medium/High/Critical per principle and overall), using the `refactor` skill's SOLID lens with no register or code changes. Install it alongside `refactor`. Requires the .NET 10 SDK. |
| [model-experiment](model-experiment/SKILL.md) | Runs the same agent task on the same input with two models, everything else equal, then compares the results item by item and walks the person through each disagreement. A single paired, qualitative comparison; for repeated trials and statistics, use `benchmark`. No requirements beyond the harness that runs the task. |
| [case-study](case-study/SKILL.md) | Documents a working session as a case study while it happens: the question, a timestamped record of actions, decisions and their reasoning, and outcomes. At the end it presents the record, drafts a write-up with findings tied to the record, and workshops it with the person one finding at a time. No requirements. |

## Installing a skill

Copy the skill's folder into your personal skills directory:

- Cursor: `~/.cursor/skills/<skill-name>/`
- Claude Code: `~/.claude/skills/<skill-name>/`

Or into a project's `.cursor/skills/` folder to share it with everyone working in that repo.
