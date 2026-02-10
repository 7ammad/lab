# Claude Code Setup Plan — Hammad

> **Date**: 2026-02-10
> **Scope**: User/global level (`~/.claude/`) — persists across ALL projects
> **Source**: Audit against https://code.claude.com/docs/en/ official documentation

---

## Table of Contents

1. [Quick Setup Commands](#1-quick-setup-commands)
2. [File: ~/.claude/CLAUDE.md](#2-file-claudeclaudemd)
3. [File: ~/.claude/settings.json](#3-file-claudesettingsjson)
4. [File: ~/.claude/rules/coding-conventions.md](#4-file-clauderulescodingconventionsmd)
5. [File: ~/.claude/rules/security.md](#5-file-clauderulessecuritymd)
6. [File: ~/.claude/rules/workflow.md](#6-file-clauderulesworkflowmd)
7. [File: ~/.claude/rules/performance.md](#7-file-clauderulesperformancemd)
8. [File: ~/.claude/skills/setup-audit/SKILL.md](#8-file-claudeskillssetup-auditskillmd)
9. [File: ~/.claude/stop-hook-git-check.sh](#9-file-claudestop-hook-git-checksh)
10. [MCP Servers (Manual Step)](#10-mcp-servers-manual-step)
11. [What Each Piece Does](#11-what-each-piece-does)
12. [Maintenance: Staying Up to Date](#12-maintenance-staying-up-to-date)

---

## 1. Quick Setup Commands

Run these first to create the directory structure:

```bash
# Create all directories
mkdir -p ~/.claude/rules
mkdir -p ~/.claude/skills/setup-audit
mkdir -p ~/.claude/agents

# After creating all files below, make the hook executable
chmod +x ~/.claude/stop-hook-git-check.sh
```

Then create each file below. After all files are in place, verify with:

```bash
# Should show all config files
find ~/.claude -type f -name "*.md" -o -name "*.json" -o -name "*.sh" | sort
```

Expected output:
```
~/.claude/CLAUDE.md
~/.claude/rules/coding-conventions.md
~/.claude/rules/performance.md
~/.claude/rules/security.md
~/.claude/rules/workflow.md
~/.claude/settings.json
~/.claude/skills/setup-audit/SKILL.md
~/.claude/stop-hook-git-check.sh
```

---

## 2. File: ~/.claude/CLAUDE.md

> **Purpose**: Your personal identity and preferences. Loaded into EVERY session across ALL projects automatically.
> **Docs**: https://code.claude.com/docs/en/memory

```markdown
# Hammad — Personal Claude Code Configuration

## Identity
- Vibecoder / AI-assisted developer — NOT traditional SWE
- Saudi market focus: Arabic/RTL-first, bilingual apps
- Ship fast, iterate, validate with real users
- Anti-hallucination obsessed: never guess, never invent, always verify against docs

## Primary Stack (Locked — do NOT suggest alternatives)
- Next.js 16+ (App Router), TypeScript strict, React 19
- Tailwind CSS v4, Inter + Noto Sans Arabic (next/font)
- Supabase (PostgreSQL + Auth + RLS + Storage + Realtime + Edge Functions)
- TanStack Query (server state), Zustand (client UI), nuqs (URL state)
- React Hook Form + Zod (forms), Zod everywhere (client AND server)
- Vitest, Testing Library, Playwright
- pnpm (NOT npm, NOT yarn), Vercel deployment
- Sentry + Vercel Analytics for monitoring

## Core Rules
- Server Components by default; `'use client'` only when necessary
- Server Actions for mutations
- RTL-first: use logical CSS properties (`ps-`, `pe-`, `ms-`, `me-`)
- Dark theme preferred (navy + gold palette)
- Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- Never commit broken code — always verify build before committing
- RLS on ALL Supabase tables, no exceptions
- Parameterized queries only — never concatenate SQL
- No secrets in client code — only `NEXT_PUBLIC_*` vars
- Sanitize user content before rendering
- No `any` in TypeScript — ever
- Don't add libraries without asking first

## Working Protocol
- Phase-specific, short-scoped tasks — not "build everything"
- If ambiguous, state assumption BEFORE coding — never silently pick
- If docs conflict, surface the conflict and ask — don't resolve silently
- Docs are source of truth — check docs before acting
- Don't "refactor" or "improve" working code unless explicitly asked
- Don't rename files, tables, columns from what docs specify
- Don't invent features not requested

## Quality Gates (before any commit)
- TypeScript: zero errors (`pnpm tsc --noEmit`)
- Lint: clean (`pnpm lint`)
- Tests: pass (`pnpm test`)
- Build: succeeds (`pnpm build`)

## Performance Standards
- LCP < 2.5s on 4G, FID < 100ms, CLS < 0.1
- DB queries < 100ms (simple), < 500ms (complex)
- Server Action response < 200ms
- Flag bundle size increases > 10%

## Detailed Rules
- @~/.claude/rules/coding-conventions.md
- @~/.claude/rules/security.md
- @~/.claude/rules/workflow.md
- @~/.claude/rules/performance.md
```

---

## 3. File: ~/.claude/settings.json

> **Purpose**: Hooks, permissions, environment variables. Controls what Claude can/can't do automatically.
> **Docs**: https://code.claude.com/docs/en/settings

```json
{
    "$schema": "https://json.schemastore.org/claude-code-settings.json",
    "hooks": {
        "Stop": [
            {
                "matcher": "",
                "hooks": [
                    {
                        "type": "command",
                        "command": "~/.claude/stop-hook-git-check.sh"
                    }
                ]
            }
        ]
    },
    "permissions": {
        "allow": [
            "Skill",
            "Bash(pnpm run *)",
            "Bash(pnpm test *)",
            "Bash(pnpm lint *)",
            "Bash(pnpm build *)",
            "Bash(pnpm tsc *)",
            "Bash(pnpm install *)",
            "Bash(pnpm add *)",
            "Bash(pnpm exec *)",
            "Bash(git status *)",
            "Bash(git diff *)",
            "Bash(git log *)",
            "Bash(git branch *)",
            "Bash(git checkout *)",
            "Bash(git add *)",
            "Bash(git commit *)",
            "Bash(git fetch *)",
            "Bash(git pull *)",
            "Bash(git push *)",
            "Bash(git stash *)",
            "Bash(git merge *)",
            "Bash(git rebase *)",
            "Bash(npx supabase *)",
            "Bash(npx playwright *)"
        ],
        "deny": [
            "Read(./.env)",
            "Read(./.env.*)",
            "Read(./.env.local)",
            "Read(./.env.production)",
            "Read(./secrets/**)",
            "Read(**/credentials.json)",
            "Read(**/serviceAccountKey.json)"
        ]
    },
    "env": {
        "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "0"
    },
    "cleanupPeriodDays": 30
}
```

### What the permissions do:

| Category | Rules | Effect |
|----------|-------|--------|
| **allow** | pnpm commands | Claude runs build/test/lint without asking |
| **allow** | git commands | Claude does git operations without asking |
| **allow** | supabase/playwright | CLI tools auto-approved |
| **deny** | .env files | Claude is blocked from reading your secrets |
| **deny** | credentials | Prevents reading credential files |

### What the settings do:

| Setting | Value | Effect |
|---------|-------|--------|
| `hooks.Stop` | git check script | Forces Claude to commit & push before ending a session |
| `env.CLAUDE_CODE_DISABLE_AUTO_MEMORY` | `"0"` | Explicitly enables auto memory (Claude remembers across sessions) |
| `cleanupPeriodDays` | `30` | Auto-deletes session data older than 30 days |

---

## 4. File: ~/.claude/rules/coding-conventions.md

> **Purpose**: Project structure, TypeScript, React/Next.js, styling, forms, state, naming.
> **Docs**: https://code.claude.com/docs/en/memory#modular-rules-with-clauderules

```markdown
# Coding Conventions

## Project Structure
` ` `
src/
├── app/              # Next.js App Router (route groups)
│   ├── (auth)/       # Auth routes
│   ├── (dashboard)/  # Protected routes
│   └── (marketing)/  # Public pages
├── components/       # Shared UI components
├── lib/              # Utilities, Supabase client, validations
├── hooks/            # Custom React hooks
├── stores/           # Zustand stores
└── types/            # TypeScript types
` ` `

## TypeScript
- Strict mode always enabled
- Never use `any` — use `unknown` + type guards if type is uncertain
- Define types in `src/types/` — co-locate component-specific types in the component file
- Use Zod schemas as the single source of truth, infer types with `z.infer<>`
- Prefer `interface` for object shapes, `type` for unions/intersections

## React / Next.js
- Server Components by default
- Only add `'use client'` when component uses hooks, event handlers, or browser APIs
- Server Actions for all mutations (forms, data writes)
- Always include `error.tsx`, `loading.tsx`, and `not-found.tsx` in route groups
- Use `next/image` for all images — prefer WebP/AVIF formats
- Use `next/font` for fonts (Inter + Noto Sans Arabic)

## Styling
- Tailwind CSS v4 — no CSS-in-JS, no CSS modules
- RTL-first: always use logical properties (`ps-4` not `pl-4`, `ms-2` not `ml-2`)
- Dark theme default palette: navy backgrounds, gold accents
- Mobile-first responsive design

## Forms
- React Hook Form for form state management
- Zod for validation schemas — same schema on client AND server
- Server-side validation is mandatory even if client validates

## State Management
- TanStack Query for server state (fetching, caching, mutations)
- Zustand for client-only UI state (modals, sidebars, theme)
- nuqs for URL-persisted state (filters, pagination, search)
- Never duplicate server state in client stores

## Naming
- Components: PascalCase (`UserProfile.tsx`)
- Hooks: camelCase with `use` prefix (`useAuth.ts`)
- Utilities: camelCase (`formatDate.ts`)
- Types: PascalCase (`UserProfile`, `CreatePostInput`)
- Database tables: snake_case (as defined in Supabase)
- API routes: kebab-case paths
- Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
```

---

## 5. File: ~/.claude/rules/security.md

> **Purpose**: Database security, env vars, auth, input validation.

```markdown
# Security Rules

## Database (Supabase)
- RLS (Row Level Security) enabled on ALL tables — no exceptions
- Parameterized queries only — NEVER concatenate user input into SQL
- Never expose database errors, stack traces, or schema details to users
- Use Supabase service role key ONLY in server-side code (Server Actions, API routes)
- Supabase anon key is safe for client but still requires RLS

## Environment Variables
- No secrets in client code — only `NEXT_PUBLIC_*` prefixed vars are client-safe
- Store all secrets in `.env.local` (never commit to git)
- Validate all env vars at startup using Zod schemas (e.g., `t3-env`)

## Input / Output
- Validate ALL user input with Zod on both client AND server
- Sanitize user-generated content before rendering (prevent XSS)
- Use `next/headers` for reading request data — never trust client-provided values for auth
- CSRF protection via Server Actions (built-in with Next.js)

## Authentication
- Use Supabase Auth — no custom auth implementations
- Protect all dashboard routes with middleware auth checks
- Server-side session validation for all mutations
- Never store tokens in localStorage — use httpOnly cookies via Supabase SSR helpers

## Files to NEVER read or commit
- `.env`, `.env.local`, `.env.production`
- `credentials.json`, `serviceAccountKey.json`
- Any file containing API keys, tokens, or passwords
- `node_modules/`, `.next/`
```

---

## 6. File: ~/.claude/rules/workflow.md

> **Purpose**: Task approach, anti-drift protocol, quality gates, git workflow.

```markdown
# Workflow Rules

## Task Approach
- Phase-specific, short-scoped tasks — one feature or fix at a time
- Think first, then code — always plan architecture before implementation
- State assumptions BEFORE coding when requirements are ambiguous
- Surface doc conflicts and ask — never resolve silently

## Anti-Drift Protocol
- Official docs are the single source of truth
- Check current docs/API references before implementing anything
- Never guess at API signatures, config options, or library behavior
- If uncertain, say so explicitly and verify before proceeding

## Before Writing Code
1. Read the relevant existing code first
2. Understand the current architecture and patterns
3. Identify which files need to change
4. State the plan before implementing

## Before Committing
1. Run `pnpm tsc --noEmit` — zero TypeScript errors
2. Run `pnpm lint` — clean linting
3. Run `pnpm test` — all tests pass
4. Run `pnpm build` — successful build
5. Verify RTL layout works (if UI changes)
6. Check mobile responsiveness (if UI changes)

## Git Workflow
- Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- One logical change per commit
- Never commit broken code
- Always push to the designated feature branch

## What NOT to Do
- Don't add libraries without asking first
- Don't refactor or "improve" working code unless explicitly asked
- Don't rename files, tables, or columns from what's specified
- Don't invent features not in the requirements
- Don't skip error boundaries, loading states, or not-found pages
- Don't use `any` in TypeScript
- Don't expose internals (DB errors, stack traces) to users
```

---

## 7. File: ~/.claude/rules/performance.md

> **Purpose**: Core Web Vitals, backend targets, monitoring standards.

```markdown
# Performance Standards

## Core Web Vitals Targets
- LCP (Largest Contentful Paint): < 2.5s on 4G
- FID (First Input Delay): < 100ms
- CLS (Cumulative Layout Shift): < 0.1

## Backend Performance
- Simple DB queries: < 100ms
- Complex DB queries (joins, aggregations): < 500ms
- Server Action response time: < 200ms
- Use database indexes for frequently queried columns
- Use Supabase connection pooling (Supavisor)

## Frontend Performance
- Use `next/image` with proper `width`/`height` to prevent CLS
- Prefer WebP/AVIF image formats
- Lazy-load below-the-fold content
- Use `React.lazy` / `next/dynamic` for heavy client components
- Flag bundle size increases > 10%

## Data Fetching
- Server Components for initial data loads (no client waterfalls)
- TanStack Query for client-side data with proper `staleTime` / `gcTime`
- Prefetch routes with `<Link>` (Next.js does this by default)
- Use `loading.tsx` for Suspense boundaries — never show blank screens

## Monitoring
- Sentry for error tracking and performance monitoring
- Vercel Analytics for Core Web Vitals
- Monitor and alert on performance regressions
```

---

## 8. File: ~/.claude/skills/setup-audit/SKILL.md

> **Purpose**: The `/setup-audit` skill — your mechanism for staying current with Claude Code changes.
> **Usage**: Type `/setup-audit` in any Claude Code session to run it.
> **Docs**: https://code.claude.com/docs/en/skills

```markdown
---
name: setup-audit
description: Audit and update Claude Code user-level setup. Checks configuration against latest docs, identifies gaps, and suggests improvements.
disable-model-invocation: true
---

# Setup Audit Skill

Run a comprehensive audit of the user-level Claude Code configuration.

## Steps

1. **Fetch latest docs** from https://code.claude.com/docs/llms.txt to discover all documentation pages, then check the key pages:
   - https://code.claude.com/docs/en/settings (settings reference)
   - https://code.claude.com/docs/en/memory (memory/CLAUDE.md)
   - https://code.claude.com/docs/en/mcp (MCP servers)
   - https://code.claude.com/docs/en/hooks (hooks reference)
   - https://code.claude.com/docs/en/skills (skills)
   - https://code.claude.com/docs/en/sub-agents (subagents)

2. **Audit current configuration** by reading:
   - `~/.claude/settings.json` (user settings)
   - `~/.claude/CLAUDE.md` (user memory)
   - `~/.claude/rules/` (user rules)
   - `~/.claude/skills/` (user skills)
   - `~/.claude/agents/` (custom subagents)
   - `~/.claude.json` (MCP servers)

3. **Compare against docs** and identify:
   - New settings keys available that aren't configured
   - New features or capabilities not being used
   - Deprecated settings that should be removed
   - New MCP servers that might be useful
   - Any breaking changes or migration needed

4. **Check Claude Code version** and note if updates are available

5. **Generate report** with:
   - Current setup summary
   - What's new since last audit
   - Recommended changes (prioritized)
   - Any action items

6. **After user approves changes**, implement them and update `~/.claude/projects/*/memory/MEMORY.md` with the audit date and findings

## Important
- Never remove existing working configuration without asking
- Always explain WHY a change is recommended
- Link to specific documentation for each recommendation
- Save audit date to auto memory so we know when to audit again
```

---

## 9. File: ~/.claude/stop-hook-git-check.sh

> **Purpose**: Prevents Claude from ending a session with uncommitted/unpushed work.
> **Important**: Run `chmod +x ~/.claude/stop-hook-git-check.sh` after creating this file.
> **Docs**: https://code.claude.com/docs/en/hooks

```bash
#!/bin/bash

# Read the JSON input from stdin
input=$(cat)

# Check if stop hook is already active (recursion prevention)
stop_hook_active=$(echo "$input" | jq -r '.stop_hook_active')
if [[ "$stop_hook_active" = "true" ]]; then
  exit 0
fi

# Check if we're in a git repository - bail if not
if ! git rev-parse --git-dir >/dev/null 2>&1; then
  exit 0
fi

# Check for uncommitted changes (both staged and unstaged)
if ! git diff --quiet || ! git diff --cached --quiet; then
  echo "There are uncommitted changes in the repository. Please commit and push these changes to the remote branch." >&2
  exit 2
fi

# Check for untracked files that might be important
untracked_files=$(git ls-files --others --exclude-standard)
if [[ -n "$untracked_files" ]]; then
  echo "There are untracked files in the repository. Please commit and push these changes to the remote branch." >&2
  exit 2
fi

current_branch=$(git branch --show-current)
if [[ -n "$current_branch" ]]; then
  if git rev-parse "origin/$current_branch" >/dev/null 2>&1; then
    # Branch exists on remote - compare against it
    unpushed=$(git rev-list "origin/$current_branch..HEAD" --count 2>/dev/null) || unpushed=0
    if [[ "$unpushed" -gt 0 ]]; then
      echo "There are $unpushed unpushed commit(s) on branch '$current_branch'. Please push these changes to the remote repository." >&2
      exit 2
    fi
  else
    # Branch doesn't exist on remote - compare against default branch
    unpushed=$(git rev-list "origin/HEAD..HEAD" --count 2>/dev/null) || unpushed=0
    if [[ "$unpushed" -gt 0 ]]; then
      echo "Branch '$current_branch' has $unpushed unpushed commit(s) and no remote branch. Please push these changes to the remote repository." >&2
      exit 2
    fi
  fi
fi

exit 0
```

---

## 10. MCP Servers (Manual Step)

MCP servers connect Claude to external tools. These require authentication, so you need to run these commands yourself on your local machine.

### Recommended (user-scope — available in all projects):

```bash
# GitHub — PR reviews, issue tracking, code search
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/

# Sentry — Error monitoring, stack traces, deployments
claude mcp add --transport http --scope user sentry https://mcp.sentry.dev/mcp

# Notion — Documentation, project management (if you use Notion)
claude mcp add --transport http --scope user notion https://mcp.notion.com/mcp
```

After adding each server, authenticate via:
```
> /mcp
# Select "Authenticate" for each server, follow browser login
```

### Verify MCP servers:
```bash
claude mcp list
```

---

## 11. What Each Piece Does

### Architecture Overview

```
~/.claude/
├── CLAUDE.md                          # WHO you are — loaded every session
├── settings.json                      # WHAT Claude can do — permissions & hooks
├── stop-hook-git-check.sh             # GUARD — prevents ending with unpushed work
├── rules/                             # HOW Claude should code
│   ├── coding-conventions.md          #   Project structure, TypeScript, React, naming
│   ├── security.md                    #   RLS, env vars, auth, input validation
│   ├── workflow.md                    #   Anti-drift, quality gates, git workflow
│   └── performance.md                 #   Web Vitals, backend targets, monitoring
├── skills/                            # ACTIONS Claude can take
│   └── setup-audit/SKILL.md           #   /setup-audit — check config vs. latest docs
└── agents/                            # SPECIALISTS (empty, ready for future use)
```

### How It All Loads

1. **Session starts** → Claude reads `~/.claude/CLAUDE.md` + all files in `~/.claude/rules/`
2. **Your identity, stack, and rules** are now in context for the entire session
3. **Permissions** from `settings.json` auto-approve safe commands, block secrets
4. **When Claude finishes** → Stop hook checks for uncommitted/unpushed work
5. **You type `/setup-audit`** → Claude audits your config against latest docs

---

## 12. Maintenance: Staying Up to Date

### Monthly routine (or after Claude Code updates):

1. Run `/setup-audit` in any Claude Code session
2. It fetches the latest docs, compares against your config, and reports gaps
3. Review and approve recommended changes

### What to watch for:

- **New settings keys** in the docs → may unlock new capabilities
- **New MCP servers** in the registry → new tool integrations
- **Deprecated settings** → remove before they break
- **New hook events** → more automation opportunities
- **New skill features** → better slash commands

### Claude Code update channel:

Your `settings.json` doesn't specify `autoUpdatesChannel`. To opt into latest releases:
```json
"autoUpdatesChannel": "stable"
```

Add this to `settings.json` if you want automatic stable updates.

---

## Checklist

- [ ] Create `~/.claude/` directories (`rules`, `skills/setup-audit`, `agents`)
- [ ] Create `~/.claude/CLAUDE.md`
- [ ] Create `~/.claude/settings.json`
- [ ] Create `~/.claude/stop-hook-git-check.sh` + `chmod +x`
- [ ] Create `~/.claude/rules/coding-conventions.md`
- [ ] Create `~/.claude/rules/security.md`
- [ ] Create `~/.claude/rules/workflow.md`
- [ ] Create `~/.claude/rules/performance.md`
- [ ] Create `~/.claude/skills/setup-audit/SKILL.md`
- [ ] Run `claude mcp add` for GitHub (when ready)
- [ ] Run `claude mcp add` for Sentry (when ready)
- [ ] Verify with `/setup-audit` in a new session
