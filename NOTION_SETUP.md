# Notion Integration Setup (Optional)

This vault can integrate with Notion via the official `@notionhq/notion-mcp-server` MCP
server. Once configured, Claude Code can **read** your Notion databases before brainstorming
(so it avoids duplicating existing content or work) and **push** new tasks, projects, and
content pipeline cards back to Notion after a planning session.

This integration is entirely optional — the vault works without it.

---

## Step 1 — Create a Notion integration

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Click **+ New integration**
3. Give it a name (e.g. "LLM-Wiki") and select your workspace
4. Click **Submit** → copy the **Internal Integration Token** (starts with `secret_` or `ntn_`)

---

## Step 2 — Share your databases with the integration

In Notion, open each database you want Claude Code to access and click
**Share → Invite** → select your integration. Recommended starting point:

- **Tasks** — actionable to-dos
- **Projects** — active initiatives
- **Areas** — ongoing responsibilities
- **Content Pipeline** — editorial calendar

The integration can only see databases you explicitly share with it.

---

## Step 3 — Copy your database IDs

Open each database in Notion. The database ID is the 32-character string in the URL:

```
https://www.notion.so/<workspace>/<DATABASE_ID>?v=...
```

---

## Step 4 — Create `.mcp.json` with your token

Copy the example file, then open `.mcp.json` at the vault root and replace `<NOTION_TOKEN>` with your token:

```bash
cp .mcp.json.example .mcp.json
```

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer secret_YOUR_TOKEN_HERE\", \"Notion-Version\": \"2022-06-28\"}"
      }
    }
  }
}
```

> `.mcp.json` is listed in `.gitignore` and the repo only ships `.mcp.json.example`, so your token stays out of git. Never paste a real token into `.mcp.json.example`. If you cloned a version before 1.2.0, `.mcp.json` was tracked: follow the upgrade note under 1.2.0 in `CHANGELOG.md`, and rotate the token if it was ever pushed.

---

## Step 5 — Add your database IDs to `CLAUDE.md`

Open `CLAUDE.md` and fill in the Notion database IDs in the External Integrations section.
Database IDs are not secrets — they're safe to commit.

---

## Verify it works

Restart Claude Code in the vault and run:

```
add a test task called "Notion MCP test" to Notion
```

Claude should create the task in your Tasks database with an `Obsidian Link` field pointing
back to the vault.

---

## Adapting to your own database structure

This vault is designed around a PARA-adjacent setup (Tasks, Projects, Areas, Content
Pipeline). If your Notion workspace uses different database names or structures, update
the database IDs and field names in `CLAUDE.md` accordingly. The Workflow 7 procedure
in `CLAUDE.md` is the authoritative spec for how Claude interacts with Notion — edit it
to match your setup.

---

## Troubleshooting

Most "Claude can't see my database" problems come from four things.

**1. Connections are per database and are not inherited.** Sharing a parent page with the integration grants nothing to the databases beneath it. Connect each database itself (open it as a full page → `•••` → *Connections*). A database inside an unshared page still works once it's connected directly.

**2. An empty search proves nothing.** The integration only sees what's connected to it, and search silently returns nothing for the rest, so an unconnected database looks exactly like one that doesn't exist. Before concluding something is missing, check its connection or paste the page link to Claude.

**3. Several IDs look plausible; only one is the database.**
- A page that *contains* a database (a wrapper page) has its own ID.
- The database block on that page has another. Using it returns an error like *"does not contain any data sources accessible by this API bot"*.
- The ID you want is the database's own. Open the database as a full page and copy the 32-character string from the URL. The `?v=` part is a *view*, not the database. You can also read it off a relation property that points at that database from another database.

**4. Two error signatures mean different things.**
- *"does not contain any data sources accessible…"*: the object is visible but its rows aren't (usually only the page is connected, or you used the block ID).
- A plain **404**: not visible at all (not connected, or a wrong ID).

Access can also go backwards: removing a page-level connection while adding database-level ones can turn pages that used to work into 404s. After changing connections, re-test a page you know.
