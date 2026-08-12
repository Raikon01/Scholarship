# 3-Day Sprint: School Competition Website
### Compressed Claude Code certification — Level 1

This replaces the 8-week project with something you can genuinely finish in a weekend. It still touches every topic on your list — context, models, CLAUDE.md, skills, subagents, hooks, MCP, automation — but each one gets exercised once instead of five times.

**Realistic budget:** 6–8 focused hours per day, three days. If you only have 3–4 hours a day, this is a 5-day sprint, not a failure.

**What you skip vs. the full program:** plugins, agent teams, the Agent SDK pipeline, and repetition. Those are Level 2 — the 8-week doc still stands as the follow-on.

---

## The build: exact scope

**Project:** Al Noor Inter-School Science & Innovation Challenge 2026

### Pages (5)

| Page | Contents |
|---|---|
| Home | Hero, countdown to deadline, 3 category cards, 4-step timeline, CTA to register |
| Categories & Rules | 3 categories (Robotics, Sustainability, Applied Physics), eligibility, judging criteria |
| Schedule | Two-day agenda, filterable by day |
| Register | The form — this is the only genuinely dynamic page |
| FAQ & Contact | Accordion + contact block |

### Data (2 tables, that's all)

```
Registration: id, schoolName, coordinatorName, email, phone, category,
              teamSize, notes, status(pending|verified|rejected),
              createdAt, updatedAt

Announcement: id, title, body, publishedAt   ← exists only so you can
                                                generate it with a skill
```

### Admin (one page)

`/admin` behind a single shared password from an env var. Lists registrations, filter by status, toggle status, export CSV. That is the entire admin.

### Explicitly out of scope — do not let scope creep back in

Payments. Real user accounts. File uploads. Email sending. Judging and scoring. Multi-language. A CMS. Image optimisation beyond `next/image` defaults.

Every one of these is a half-day minimum and none of them teach you anything new about Claude Code.

### Stack

- **Next.js (App Router) + TypeScript** — port the ThemeForest markup into it
- **Prisma + Postgres on Neon** (free tier, ~5 minutes to provision, works on Vercel; local SQLite will bite you at deploy time)
- **Zod** for validation, **Playwright** for one E2E test
- **Vercel** to deploy

If your ERP is .NET or Java, swap the stack — the day plan below is unchanged.

### Template

Buy an **HTML** template (not WordPress) from ThemeForest under Site Templates → Education or → Events/Conference. Bootstrap 5 or Tailwind, under ~15 vendor JS plugins, includes home / schedule / gallery / form / contact, source SCSS included, Regular License.

**Don't let template shopping eat Day 1.** Give yourself 45 minutes. If nothing convinces you, start on any free Bootstrap education template and swap it in later — the port is a two-hour job with Claude either way.

---

## Day 1 — Static site
### Topics: context, plan mode, permission modes, model routing, CLAUDE.md

**Hour 0–0.5 · Setup**

Install the Claude Code VS Code extension, sign in with your subscription, and confirm `claude` also runs in VS Code's integrated terminal. You need both — the terminal is where MCP setup and headless runs happen on Day 3.

```bash
npx create-next-app@latest school-comp --typescript --app --tailwind
cd school-comp && git init && git add -A && git commit -m "baseline"
mkdir -p docs .claude/skills .claude/agents .claude/hooks
```

Commit before Claude touches anything. You will `git diff` constantly.

**Hour 0.5–1 · Inventory the template.** Copy the template into `public/vendor/`, then in **plan mode**:

> Read only the file tree and the main HTML file. Produce `docs/template-inventory.md`: every page, every vendor JS/CSS dependency and what it does, the CSS framework and version, which files are hand-written vs vendor. Sample the vendor bundles — don't read them in full. Change nothing.

Why this first: Claude Code works from a bounded context window. A 3,000-line vendor bundle read in full is context you don't get back. Deliberate, narrow reads are the whole skill.

**Hour 1–1.5 · Write CLAUDE.md** (template below). Do this *before* building, not after.

**Hour 1.5–7 · Port the five pages.**

Work one page per session. After each page: commit, then `/clear`. A single six-hour conversation covering five pages produces worse output than five one-hour conversations — long context degrades attention.

Use plan mode for the first page (it establishes the porting pattern) and `acceptEdits` for the rest.

**Model routing to practise today:**

| Task | Model | Why |
|---|---|---|
| Porting a page, building the countdown, schedule filtering | `sonnet` | Default. Handles this comfortably |
| Bulk class renames, copy changes, alt-text pass | `haiku` | Mechanical work, no judgement needed |
| "The vendor carousel breaks under React hydration" | `opusplan` | Opus reasons about the root cause, Sonnet writes the fix |

Switch with `/model <alias>` — context carries over, only the next message's model changes. Before escalating to Opus, try two cheaper things first: a better-specified prompt, then higher effort on the same model. Most failures are underspecification, not capability.

### ✅ Gate A — end of Day 1

Start a **fresh session**. Say only: *"Port the gallery page from the template."*

