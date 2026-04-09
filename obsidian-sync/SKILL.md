---
name: obsidian-sync
description: Generates a comprehensive Obsidian vault from a software project codebase with emoji-prefixed notes, mermaid diagrams, canvas maps, and wikilinked navigation. Use when user says "sync to Obsidian", "generate project notes", "create vault", "document this codebase", "make Obsidian notes", mentions Obsidian, or wants structured project documentation. Do NOT use for generic note-taking, journaling, or non-codebase documentation.
license: MIT
compatibility: Requires Obsidian MCP server (mcp-obsidian) with tools obsidian_append_content, obsidian_patch_content, obsidian_list_files_in_dir, obsidian_get_file_contents.
metadata:
  author: prithdsouza777
  version: 1.0.0
  mcp-server: mcp-obsidian
  category: tooling
  tags: [obsidian, documentation, codebase-analysis]
---

# Obsidian Sync

Generates a comprehensive Obsidian vault for a software project by analyzing the current working directory. The user may optionally provide a project name override as an argument. Follow this process exactly.

## Important

If the Obsidian MCP server is not available, inform the user and stop.

## Context

- Current directory: !`pwd`
- Directory tree (3 levels deep): !`find . -maxdepth 3 -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/venv/*' -not -path '*/.venv/*' -not -path '*/__pycache__/*' -not -path '*/dist/*' -not -path '*/build/*' -not -path '*/target/*' -not -path '*/.next/*' -not -path '*/.nuxt/*' -not -path '*/.gradle/*' -not -path '*/.dart_tool/*' | head -120`
- Git remote (if any): !`git remote -v 2>/dev/null | head -2`
- Package files: !`cat package.json 2>/dev/null; cat requirements.txt 2>/dev/null; cat pyproject.toml 2>/dev/null; cat go.mod 2>/dev/null; cat Cargo.toml 2>/dev/null; cat pom.xml 2>/dev/null | head -80`

## Core Principles

- **Read before writing** — read every key file before generating any note. Do NOT guess or hallucinate project details.
- **Accuracy over completeness** — only document what actually exists in the code.
- **Match vault style** — use emoji prefixes, YAML frontmatter, wikilinks, Obsidian callouts, mermaid diagrams, and tables.

## Step 1: Deep Codebase Analysis

Launch 3-4 explorer agents in parallel:

| Agent | Focus | Key Areas |
|-------|-------|-----------|
| Structure and Stack | Languages, frameworks, dependencies | Config files: package.json, requirements.txt, Dockerfile |
| Backend/Core | Entry points, routing, services, models | API endpoints, auth mechanisms, DB connections |
| Frontend/UI | Routes, components, state, API client | Skip if no frontend exists |
| DevOps and Config | CI/CD, deployment, env vars, infra | Security patterns: auth, CORS, rate limiting |

Each agent returns: key findings + 5-10 most important files to read.
After agents complete, read all identified key files. Determine project name from arguments or directory/package name.

## Step 2: Determine Note Set

**Always generate (core set):**

| Note | Emoji | When |
|------|-------|------|
| Home | project-relevant | Always |
| Architecture | 🏗️ | Always |
| Roadmap | 🗺️ | Always |

**Conditionally generate:**

| Note | Emoji | When |
|------|-------|------|
| Backend | ⚙️ | Backend code exists |
| Frontend | 🎨 | Frontend code exists |
| API Contract | 📡 | HTTP/GraphQL/gRPC endpoints exist |
| Auth and Security | 🔐 | Auth system exists |
| Deployment | 🚀 | Docker, CI/CD, or cloud config exists |
| Database | 🗄️ | Schemas, migrations, or DB models exist |
| Project Map | 🗺️ | Always (canvas file) |

Also generate notes for major subsystems (AI/ML pipeline, WebSocket, plugin architecture, etc.).

## Step 3: Generate Notes

**Vault path:**
1. Use `obsidian_list_files_in_dir` to check if `Projects/{Project Name}/` already exists
2. If it exists, ask the user whether to overwrite or skip before continuing
3. If it does not exist, create it by writing the Home note first (this creates the directory)
4. All notes go to `Projects/{Project Name}/`

**Writing order:**
1. Home note first (creates the project directory)
2. Architecture note second (referenced by all other notes)
3. Remaining notes in any order

Use `obsidian_patch_content` for creating new notes (replaces entire content). Use `obsidian_append_content` only when adding to an existing note. Follow the templates in `references/templates.md` exactly.

## Step 4: Verify

1. Use `obsidian_list_files_in_dir` to confirm all files created under the chosen vault path
2. Use `obsidian_get_file_contents` to spot-check Home note
3. Report to user: notes created, total count, and full vault path

## Rules

- NEVER fabricate — omit or mark unknown sections with a warning callout
- Embed mermaid diagrams directly in Architecture note
- Emoji prefixes on all filenames
- All wikilinks must match actual filenames including emoji
- Frontmatter on every note (tags + related arrays)
- Parent backlink callout on every note except Home
- Related footer on every note
- Prefer tables over prose
- Do not create a note for something that does not exist

## Examples

Expected output structure (notes vary based on what exists in the project):
```
{vault path}/{Project Name}/
  🏠 {Project Name}.md          (always)
  🏗️ Architecture.md            (always)
  🗺️ Roadmap.md                 (always)
  ⚙️ Backend.md                  (if backend exists)
  🎨 Frontend.md                 (if frontend exists)
  📡 API Contract.md             (if endpoints exist)
  🔐 Auth and Security.md       (if auth exists)
  🚀 Deployment.md               (if deploy config exists)
  🗄️ Database.md                 (if DB exists)
  🗺️ Project Map.canvas         (always)
```

## Troubleshooting

**MCP server not connected:**
Verify in Settings that the Obsidian MCP server shows "Connected". If not, reconnect and retry.

**MCP call fails with permission error:**
Ensure the Obsidian vault path is accessible and the MCP server has write permissions.

**Notes not appearing in Obsidian:**
Confirm the vault path is correct. Check that the target directory was created using `obsidian_list_files_in_dir`.

**Wikilinks broken between notes:**
Verify all filenames include the emoji prefix. A link to `[[Architecture]]` will fail — it must be `[[🏗️ Architecture]]`.

**MCP call times out or returns empty:**
Some large vaults or slow connections cause timeouts. Break large writes into smaller chunks. If `obsidian_append_content` returns empty, verify the note path exists first with `obsidian_list_files_in_dir`.

**Duplicate notes created on re-run:**
Step 3 checks for this. If it still happens, verify the project name matches exactly (case-sensitive).
