# AGENTS.md

This vault's operating rules live in **[CLAUDE.md](CLAUDE.md)**. Read it first, then `index.md`, and follow its workflows exactly.

Notes for agents other than Claude Code (Codex, Gemini CLI, Cursor, GitHub Copilot and others):

- The workflows in `CLAUDE.md` are plain-language instructions. They work in any agent that can read and write files.
- The slash commands in `.claude/skills/` are a Claude Code feature. In another agent, ask for the workflow in plain English instead ("process the inbox", "lint the vault"); each skill's `SKILL.md` also reads as a checklist.
- Notion sync (Workflow 7) needs a Notion MCP connection set up in your own agent.
- If your agent looks for a different file name (for example `GEMINI.md`), create that file with one line: `Read AGENTS.md first.`
