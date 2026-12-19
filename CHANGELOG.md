# Changelog

All notable changes to this vault template are documented here.

Format: `## [version] — YYYY-MM-DD`

---

## [1.2.0] — 2026-12-19

Improvements proven in the maintainer's own vault since July, made generic.

### Fixed
- **Log rotation no longer archives the wrong entries.** `log.md` is now explicitly newest-first: Ingest, Promotion and Notion Sync add each entry at the top. The Log Rotation Workflow checks the order before cutting, splits by date rather than position, archives oldest-first and verifies the entry counts. Before, the template said to *append* entries and never said which end was newest, so logs drifted.
- **Your Notion token stays out of git.** `.mcp.json` was tracked even though `NOTION_SETUP.md` said it was gitignored, so a pasted token could be committed. The repo now ships `.mcp.json.example` and ignores `.mcp.json`. **Upgrading from 1.1.0 with a token in `.mcp.json`:** copy the file somewhere safe, discard your local change (`git checkout -- .mcp.json`), pull, then copy it back to `.mcp.json` (now ignored). If it was ever pushed, rotate the token.
- `/vault-ingest` and `/vault-lint` resolve the vault root with `${CLAUDE_PROJECT_DIR}`, so they behave the same from any working directory and in cloud sessions.
- The README, and the 1.0.0 notes below, listed a `CODE_OF_CONDUCT.md` that was never included. The README no longer claims it.

### Added
- **Workflow 8 — Client Project Lifecycle** (`CLAUDE.md` → *Client Work*): one hub page per client from intake to close, deliverables in `Outputs/Clients/<Client>/`, decisions as rows on the page, each client surprise split into a general concept page and a client-specific gotcha, cross-client patterns, and a rule that money never goes on the page.
- **Client Page Template** (`Atlas 🧠/_System/templates/`, now 10 templates) and the `Outputs/Clients/` folder.
- **Scope boundary and capture rule** in `CLAUDE.md`: what belongs in `Atlas 🧠/`, where personal reference goes instead, and routing saved links by subject.
- **Notion troubleshooting** in `NOTION_SETUP.md`: per-database connections, empty searches, the right database ID, and the two error signatures.
- **`AGENTS.md`**, so Codex, Cursor, GitHub Copilot and other agents find `CLAUDE.md`.
- README sections *Use It From Your Phone or Another Computer* (Remote Control and cloud sessions) and *Works With Other Agents*.

### Changed
- Workflow 7 and `/notion-sync`: one Content Pipeline card per platform post, with a channel field.
- The Projects table shows an example client row; the System Reference, `SETUP.md`, `CONTRIBUTING.md` and *How to use this vault* describe the new workflows.

---

## [1.1.0] — 2026-07-12

### Skills (`.claude/skills/`)
Two workflows from `CLAUDE.md` are now also invocable as named commands:
- **`/vault-ingest`** — Core Workflow #1 (Ingest): identify source → place (concept page vs literature note) → write from template → update `index.md`/`log.md`/MOC → dispose of the source.
- **`/vault-lint`** — Core Workflow #3 (Lint): 6 checks with ready-to-run bash (orphan pages, broken wikilinks, index coverage, stale one-liners, contradiction scan, missing MOCs) → prioritised health report.

Joins the existing `/notion-sync` skill. `CLAUDE.md` is unchanged — the skills package its workflows for one-command invocation.

---

## [1.0.0] — 2026-05-30

Initial public release.

### Schema (`CLAUDE.md`)
- 6 core workflows: Ingest, Query, Lint, MOC Creation, Log Rotation, Promotion
- **Lint Workflow** — 6 numbered checks with grep commands (orphan pages, broken wikilinks, index coverage, stale one-liners, contradiction scan, missing MOCs)
- **Promotion Workflow** — extract 1–N concept pages from a literature note; marks lit note with `promotes:` frontmatter; lit note retained as source record
- **Log Rotation Workflow** — auto-trigger at >30 entries; rotate overflow to `Archive/archived-logs.md`
- **Snippets convention** — `#type/snippet`-tagged files live alongside the concept they implement (no dedicated `Snippets/` folder); discover via Dataview `LIST FROM #type/snippet`
- **Two-stream Inbox** — `00-Inbox/Fleeting Notes/` (manual jottings, deleted after ingest) + `00-Inbox/Clippings/` (Obsidian Webclipper articles, archived to `Archive/Clippings/` after ingest)

### Note Templates (`Atlas 🧠/_System/templates/`)
9 ready-to-use templates:
- Literature Note Template
- Fleeting Note Template
- Permanent Note Template
- Snippet Template
- Project CLAUDE.md Template (for downstream code projects)
- Output — Essay Template
- Output — Script Template
- Output — Thread Template
- Zotero Integration Template

### Worked Examples (`Atlas 🧠/_System/misc/`)
6 step-by-step ingest walkthroughs covering every source type:
- Example - Ingesting a PDF
- Example - Reading a Book
- Example - Reading Tool Docs *(for SDK and framework documentation)*
- Example - Studying for a Certification
- Example - Taking an Online Course
- Example - Watching a Video

### System Reference (`Atlas 🧠/_System/misc/System Reference - How This Vault Works.md`)
Comprehensive human-facing operations doc:
- Core philosophy (Library vs Lab, CODE + PARA mapping)
- Karpathy `llm-wiki` ↔ this vault mapping
- Zettelkasten note-type mapping (Fleeting / Literature / Permanent → Concept Page + `## My Take`)
- 6 knowledge domains explained
- Tag system (sources, knowledge types, content types, status)
- Promotion, Lint, Log Rotation workflows (cross-linked to `CLAUDE.md` for procedural detail)
- Zotero & Readwise integration patterns
- Vibe-coding workflow — connect external code projects back to the vault

### Demo Content
A self-contained Deep Work walkthrough showing how the pieces fit together:
- 1 literature note → 1 concept page → 1 entity page → 1 Topic MOC + matching `log.md` entry
- All demo files marked `(demo)` in filename and tagged `#status/demo` for one-command removal: `find . -name "*(demo).md" -delete`

### Repository Hygiene
- `LICENSE` — MIT
- `.gitignore` — Obsidian workspace state, OS noise (.DS_Store, Thumbs.db, etc.)
- `.github/ISSUE_TEMPLATE/` — bug report, feature request, schema question
- `.github/PULL_REQUEST_TEMPLATE.md`
- `CODE_OF_CONDUCT.md` — Contributor Covenant 2.1
- `.obsidian/` — minimal pre-config registering Dataview + Templater so first open works without manual plugin discovery

### Documentation
- `README.md` — repo landing page with feature overview
- `SETUP.md` — 7-step personalisation walkthrough
- `CONTRIBUTING.md` — what's in/out of scope, file conventions, contribution flow
- `How to use this vault.md` — vault-root orientation page
