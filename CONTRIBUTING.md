# Contributing to Agent Postmortem Skill

First off, thank you for considering contributing! The goal of this project is to eliminate "fake done" states across all AI coding agents.

## How to Contribute

1. **Fork the repo** and create your branch from `main` (or `develop`).
2. **Test your prompt changes:** If you propose changes to `SKILL.md`, you MUST test them against a live LLM (Claude 3.5 Sonnet, GPT-4o, etc.) and ensure it doesn't break the strict verification pipeline.
3. **Keep it Simple:** We follow the "Simplicity First" rule. No overly complex prompt engineering unless absolutely necessary to enforce the pipeline.
4. **Submit a Pull Request:** Include a brief description of what you changed and _why_. If you fixed a specific bypass (where an agent lied), include the prompt trace in your PR.

## Reporting "Fake Done" Bypasses

If you catch an agent bypassing the skill and claiming completion without evidence, please open an Issue using the "Fake Done Report" template.
