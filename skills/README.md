# RICE skills

This folder contains two equivalent RICE skill distributions. Use only one in an agent session, because both provide the same framework instructions.

## Auto-discovered skill

Use [.agents/skills/rice/SKILL.md](.agents/skills/rice/SKILL.md) with tools that discover skills in `.agents/skills/<skill-name>/SKILL.md`. Copy the `.agents` directory into your project, then ask the agent to write, improve, review, or convert a prompt.

## Manual-loader skill

Use [agent-skill/AGENTS.md](agent-skill/AGENTS.md) and [agent-skill/RICE_SKILL.md](agent-skill/RICE_SKILL.md) with tools that read a project-level instruction file but do not discover skills automatically.

1. Copy `AGENTS.md` into the instruction file your tool reads, such as `AGENTS.md` or `CLAUDE.md`.
2. Keep `RICE_SKILL.md` beside it, or update the relative link in `AGENTS.md`.
3. Ask the agent to write, improve, review, or convert a prompt.
