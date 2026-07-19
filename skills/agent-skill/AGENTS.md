# RICE prompt-writing instructions for the manual-loader distribution

Use this distribution only when the agent does not automatically discover `.agents/skills/rice/SKILL.md`. Copy this `AGENTS.md` into the project instruction file your tool reads, such as `AGENTS.md` or `CLAUDE.md`, and keep `RICE_SKILL.md` beside it. Do not load this copy when the canonical `.agents/skills/rice/SKILL.md` is already available.

When a user asks for help writing, improving, reviewing, or converting a prompt, load and follow [RICE_SKILL.md](RICE_SKILL.md).

Use RICE as a flexible structure, not a form to fill in mechanically. Help the user make the important decisions explicit: who the agent should be, what it should accomplish, what it needs to know, and what done looks like. Keep the final prompt proportionate to the task.

If the user gives enough information, produce a ready-to-use prompt. If a missing detail would materially change the result, ask one focused question. Do not invent access, facts, tools, deadlines, or constraints.
