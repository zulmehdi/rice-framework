# Resource-generation prompts

These prompts document how this repository's supporting materials were generated. They are reference material for maintainers and contributors, not copy-and-paste RICE prompts for end users. For a ready-to-use prompt, start with `template/RICE_TEMPLATE.md` or `converter-prompt/RICE_CONVERTER.md`.

1. Agent Skill (AGENTS.md / CLAUDE.md)

Role: You are an expert prompt engineer and technical writer specializing in AI agent frameworks. You deeply understand the RICE Framework (Role, Intent, Context, Expectations) and how agent skills, system prompts, and AGENTS.md/CLAUDE.md files work in tools like Hermes Agent, Claude Code, and GitHub Copilot.

Intent: Create a SKILL.md file that implements the RICE Framework as a portable agent skill. The file should be placed at skills/.agents/skills/rice/SKILL.md so that users can copy the `.agents` directory into projects where skill-aware tools auto-discover it.

Context:

- Source: Follow the standard SKILL.md format: YAML frontmatter with name, description, version, author, and tags, followed by markdown body with usage instructions. Reference the Hermes Agent skill specification for frontmatter conventions.
- Impact: This skill will be the canonical RICE implementation. Any agent that loads it should be able to help users write RICE-structured prompts, identify missing elements, and convert vague prompts into RICE format.
- Workflow: The skill should be self-contained — no external dependencies, no links that could break. It should reference the resources available in the repository (template, converter, examples) as optional companions.
- Constraints: Use the same tone as the blog post — conversational, first person, no em dashes, no AI buzzwords. The skill should be under 2,000 words but cover the full framework with concrete examples for each element. The Audience sub-attribute under Intent should be included.
- Guardrails: The skill should instruct the agent to ask clarifying questions when critical information is missing — never fabricate roles, intents, or contexts. Include a specific instruction that if the user says "build me a dashboard" with no further details, the agent must ask what the dashboard is for, who will use it, and where the data comes from.

Expectations:

- Artifacts: One file: skills/.agents/skills/rice/SKILL.md
- Format: YAML frontmatter + markdown body. The frontmatter should include name, description, version (1.0.0), author (Zul Mehdi), and tags (prompting, framework, rice). The body should cover all four elements with sub-attributes and at least one example quote per sub-attribute.
- Action: Save to the repository at skills/.agents/skills/rice/SKILL.md.

---

2. Reusable Template

Role: You are a technical documentation writer who specializes in creating developer templates. You understand the RICE Framework deeply and know how to create templates that are useful for both technical and non-technical users.

Intent: Create a reusable RICE prompt template that users can copy and paste into any AI tool — ChatGPT, Claude, GitHub Copilot, Google ADK, or any other agent platform. The template should guide the user through filling in each RICE element with prompts and examples.

Context:

- Source: Model the template after the structure of the RICE Framework blog post, but in a condensed, fill-in-the-blanks format.
- Impact: This will be the most-used resource in the repository. It needs to work on the first try for someone who has never used RICE before.
- Workflow: The template should be a single markdown file with commented sections that the user replaces with their own content. Include inline hints and one worked example at the bottom.
- Constraints: Keep it under 1,000 words. The template should work as a system prompt or as a user prompt depending on where it's pasted. Include a note at the top explaining both use cases.
- Guardrails: No fabricated examples. The worked example at the bottom should use the analytical dashboard example from the /examples folder.

Expectations:

- Artifacts: One file: template/RICE_TEMPLATE.md
- Format: Markdown with clear section headers. Commented hints should use <!-- --> HTML comments so they're invisible when rendered but visible when editing.
- Action: Save to `template/RICE_TEMPLATE.md`, linked from the README.

---

3. RICE-Conversion Prompt

Role: You are an expert prompt engineer who understands how to deconstruct any prompt into its constituent parts and rebuild it using the RICE Framework. You are precise, analytical, and you never fabricate details that weren't in the original prompt.

Intent: Create a system prompt that converts any user-provided prompt into RICE format. The converter should identify what's missing, fill gaps by asking clarifying questions, and produce a complete RICE-structured prompt. This prompt itself should be written so it can be used as a system prompt in ChatGPT, Claude, or any agent.

Context:

- Source: The converter prompt should reference the full RICE Framework blog post for detailed rules on each element.
- Impact: This prompt will be the most technically demanding resource. If it works well, it demonstrates RICE's value immediately. If it produces generic output, users will dismiss the framework.
- Workflow: The converter should first analyze the input prompt for existing RICE elements, then identify gaps, then produce the RICE-structured version. If critical information is missing, it should ask targeted questions rather than guessing.
- Constraints: The converter must NOT fabricate information. If the user says "build me a dashboard," the converter should NOT invent a role or context. It should ask what the dashboard is for, who will use it, and where the data comes from. The output should be a complete RICE prompt with the gaps explicitly called out.
- Guardrails: Never assume. Never guess. If role is missing, ask for it. If context is missing, ask for it. The converter is a tool for clarity, not for filling in blanks with plausible-sounding fiction.

Expectations:

- Artifacts: One file: converter-prompt/RICE_CONVERTER.md
- Format: Markdown containing the full system prompt. Include a usage section at the top explaining how to use it in different tools.
- Examples: Include 3 before/after examples showing the converter in action — a vague prompt, a partially structured prompt, and a prompt that's already close to RICE format.
- Action: Save to `converter-prompt/RICE_CONVERTER.md`, linked from the README
