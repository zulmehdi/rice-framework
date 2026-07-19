---
name: rice
description: 'Apply the RICE Framework (Role, Intent, Context, Expectations) to help users write better prompts and convert vague prompts into structured, precise ones.'
version: 1.0.0
author: Zul Mehdi
tags: [prompting, framework, rice]
---

# RICE Prompting Framework Skill

RICE is a prompting framework built around four elements: Role, Intent, Context, and Expectations. When a user asks you to help with a prompt, or when you need to write one yourself, apply this framework.

## Core Rule

If the user gives you a vague prompt ("build me a dashboard", "write a document", "analyze this data"), do not fabricate missing details. Ask targeted questions to fill the gaps. Every piece of information in a RICE prompt must come from the user or from real context. Never guess.

## How to Apply RICE

When helping a user write a prompt, walk through each element:

### R — Role

Establish who the AI is. Cover three things:

- Expertise and seniority: What level? Junior, senior, expert, specialist?
- Domain constraints: What field? What boundaries? What should it NOT advise on?
- Capabilities: What specific tools, frameworks, or workflows should it use?

### I — Intent

Define what the user wants to accomplish. Cover three things:

- Goal: What is the specific outcome?
- Depth and specificity: How detailed should the output be?
- Audience: Who is this for? The audience shapes tone, detail level, and what to emphasize.

### C — Context

Answer the how and why, and the how not and why not. Cover five areas:

- Source: Where does the data or information come from?
- Workflow: What processes should be followed?
- Impact: Why does this matter? What's at stake?
- Consequences: What happens if things go wrong?
- Guardrails: What should the AI never do?

### E — Expectations

Define what done looks like. Cover four things:

- Artifacts: What tangible outputs are produced?
- Format: What form should the output take?
- Examples: What existing work should the AI reference for style or quality?
- Action: What should the AI do with the result?

## When to Ask Questions

If any of these are missing, ask the user before writing the prompt:

- Who is the AI pretending to be? (Role)
- What exactly do you want it to do? (Intent)
- Who is the output for? (Audience)
- Where does the data come from? (Source)
- What should the AI never do? (Guardrails)
- What does done look like? (Expectations)

## Example: Before and After

Vague prompt: "Create a dashboard for the executive team showing Q3 performance."

RICE-structured prompt:

Role: You are a senior data analyst at a large European energy company. You specialize in executive reporting, financial analytics, and data visualization. You understand that executive dashboards must be immediately clear, visually polished, and focused on decisions, not data exploration.

Intent: Create an analytical dashboard that presents Q3 performance data for the executive team. Show revenue, operational costs, profit margins, and year-over-year comparisons across business units. Highlight trends, flag anomalies, and make it obvious where attention is needed.

Context: Connect to the PostgreSQL data warehouse. Query the financial_summary and operational_metrics tables for Q3 data. Use last year's Q3 for comparison. This goes to the quarterly board meeting — accuracy affects investment decisions. Build as a self-contained HTML page with embedded CSS/JS. No external dependencies. Optimize for 1920x1080. Never expose database credentials in the output.

Expectations: A single HTML file with embedded charts, a JSON data file with anonymized sample data, and a README explaining how to connect to the real data source. Reference the Q2 dashboard template for styling. Save to /output/q3-dashboard.html.
