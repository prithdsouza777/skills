# Workspace — Formats and Examples

## Changelog

```
### 2025-04-09
- Fixed auth redirect loop — src/middleware/auth.ts — session cookie wasn't being set on localhost
- Discovered API rate limit is 100/min — src/services/api.ts — added retry logic with backoff
```

Include file paths. Note patterns/conventions. If corrupted — re-create from what you know.

---

## Coder Memory

**What to capture:** frequently used paths, code style preferences, codebase structure, tricky quirks.

```
### Auth middleware location
All route protection goes through src/middleware/withAuth.ts — wraps getServerSession, not a custom solution

### Naming convention
Components use PascalCase dirs: src/components/UserProfile/index.tsx — barrel exports only
```

---

## Database Memory

**What to capture:** storage preferences, schema conventions, anti-patterns, data flow decisions, indexing patterns.

```
### Image storage
Store image references as storage bucket paths, not full URLs — URLs change when CDN migrates

### Soft deletes everywhere
Every table uses deleted_at timestamp instead of hard deletes — needed for audit trail compliance
```

---

## Todo Suggestions

```
- **[add-rate-limiting]** Add rate limiting to public API endpoints
  Express-rate-limit on /api/auth/* — currently no protection against brute force

- **[fix-empty-state]** Fix dashboard crash when no projects exist
  Dashboard assumes projects array is non-empty — throws on .map() when user is new
```

Think BIG. Balance quick wins with transformative ideas. Specific enough to act on, visionary enough to inspire.