If it lands in the right directory, uses your component patterns, keeps the template's classes, and strips the jQuery correctly — your CLAUDE.md is working. If not, every mistake is a missing line in CLAUDE.md. Fix the file, `/clear`, retry. Don't proceed to Day 2 until this passes.

---

## Day 2 — Data, admin, and your first skill
### Topics: skills, subagents, cold-start generation

**Hour 0–2 · Registration end to end.** Neon project, `DATABASE_URL`, Prisma schema, migration, Zod schema, `POST /api/registrations`, form wired to the template's registration markup, success and error states.

**Hour 2–3.5 · Admin page.** Password check from env var in middleware, list + status filter + status toggle + CSV export.

**Hour 3.5–5 · Write the `new-module` skill.**

You've now built one CRUD module by hand. That's the prerequisite — you can't encode a workflow you've never done. Write it up as a skill (below).

A skill is a folder with a `SKILL.md`. Claude reads every skill's *name and description* at session start, and pulls the body into context only when the task matches — which is why skills scale where a giant CLAUDE.md doesn't. The description field is doing all the work: write it in the words you'd actually type.

**Hour 5–6 · Use the skill cold.** Fresh session: *"Add an Announcements module."* Supply only the field list. It should produce schema → repository → validation → API → admin page → test, in your conventions, with no other instruction.

**Hour 6–7 · One subagent.** Write `schema-guardian` (below). Give it read-only tools — a reviewer with `Write` access will "helpfully" fix things and you lose the review. Run it against your two migrations.

### ✅ Gate B — end of Day 2

The Announcements module was generated cold, first attempt, from one sentence plus a field list — and `schema-guardian` found at least one real issue you then fixed.

**This is the gate that matters for your ERP goal.** `new-module` isn't a website tool; it's a module generator parameterised by your conventions. Point it at your company's stack and change the templates and it generates ERP modules. Everything else in the 8-week program exists to make this thing safe, shareable, and unattended.

---

## Day 3 — Guardrails, automation, ship
### Topics: hooks, MCP, headless mode, CI

**Hour 0–1.5 · Hooks.**

Skills and CLAUDE.md are instructions — the model reads them and generally complies. Hooks are shell commands wired to lifecycle events that run whether the model wants them to or not.

> **Skill** = what you want the agent to know how to do.
> **Subagent** = what you want the agent to delegate.
> **Hook** = what you want to happen no matter what the agent does.

Write four (config below): format-on-edit, block dangerous bash, protect `public/vendor/**`, and a `Stop` gate that refuses to let the turn end with failing tests.

Note the exit codes — they're the control surface. Exit 0 succeeds. **Exit 2 blocks**, and stderr gets fed back to Claude as the error message: `PreToolUse` blocks the tool call, and a `Stop` hook exiting 2 forces Claude to keep working. Matchers are regex and case-sensitive: `Bash` matches, `bash` does not. That catches nearly everyone once.

Hooks run with your permissions. Read any hook before you install it, including the ones below.

**Hour 1.5–3 · Playwright via MCP.** Add the Playwright MCP server from the CLI (`claude mcp add ...` — server config is a terminal job even if you use the extension day-to-day). Then have Claude drive the registration form in a real browser and write one E2E test from what it observes.

Security habit worth forming now: MCP tool results are untrusted input. Read-only credentials by default, never point one at production with write access.

**Hour 3–4.5 · Headless automation.** The CLI takes `-p` and reads stdin, so it composes with everything:

```bash
git diff origin/main | claude -p "Review this diff against .claude/skills/review-pr/SKILL.md.
Output markdown. Print BLOCKER: at the start of any line that must be fixed."
```

Wrap that in a GitHub Action that comments on every PR and fails the check on a BLOCKER.

**Hour 4.5–6 · Deploy + document.** Vercel, env vars, smoke test on the real URL. Then write `docs/lab-notebook.md`: what broke, and what config change stopped it breaking again. That file is what you show your company.

### ✅ Gate C — end of Day 3

Demonstrate live, in a transcript you keep:

1. Claude attempting a blocked command and being stopped, block reason visible
2. Claude trying to end a turn with a failing test and being forced to continue
3. A PR opened, reviewed automatically by the CI action

Guardrails you can *demonstrate blocking* are the compliance story that gets agentic development approved for an ERP. "We told it not to" is not a control.

---

## Copy-paste starters

### `CLAUDE.md` (repo root)

