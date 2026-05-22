# Sprint Zero

**Point it at a product. Answer three questions. Get back a working app.**

Sprint Zero is a Claude Code kit that gives you a full sub-agent product team on your laptop. You bring an idea and a reference URL. Sprint Zero handles the scoping, writes the specs, builds the backend and frontend in parallel, and hands back a running product — all inside one Claude Code session.

---

## What it produces

One run gives you:

- A full spec set in `docs/` — scope, research brief, PRD, decisions, user stories, API contract
- A working backend in `server/` — Express + Supabase API with real auth
- A working frontend in `client/` — React + Vite with Supabase Auth
- Playwright-driven QA covering the auth flow and the core product loop

For an MVP scope, expect 10–20 minutes end-to-end.

---

## Prerequisites

- [Node.js](https://nodejs.org) 18 or later
- [Claude Code](https://claude.ai/code) installed and authenticated
- A free [Supabase](https://supabase.com) account
- Playwright MCP registered in Claude Code (run `claude mcp list` to verify — it must show `playwright`)

---

## Quick start

### 1. Clone the repo

```bash
git clone https://github.com/AimenJaved-TAI/sprint-zero-demo
cd sprint-zero-demo
```

### 2. Create a Supabase project

Go to [supabase.com](https://supabase.com), click **New project**, pick any name and region, and wait for it to provision. Then go to **Authentication → Providers → Email** and confirm it is enabled.

### 3. Set up credentials

```bash
cp .env.example .env
```

Open `.env` and fill in four values from your Supabase project's **Settings** page:

| Where to find it | .env key |
|---|---|
| Settings → API → Project URL | `SUPABASE_URL` |
| Settings → API Keys → Publishable key | `SUPABASE_PUBLISHABLE_KEY` |
| Settings → API Keys → Secret key (click Reveal) | `SUPABASE_SECRET_KEY` |
| Settings → Database → Connection string → URI (Session mode, port 5432) | `DATABASE_URL` |

Use the **API Keys** tab, not the Legacy tab. Sprint Zero expects the new `sb_publishable_` / `sb_secret_` key format.

### 4. Run Sprint Zero

```bash
claude
```

Then inside Claude Code:

```
/sprint-zero https://cortezaproject.org/ https://github.com/cortezaproject/corteza
```

Pass any product URL — a landing page, an open-source tool, a competitor. You can pass two URLs (a marketing site and its GitHub repo) for better results. Sprint Zero will ask you three questions in one message. Answer in a paragraph, no special formatting needed:

1. **What level?** — `clickable`, `MVP`, or `Prod` (see scope levels below)
2. **What's the core loop?** — the one user flow that must work end-to-end
3. **Anything to exclude?** — features you don't want built

Sprint Zero handles everything after that. Watch the terminal.

---

## Example answer

Using [cortezaproject.org](https://cortezaproject.org/) as the reference:

> **Level:** MVP
>
> **Core loop:** User lands on a dashboard showing pipeline stats (active pipeline value, won revenue, win rate, contact count) with progress bar charts. They create contacts (name, email, company, status), create deals linked to contacts (name, value, stage), and move deals across five pipeline stages — Lead → Qualified → Proposal → Closed Won / Closed Lost — on a kanban board.
>
> **Excludes:** Companies as a separate entity, custom fields, activities, email integration, import/export, filters, saved views, search, tasks, calendar, admin UI.

The excludes list matters. Naming what you're cutting is how you keep an MVP to 10–20 minutes.

---

## Scope levels

| Level | What it produces | Good for |
|---|---|---|
| `clickable` | Mock backend, fake data, no auth | Pitching and flow reviews |
| `MVP` | Real Supabase, real auth, one core loop end-to-end | Showing the idea actually works |
| `Prod` | MVP plus error states, validation, loading states | Handing to 5–10 real users |

---

## The agent team

You talk to the main Claude Code session. It orchestrates everything else.

```
You
 └── main session
      ├── tech-lead          reads specs, returns build brief
      ├── backend-engineer   builds Express + Supabase in server/
      ├── frontend-engineer  builds React + Vite in client/
      └── qa-engineer        runs Playwright against the live app
```

Backend and frontend build in parallel against a shared API contract. QA runs after both complete.

---

## The stack

Fixed in v1. One stack is what makes Sprint Zero actually ship.

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Express (Node.js) |
| Database + Auth | Supabase (Postgres + Supabase Auth) |
| Testing | Playwright via Playwright MCP |

---

## After the build

Once QA passes, Sprint Zero:

1. Runs `npm install` in `server/` and `client/`
2. Runs `node seed.js` to create tables and demo data
3. Starts the backend on `http://localhost:3001`
4. Starts the frontend on `http://localhost:5173`
5. Prints the demo login credentials

Open `http://localhost:5173` and log in with the printed credentials.

### Starting manually (if auto-launch was skipped)

```bash
# Terminal 1 — backend
cd server
npm install
node seed.js
node index.js

# Terminal 2 — frontend
cd client
npm install
cp .env.example .env   # fill in VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY
npm run dev
```

---

## Database tables

Sprint Zero tries to create tables automatically via `node seed.js`. If your machine can't reach the Supabase database directly (IPv6-only DNS is a known issue), run this SQL manually in your **Supabase Dashboard → SQL Editor**:

```sql
CREATE TABLE IF NOT EXISTS contacts (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES auth.users(id),
  name       TEXT NOT NULL,
  email      TEXT NOT NULL,
  company    TEXT DEFAULT '',
  status     TEXT NOT NULL DEFAULT 'Lead'
               CHECK (status IN ('Lead', 'Prospect', 'Customer')),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS deals (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES auth.users(id),
  contact_id UUID NOT NULL REFERENCES contacts(id),
  name       TEXT NOT NULL,
  value      NUMERIC DEFAULT 0,
  stage      TEXT NOT NULL DEFAULT 'Lead'
               CHECK (stage IN ('Lead', 'Qualified', 'Proposal', 'Closed Won', 'Closed Lost')),
  close_date DATE,
  notes      TEXT DEFAULT '',
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Then re-run `node seed.js`.

---

## Troubleshooting

**`claude mcp list` does not show `playwright`.**
Install the Playwright MCP server and register it under the name `playwright` before running Sprint Zero. QA cannot run without it.

**The server crashes with "SUPABASE_URL is required".**
`server/.env` is missing. Run `node seed.js` from the `server/` directory — it copies the root `.env` automatically.

**Every API call returns 401.**
New Supabase projects issue ES256 tokens. The auth middleware accepts both ES256 and RS256 via JWKS. If you're getting 401, check that `SUPABASE_URL` in `server/.env` matches your project URL exactly.

**Dashboard shows 0 deals and 0 contacts.**
The `status`, `close_date`, or `notes` columns may be missing. Run the ALTER TABLE block in your Supabase SQL Editor:

```sql
ALTER TABLE contacts ADD COLUMN IF NOT EXISTS status TEXT NOT NULL DEFAULT 'Lead'
  CHECK (status IN ('Lead', 'Prospect', 'Customer'));
ALTER TABLE deals ADD COLUMN IF NOT EXISTS close_date DATE;
ALTER TABLE deals ADD COLUMN IF NOT EXISTS notes TEXT DEFAULT '';
```

**`node seed.js` fails with "relation does not exist".**
Tables haven't been created. Run the CREATE TABLE SQL above first, then re-run `node seed.js`.

---

## Repo layout

```
sprint-zero/
├── .claude/
│   ├── commands/        slash commands that drive the spec pipeline
│   └── agents/          sub-agent definitions (tech-lead, backend, frontend, qa)
├── docs/                generated specs — created at runtime, not committed
├── server/              Express + Supabase build — created at runtime, not committed
├── client/              React + Vite build — created at runtime, not committed
├── .env.example         copy to .env and fill in
├── CLAUDE.md            briefing document for Claude Code
└── README.md
```

`docs/`, `server/`, and `client/` are gitignored. They are generated fresh each time `/sprint-zero` runs.

---


