# Obsidian Sync — Note Templates

## Template: Home.md

```markdown
---
tags: [project, {relevant-tags}]
status: {active|completed|paused}
version: "{version if detectable}"
last_updated: {today's date YYYY-MM-DD}
stack: [{key technologies as array}]
---

# {Emoji} {Project Name}

> [!quote] Mission
> {One-paragraph description of what this project does and why it exists. Derive from README, package description, or code analysis.}

---

## 🧭 Navigate This Vault

| Note | What's Inside |
|------|--------------|
| [[🏗️ Architecture]] | System design, data flow, key decisions |
{one row per generated note with [[wikilink]] and short description}

---

## 🎯 What It Does

{Code block or flow diagram showing the main user-facing workflow, derived from actual code paths}

---

## ✅ Implementation Status

> [!success] Completed
> {Bullet list of implemented features — derived from actual code, not guesses}

> [!warning] Planned / In Progress
> {Bullet list of TODOs, open issues, or incomplete features — only if evidence exists}

---

## 📁 Repository Structure

{ASCII tree of the actual project structure, annotated with <- comments explaining key files}

---

## 🔗 Key Files

| File | Role |
|------|------|
{table of the most important files with one-line descriptions}

---

## 📊 Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
{derived from actual dependency files}
```

## Template: Architecture.md

```markdown
---
tags: [architecture, design]
related: ["[[{Home note}]]", "[[⚙️ Backend]]", "[[🎨 Frontend]]"]
---

# 🏗️ Architecture

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## System Diagram

{Mermaid graph TD diagram showing all major components and their connections — derived from actual code analysis. Include subgraphs for logical groupings (Browser, Backend, Database, External APIs).}

---

## {Auth/Data/Request} Flow

{Mermaid sequence diagram for the primary flow — only if the project has a clear request lifecycle}

---

## Key Design Decisions

{For each major architectural choice found in the code, create a subsection:}

### {Decision Title}
{2-3 sentences explaining what was chosen and why, based on code evidence}

---

## Related
{[[wikilinks]] to all related notes}
```

## Template: Backend.md

```markdown
---
tags: [backend, {language}, {framework}]
related: ["[[🏗️ Architecture]]", "[[📡 API Contract]]"]
---

# ⚙️ Backend

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Stack

| Layer | Technology | Version |
|-------|-----------|---------|
{from actual dependencies}

> [!warning] Critical Rules
> {Any critical patterns or conventions found in the code — e.g. "all routes use auth middleware", "all DB calls are async"}

---

## {Auth / Services / Middleware / Routers / Config}

{Sections as appropriate for what actually exists in the backend. Use tables, code blocks, and short descriptions. Document:}
- Entry point and app setup
- Authentication mechanism
- Service layer / business logic
- Database access patterns
- Middleware stack (in order)
- Environment variables table

---

## Related
{[[wikilinks]]}
```

## Template: Frontend.md

```markdown
---
tags: [frontend, {framework}, {language}]
related: ["[[🏗️ Architecture]]", "[[📡 API Contract]]"]
---

# 🎨 Frontend

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Stack

| Layer | Technology | Version |
|-------|-----------|---------|
{from actual dependencies}

---

## Route Map

{Actual routes from the router config, formatted as indented tree}

---

## {Auth Flow / State Management / API Client / Key Components}

{Sections as appropriate. Document:}
- Authentication flow (how tokens are acquired/sent)
- Route structure
- State management (stores/slices/atoms)
- API client pattern (how backend is called)
- Key reusable components

---

## Related
{[[wikilinks]]}
```

## Template: API Contract.md

```markdown
---
tags: [api, contract, endpoints]
related: ["[[⚙️ Backend]]", "[[🎨 Frontend]]"]
---

# 📡 API Contract

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Base URL

{From code or config}

---

{For EACH endpoint found in the actual code:}

## {METHOD} {path}

> [!info] {Brief description}. {Rate limit if applicable.}

**Request:**
{JSON example derived from actual models/schemas}

**Response:**
{JSON example derived from actual response shapes}

---

## Error Responses

| Status | Meaning |
|--------|---------|
{from actual error handlers}

---

## Related
{[[wikilinks]]}
```

