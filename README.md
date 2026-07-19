# RICE Framework

RICE helps you state an agent's Role, Intent, Context, and Expectations clearly. Choose the resource that fits the way you work.

## Write a prompt yourself

Use the [reusable RICE prompt template](template/RICE_TEMPLATE.md) when you want to create a new prompt from scratch. Its [README](template/README.md) explains how to use it.

## Convert an existing prompt

Use the [RICE prompt converter](converter-prompt/RICE_CONVERTER.md) when you already have a prompt and want to make it clearer without losing facts. Its [README](converter-prompt/README.md) explains how to use it.

## Learn from examples

Use the [examples](examples/) to see RICE applied to realistic work.

- [Analytical dashboard for top management](examples/analytical-dashboard-for-top-management.md) shows how a vague dashboard request becomes a complete prompt for an executive audience.
- [Resource-generation prompts](examples/rice-prompts-to-generate-rice-resources.md) documents the prompts used to create this repository's supporting materials. It is reference material, not a copy-and-paste RICE prompt for end users.

## Add RICE to a coding agent

RICE has two skill distributions. Choose one for a given agent session. Do not load both, because they contain the same framework instructions.

### Auto-discovered skill

Use the [canonical RICE skill](skills/.agents/skills/rice/SKILL.md) with tools that scan `.agents/skills/<skill-name>/SKILL.md` in a repository. Copy `skills/.agents` into the project, then ask the agent to write, improve, audit, or convert a prompt. The tool discovers and loads RICE when it applies.

### Manual-loader skill

Use the [agent-skill instructions](skills/agent-skill/AGENTS.md) and [manual RICE skill](skills/agent-skill/RICE_SKILL.md) with tools that read project-level instruction files but do not scan `.agents/skills/`.

1. Copy `skills/agent-skill/AGENTS.md` into the instruction file your tool reads, such as `AGENTS.md` or `CLAUDE.md`.
2. Keep `RICE_SKILL.md` beside that instruction file, or update the relative link in `AGENTS.md` to its installed location.
3. Ask the agent to write, improve, audit, or convert a prompt. It will load the manual RICE skill when it applies.

For the full explanation of the framework and more examples, read [The RICE Framework for AI Prompting](rice.md).