```markdown
# Al Noor Competition Site

## Commands
- `npm run dev` — dev server on :3000
- `npx prisma migrate dev` — migrations. NEVER run with a production DATABASE_URL
- `npm test` — Vitest. Must pass before any commit.

## Architecture
- Next.js App Router. Server Components by default; add "use client" only for
  state or browser APIs, and say why in a one-line comment.
- DB access only through `src/lib/repositories/`. Components never import Prisma.
- Every mutation goes through a service function with a Zod-validated input.
- Template assets in `public/vendor/` are THIRD-PARTY AND READ-ONLY. Never edit
  or reformat them. Port markup out; don't modify in place.

## Porting rules
- Keep the template's utility classes and section structure — the design is
  bought, not redesigned.
- Replace jQuery plugins with React equivalents. If no clean equivalent exists,
  stop and ask before adding a dependency.

## Domain vocabulary
- "Registration" = one school signing up for one category. There is no separate
  team or entry entity in this build.
- "Coordinator" = the teacher who registers. Not "user", not "admin".

## Conventions
- Every module: schema → repository → validation → service → route → admin page → test.
- All models get: id, createdAt, updatedAt. Soft-delete with deletedAt where it
  makes sense; filter it in every read.
- Dates stored UTC, displayed Asia/Dubai.

## Non-negotiables
- Never edit files in `prisma/migrations/` that are already applied.
- Never commit `.env*`.
- Never add a dependency without asking.
```

**The maintenance rule:** every correction you have to make twice is a missing line in this file. That habit is what makes CLAUDE.md compound instead of rot.

### `.claude/skills/new-module/SKILL.md`

```markdown
---
name: new-module
description: Scaffold a complete CRUD module — Prisma model, repository, Zod
  validation, service, API routes, admin page, and tests — following project
  conventions. Use when the user asks to add a new entity, table, or module.
---

# Creating a new module

## Confirm before starting
- Entity name, singular and plural
- Fields with types and required/optional
- Who can read / create / update / delete
- Does it appear in the public site, the admin, or both?

## Steps
1. Read `prisma/schema.prisma` first and match its existing naming style.
2. Add the model with id, createdAt, updatedAt.
3. Generate the migration but DO NOT apply it — print the command for the user.
4. Repository in `src/lib/repositories/<entity>.ts`.
5. Zod schema in `src/lib/validation/<entity>.ts`.
6. Service in `src/lib/services/<entity>.ts`. Auth check on every mutation.
7. Route handlers under `src/app/api/<plural>/`.
8. Admin page reusing the existing table and form components.
9. Tests: one happy path and one auth-denied case per mutation.
10. Run `npm test`. Report failures honestly; do not weaken assertions to pass.

## Rules
- Never invent a field the user didn't specify. Ask.
- Never apply a migration.
- If the entity already exists, stop and say so.
```

### `.claude/agents/schema-guardian.md`

```markdown
---
name: schema-guardian
description: Reviews database schema and migration changes for safety and
  convention compliance. Use PROACTIVELY before any migration is applied.
model: opus
tools: Read, Grep, Glob
---

You review schema changes. You have read-only tools — never edit, only report.

Check for:
1. Missing createdAt / updatedAt
2. Missing indexes on foreign keys and on any column used in a WHERE clause
3. Destructive operations: column drops, type narrowing, NOT NULL added to an
   existing column with no default
4. Naming inconsistent with existing models
5. Any money field stored as a float (must be integer minor units)

Output a numbered list, each item marked BLOCKER / WARNING / NIT, then a
one-line verdict.
```

### `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "npx prettier --write \"$CLAUDE_FILE_PATHS\" 2>/dev/null || true" }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": ".claude/hooks/block-dangerous.sh" }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": ".claude/hooks/protect-vendor.sh" }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "git log --oneline -10 && git status --short" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": ".claude/hooks/tests-must-pass.sh" }
        ]
      }
    ]
  }
}
```

### `.claude/hooks/block-dangerous.sh`

```bash
#!/usr/bin/env bash
CMD=$(cat | python3 -c "import sys,json; print(json.load(sys.stdin).get('tool_input',{}).get('command',''))")
for PATTERN in "rm -rf" "migrate deploy" "DROP TABLE" "DROP DATABASE" ".env.production"; do
  if [[ "$CMD" == *"$PATTERN"$'' ]] || [[ "$CMD" == *"$PATTERN"* ]]; then
    echo "BLOCKED: command contains '$PATTERN'. Run it yourself if you're sure." >&2
    exit 2
  fi
done
exit 0
```

`chmod +x` all three hook scripts. `protect-vendor.sh` and `tests-must-pass.sh` follow the same shape: read the JSON from stdin, decide, `exit 2` with a reason on stderr to block.

---

## Scoring

| Gate | | /3 |
|---|---|---|
| A | Cold page port from CLAUDE.md alone | |
| B | Cold module generation from the skill + a real schema-guardian finding | |
| C | Three guardrails demonstrated live | |
| | **Total** | **/9** |

**Level 1 certified at ≥7/9, with Gate B at 3.** Score 3 only where a *fresh* session, given one sentence, got it right first time. If it only works when you're steering, you've typed faster — you haven't automated anything.

---

## What to do next

Once Level 1 is passed, the 8-week program's remaining modules are the ones that turn this into something your ERP team uses: agent teams (and when they're *not* worth the ~5× token cost), packaging your skills and hooks as an installable plugin, and the Agent SDK pipeline that takes a spec file in and opens a pull request out with nobody at the keyboard.

But do those against your company's actual stack, not this website. The website has already done its job by then.