## Template: Deployment.md

```markdown
---
tags: [deployment, {docker|k8s|cloud-provider}]
related: ["[[⚙️ Backend]]", "[[🗺️ Roadmap]]"]
---

# 🚀 Deployment

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

{Sections for each deployment method found:}

## Option N — {Method Name}

{Step-by-step commands derived from actual Dockerfiles, scripts, CI configs}

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
{from actual code — .env.example, config files, os.getenv / process.env references}

---

## Related
{[[wikilinks]]}
```

## Template: Roadmap.md

```markdown
---
tags: [roadmap, planning]
related: ["[[{Home note}]]", "[[🏗️ Architecture]]"]
---

# 🗺️ Roadmap

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Current Status

> [!success] What's Shipped
> {Bullet list of completed features}

---

## Planned / TODO

{Derived from: TODO comments in code, GitHub issues, README roadmap sections, incomplete implementations. If nothing found, note "No explicit roadmap found — derive from code maturity."}

---

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|------------|
{Infer from: missing error handling, no tests, no auth, hardcoded secrets, no CI, etc.}

---

## Related
{[[wikilinks]]}
```

## Template: Database.md

```markdown
---
tags: [database, {db-type}, {orm-if-applicable}]
related: ["[[⚙️ Backend]]", "[[🏗️ Architecture]]"]
---

# 🗄️ Database

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Stack

| Layer | Technology | Version |
|-------|-----------|---------|
{from actual dependencies — e.g. PostgreSQL, Prisma, Drizzle, Mongoose}

---

## Schema Overview

{Mermaid erDiagram showing tables/collections and their relationships — derived from actual schema files, migrations, or model definitions}

---

## {Tables / Collections / Models}

{For each major entity found in the code:}

### {Entity Name}

| Column/Field | Type | Constraints |
|-------------|------|-------------|
{from actual schema definitions}

---

## Migrations

| Migration | Description | Date |
|-----------|-------------|------|
{from actual migration files, if they exist}

---

## Access Patterns

{How the codebase queries the database:}
- ORM/query builder used
- Connection pooling setup
- Transaction patterns
- Indexing strategy (if visible)

---

## Related
{[[wikilinks]]}
```

## Template: Auth and Security.md

```markdown
---
tags: [auth, security, {auth-method}]
related: ["[[⚙️ Backend]]", "[[🎨 Frontend]]", "[[📡 API Contract]]"]
---

# 🔐 Auth and Security

> [!note] Parent
> [[{Home note}]] <- Back to overview

---

## Auth Method

| Aspect | Implementation |
|--------|---------------|
| Strategy | {JWT, session-based, OAuth, API key, etc.} |
| Provider | {Custom, NextAuth, Passport, Clerk, Auth0, etc.} |
| Storage | {Cookie, localStorage, httpOnly cookie, etc.} |
{from actual auth code}

---

## Auth Flow

{Mermaid sequence diagram showing the authentication flow — login, token refresh, logout — derived from actual code}

---

## Protected Resources

| Route/Resource | Auth Required | Roles/Scopes |
|---------------|--------------|-------------|
{from actual middleware, guards, or decorators}

---

## Security Measures

{Document only what actually exists in the code:}
- CORS configuration
- Rate limiting
- Input validation / sanitization
- CSRF protection
- Helmet / security headers
- Secret management (env vars, vaults)

> [!warning] Gaps
> {Note any missing security measures — e.g. no rate limiting, no CSRF tokens, hardcoded secrets}

---

## Related
{[[wikilinks]]}
```

## Template: Project Map.canvas

Generate a valid Obsidian Canvas JSON with:
- One **node** per generated note (type: "file", with the vault-relative path)
- The **Home** node centered, larger, color "1"
- Other nodes arranged around it (left/right/top/bottom), each with a distinct color (1-6)
- **Edges** from Home to every other note, with descriptive labels
- Cross-links between related notes (e.g. Backend <-> API Contract, Architecture <-> Backend)
- Optionally 1-2 **text nodes** for tech stack summary and build status
