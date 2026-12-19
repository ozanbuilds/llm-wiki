# LLM-Wiki — Obsidian Vault Template for AI-Powered Knowledge Management

An Obsidian vault pre-wired for [Claude Code](https://claude.ai/code) as its AI operator. Implements the Karpathy-style "LLM-Wiki" pattern: a structured, interlinked knowledge base that an LLM actively builds and maintains alongside you.

This is a **template**: clone it, personalise `CLAUDE.md`, delete the demo content, and you have a working second brain.

---

## How It Works

1. **`CLAUDE.md`** — the operations schema. Tells Claude Code who owns the vault, what the folder structure means, and exactly how to run each of its workflows: 6 core ones (Ingest, Query, Lint, MOC Creation, Log Rotation, Promotion), an optional Notion sync, and a client project lifecycle.
2. **Claude Code** — the AI operator. Opens the vault, reads `index.md` for navigation, and executes workflows on demand.
3. **Obsidian** — the interface. Browse notes, explore the graph view, use Dataview queries, write in context.

You give Claude Code plain-English commands:

```
ingest 00-Inbox/Clippings/my-article.md
process the inbox
promote Atlas 🧠/1-Literature Notes/AI Engineering/Roadmap.md
lint the vault
rotate the log
what are the tradeoffs between REST and GraphQL?
```

...and it builds the wiki for you.

---

## What's Included

| Layer | What it ships |
|---|---|
| **Schema** | `CLAUDE.md` — 8 workflows (6 core + optional Notion sync + client lifecycle) with concrete steps and grep commands, plus a scope boundary for what belongs in the wiki |
| **System Reference** | `Atlas 🧠/_System/misc/System Reference - How This Vault Works.md` — full human-readable spec of the system |
| **Note Templates** | 10 templates in `Atlas 🧠/_System/templates/`: literature note, fleeting note, permanent note, snippet, client page, project CLAUDE.md, 3 output types, Zotero integration |
| **Worked Examples** | 6 step-by-step ingest walkthroughs in `Atlas 🧠/_System/misc/`: PDF, book, SDK/framework docs, certification, online course, video |
| **Demo Content** | A self-contained Deep Work walkthrough (1 lit note → 1 concept page → 1 entity → 1 MOC + log entry). All marked `(demo)` for one-command removal |
| **Scaffold** | All 6 domain folders, Entities sub-folders, 0-Map of Content (Topics/Books/Videos), two-stream Inbox (Fleeting Notes/ + Clippings/), Archive, Assets, Outputs — empty and ready |
| **Other agents** | `AGENTS.md` points Codex, Cursor, GitHub Copilot and others at `CLAUDE.md` |
| **Repo hygiene** | `LICENSE` (MIT), `.gitignore`, `.github/` issue + PR templates, `.mcp.json.example` (your real `.mcp.json` stays out of git), minimal `.obsidian/` pre-config |

---

## Quick Start

```bash
git clone https://github.com/ozanbuilds/llm-wiki
cd llm-wiki
```

1. Open the folder in Obsidian (`File → Open folder as vault`). The bundled `.obsidian/` pre-registers Dataview and Templater — accept the install prompt.
2. Install Claude Code: `npm install -g @anthropic-ai/claude-code` (see [claude.ai/code](https://claude.ai/code))
3. Open a terminal in the vault folder and run `claude`
4. Follow [SETUP.md](SETUP.md) — about 20 minutes to personalise `CLAUDE.md` for your own projects

### Removing the demo content

The repo ships with a small Deep Work walkthrough so you can see how the pieces fit together. Once you've reviewed it:

```bash
find . -name "*(demo).md" -delete
```

Then open `log.md` and delete the single demo entry.

---

## Folder Structure

```
├── CLAUDE.md                        # Operations schema — Claude Code reads this first
├── AGENTS.md                        # Points other agents (Codex, Cursor…) at CLAUDE.md
├── index.md                         # LLM navigation map (one-liner per page)
├── log.md                           # Operations record, newest first (rotates at 30 entries)
├── How to use this vault.md         # Orientation page (read this in Obsidian first)
├── README.md / SETUP.md / etc.      # GitHub-facing docs
│
├── .github/                         # Issue + PR templates
├── .obsidian/                       # Pre-config: Dataview + Templater registered
├── .mcp.json.example                # Notion MCP config; copy to .mcp.json (gitignored)
│
├── 00-Inbox/
│   ├── Fleeting Notes/              # Your own jottings (deleted after ingest)
│   └── Clippings/                   # Obsidian Webclipper articles (archived after ingest)
│
├── Atlas 🧠/                        # The wiki — Claude Code owns this layer
│   ├── 0-Map of Content/
│   │   ├── Topics/                  # Topic MOCs (created at ≥4 pages per topic)
│   │   ├── Books/                   # Dataview LIST over #type/source/book
│   │   └── Videos/                  # Dataview LIST over #type/source/video
│   ├── 1-Literature Notes/          # Source-bound notes (books, courses, articles)
│   ├── Entities/                    # Tools & Frameworks / Companies & Products / People
│   ├── _System/
│   │   ├── templates/               # 10 note templates
│   │   └── misc/                    # 6 worked examples + System Reference
│   ├── 💻 Product & Engineering/    # Permanent concept pages
│   ├── 🎨 Brand & Identity/
│   ├── ✍️ Content & Marketing/
│   ├── 📈 Business & Growth/        # Project / venture overview pages (personalise)
│   ├── 🤝 Customer Success & Experience/  # Client overview pages (personalise)
│   └── ⚙️ Operations & Admin/
│
├── Outputs/                         # Finished essays, posts, scripts; Clients/<Client>/ for client deliverables
├── Assets/                          # Raw source materials (PDFs, articles, data)
└── Archive/                         # Superseded sources, archived clippings, rotated logs
```

---

## The Page Types

| Page type | Location | Purpose |
|---|---|---|
| **Literature Notes** | `Atlas 🧠/1-Literature Notes/` | What a *source* says — tied to a specific book, article, course |
| **Concept Pages** | `Atlas 🧠/[domain]/` | What *you* know — synthesised, source-independent, permanent |
| **Entities** | `Atlas 🧠/Entities/` | The *things* you work with — tools, frameworks, companies, people. Accumulate facts over time rather than explaining an idea |

Ingest creates literature notes. The Promotion Workflow extracts concept pages from them when the knowledge matures enough to stand alone. Entities are the three-shelf reference layer (Tools & Frameworks / Companies & Products / People) that concepts and notes link out to.

Sitting above all three is the navigation layer: `index.md` is the LLM's flat master map (read first every session), while Maps of Content in `Atlas 🧠/0-Map of Content/` are the human's curated "start here" pages for the graph view.

---

## Notion Integration (Optional)

Connect the vault to Notion so Claude Code can **read** your databases before brainstorming
(avoiding duplicate ideas and work already in flight) and **push** tasks, projects, and
content pipeline cards back to Notion with `obsidian://` backlinks after a planning session.

See [`NOTION_SETUP.md`](NOTION_SETUP.md) — takes about 5 minutes once you have a Notion
integration token. The vault runs fine without it.

---

## Why This Pattern

Most note systems are passive. The LLM-Wiki pattern makes your knowledge base an active participant — an AI that reads, writes, and maintains it alongside you. Read the full rationale in [`Atlas 🧠/_System/misc/System Reference - How This Vault Works.md`](Atlas%20%F0%9F%A7%A0/_System/misc/System%20Reference%20-%20How%20This%20Vault%20Works.md).

---

## Included: Three Claude Code Skills

The vault runs entirely on **plain-English commands** — you never *have* to learn a syntax. It also ships three Claude Code **skills** (slash commands) under `.claude/skills/`, for when you want the shortcut:

| Skill | What it does |
|---|---|
| `/vault-ingest` | Ingest a source, process the inbox or clippings, write the literature note, update cross-references, append to the log. |
| `/vault-lint` | Health-check the vault: orphan pages, broken wikilinks, `index.md` coverage, missing MOCs. |
| `/notion-sync` | *Optional.* Push tasks, projects and content-pipeline cards to Notion with `obsidian://` backlinks. Knowledge stays in the vault. |

`process the inbox` and `/vault-ingest` do the same thing — use whichever you prefer.

Each skill is just a folder with a `SKILL.md` carrying `name` and `description` frontmatter, so adding your own is a copy-paste away:

```markdown
---
name: my-skill
description: What it does, and the phrases that should trigger it.
---
```

---

## Use It From Your Phone or Another Computer

Claude Code can keep working on the vault when you're away from your desk. Both options need a paid Claude plan.

- **Remote Control (nothing to set up).** Run `claude --remote-control` in the vault, or `/rc` inside a session, then carry on from the Claude mobile app or [claude.ai/code](https://claude.ai/code). The session keeps running on your own computer, so your files, `.mcp.json` and Notion connection all work as usual. Your computer has to stay awake. [Docs](https://code.claude.com/docs/en/remote-control).
- **Cloud sessions (works with your computer off).** Push the vault to a **private** GitHub repo and start a session from the Code tab of the Claude app or claude.ai/code. It runs in a cloud machine that clones the repo, so only what is committed is there: `CLAUDE.md`, the skills and your notes. Your `.mcp.json` is not (it holds your token), so add Notion as a connector on claude.ai instead. Keep links and paths relative; the bundled skills already are. Remember that the whole repo is copied to that machine. [Docs](https://code.claude.com/docs/en/claude-code-on-the-web).

To read and edit notes yourself on the phone, use Obsidian mobile with whichever sync you prefer.

---

## Works With Other Agents

The vault is built for Claude Code, but nothing in it depends on one vendor: the workflows are plain markdown instructions. [`AGENTS.md`](AGENTS.md), the file Codex, Cursor, GitHub Copilot and many other agents read first, points them at `CLAUDE.md`. Two things stay Claude Code only: the `/vault-*` slash commands (ask for the workflow in plain English instead) and the bundled Notion MCP config.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Schema improvements, new templates, new worked examples, and generic concept pages are welcome.

## License

MIT — see [LICENSE](LICENSE). Use freely, personalise fully.
