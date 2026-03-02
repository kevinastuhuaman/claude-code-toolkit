# claude-code-toolkit 🛠️ — 55 Claude Code skills + 43 CLI tools; every repeated action became an automation.

<p align="center">
  <img src="assets/hero.png" alt="claude-code-toolkit hero" width="1100">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Claude_Code-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
</p>

A collection of 55 Claude Code skills and 43 CLI tools built over 3 months of intensive AI-assisted development. Every repeated workflow became a skill, every manual command became a CLI tool. From one-command deploys to automated newsletter publishing to smart home integration. None of it was planned — each one solved a specific friction point.

> **Note:** This is a closed-source project. The README documents the architecture and learnings.

## What it does

- 55 Claude Code skills: deployment, testing, content publishing, CRM, analytics
- 43 CLI tools: `lights`, `alexa`, `gemini-image`, `ghost`, `hubspot`, `render-env`, `chrome-debug`, and more
- Skills trigger on natural language: "deploy to production" fires the full deploy pipeline
- CLI tools are single-purpose: `lights blue`, `alexa say "done"`, `ghost publish file.html`
- Auto-created: when a workflow was repeated 3+ times, it became a skill
- Cross-tool orchestration: skills compose CLI tools into pipelines

## How it works

```
User intent ("publish newsletter")
    |
    v
Claude Code loads skills from ~/.claude/skills/
    |
    v
Matches intent to skill trigger pattern
    |
    v
Executes skill steps (which call CLI tools)
    |
    +-- ghost CLI --> publishes to Ghost CMS
    +-- optimize-image --> compresses cover image
    +-- SES proxy --> sends email
    +-- alexa say "newsletter published"
```

Skills live in `~/.claude/skills/` as markdown files with trigger patterns and step-by-step instructions. CLI tools live in `~/.local/bin/` as Node.js or Bash scripts. Skills compose tools — "publish newsletter" calls `ghost`, which calls the SES proxy, which calls `optimize-image`.

## Tech stack

- **Skills:** Markdown files with structured triggers and steps
- **CLI tools:** Node.js and Bash scripts
- **Runtime:** Claude Code (Anthropic CLI)
- **Integration:** Chrome DevTools Protocol, Govee API, VoiceMonkey, Ghost, HubSpot, AWS SES
- **Config:** JSON settings in `~/.claude/`

## What I learned

- The threshold for automation is lower than you think — if you do something 3 times, it should be a skill
- Skills compose better than monolithic scripts — small, single-purpose tools combined by an AI orchestrator is more flexible than complex bash scripts
- 55 skills accumulated organically over 3 months — I never sat down to "build a toolkit," each one solved a specific friction point
