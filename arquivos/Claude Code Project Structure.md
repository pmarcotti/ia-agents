# Claude Code Project Structure - November 2026

https://lnkd.in/p/dyM4u-W3

https://www.linkedin.com/in/jeanklee/

It gets much better when your project structure starts carrying the context for you.

A lot of people focus on prompts, commands, and agents.

But once you use Claude Code on real projects, the files around it become just as important.

A clean setup can define how Claude understands your codebase, which tools it can access, what rules it follows, and how specialized agents behave.

Here’s the structure I’d use:

→ CLAUDE.md
Keep the project overview, stack, commands, and coding conventions Claude should understand every session.

→ AGENTS.md
Useful for reusable agent instructions across tools like Claude Code, Codex, Cursor, and Copilot.

→ .mcp.json
Define project-level MCP servers for GitHub, Jira, Slack, databases, and other external systems.

→ .claude/settings.json
Control permissions, models, hooks, plugins, sandboxing, and environment behavior.

→ rules/
Break coding standards, testing rules, and API conventions into smaller modular files.

→ skills/
Create reusable capabilities Claude can load only when the task requires them.

→ agents/
Give specialized sub-agents focused roles like code review or security auditing.

→ workflows/
Orchestrate multiple agents into repeatable engineering processes.

→ hooks/
Automate validation, linting, formatting, and safety checks around tool execution.

The bigger lesson is that Claude Code should not depend on one giant prompt.

Structure the context, permissions, workflows, and reusable knowledge around it.

That is when it starts feeling less like an AI coding assistant and more like part of your engineering system.

📌 Also watch, Hundreds of Hours of Learning Claude Code in 10 minutes
👉 https://lnkd.in/gnmZYyzc

Save this as a reference for your next Claude Code project.
♻️ Repost if you found this helpful.
👉 Follow Jean Lee for more practical AI engineering insights.
