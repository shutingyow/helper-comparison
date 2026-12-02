# Helper Comparison

Manage and rank domestic helper applications from [HelperPlace](https://www.helperplace.com) for Singapore hiring.

## Features

- **SSO sign-in** — Clerk authentication with per-user data isolation
- **HelperPlace credentials** — Encrypted storage in Settings (email, password, applicants URL)
- **Daily scrape** — Playwright logs into your HelperPlace employer account and pulls applicant profiles
- **Parse & filter** — Extracts skills, experience, reference letters, start dates; applies your hard filters
- **Rank** — Configurable scoring for baby care, child care, housework, cooking, and more
- **Dashboard** — Inbox, daily summary, excluded list, candidate detail, preferences
- **WhatsApp** — Click-to-chat links with message templates (you send manually)

<img width="1080" height="779" alt="Screenshot 2026-12-02 at 2 19 46 PM" src="https://github.com/user-attachments/assets/571c5447-dfa7-4707-8f79-99f8d0ca5f94" />
<img width="1076" height="775" alt="Screenshot 2026-12-02 at 2 20 25 PM" src="https://github.com/user-attachments/assets/4a7f0ebf-3674-4241-91be-942ad200d0f6" />
<img width="33" height="30" alt="Screenshot 2026-12-02 at 2 20 30 PM" src="https://github.com/user-attachments/assets/080ab308-dd33-47c9-a3a6-d9d3c22a64b5" />
<img width="1078" height="773" alt="Screenshot 2026-12-02 at 2 20 38 PM" src="https://github.com/user-attachments/assets/855416b0-18ce-4496-9d53-1e2ec303e390" />

## Setup

### 1. Install dependencies

```bash
npm install
cd scraper && npm install && cd ..
```

### 2. Clerk (SSO)

1. Create a free app at [clerk.com](https://clerk.com)
2. In Clerk Dashboard → **Configure** → enable the sign-in methods you want (Google, email, etc.)
3. Copy **API Keys** into `.env.local`:
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
   - `CLERK_SECRET_KEY`
4. In Clerk Dashboard → **JWT Templates** → **New template** → choose **Convex**
5. Copy the template **Issuer** URL into:
   - `.env.local` as `CLERK_JWT_ISSUER_DOMAIN`
   - Convex Dashboard → Settings → Environment Variables as `CLERK_JWT_ISSUER_DOMAIN`
6. In Vercel project settings, add the same Clerk keys plus `CLERK_JWT_ISSUER_DOMAIN`

### 3. Convex

```bash
npx convex dev
```

Copy the deployment URL into `.env.local`:

```
NEXT_PUBLIC_CONVEX_URL=https://your-deployment.convex.cloud
```

Set these in the **Convex dashboard** (Settings → Environment Variables):

| Variable | Purpose |
|----------|---------|
| `INGEST_SECRET` | Scraper → API authentication |
| `CLERK_JWT_ISSUER_DOMAIN` | Validate Clerk JWTs |
| `CREDENTIALS_ENCRYPTION_KEY` | AES-256-GCM for HelperPlace passwords (`openssl rand -hex 32`) |
| `SCRAPE_USER_ID` | (Optional) Single-user dev fallback for `npm run scrape` only |

### 4. Environment variables

Copy `.env.example` to `.env.local` and fill in:

| Variable | Where |
|----------|--------|
| `NEXT_PUBLIC_CONVEX_URL` | Vercel + local |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Vercel + local |
| `CLERK_SECRET_KEY` | Vercel + local |
| `CLERK_JWT_ISSUER_DOMAIN` | Vercel, Convex, local |
| `INGEST_SECRET` | Vercel, Convex, GitHub Actions, local |
| `CREDENTIALS_ENCRYPTION_KEY` | Vercel, Convex |
| `INGEST_URL` | GitHub Actions — `https://your-app.vercel.app/api/ingest` |

HelperPlace credentials are entered in the app under **HelperPlace** (Settings), not in env vars.

### 5. Run locally

```bash
npm run dev
```

Visit http://localhost:3000 — you will be redirected to `/sign-in`.

### 6. Save HelperPlace credentials

1. Sign in via Clerk
2. Open **HelperPlace** in the sidebar (`/settings`)
3. Enter your HelperPlace employer email, password, and applicants page URL
4. Save — daily scraping is enabled automatically (8am SGT) for all users with saved credentials

Passwords are encrypted with `CREDENTIALS_ENCRYPTION_KEY` before storage. They are never returned to the browser after save.

### 7. Run scraper manually

```bash
cd scraper
cp ../.env.example .env   # set INGEST_SECRET, INGEST_URL
npm run scrape -- --dry-run   # saves JSON to scraper/output/
npm run scrape                # single user via SCRAPE_USER_ID or HELPERPLACE_* env
npm run scrape -- --all-users # all users with scrape enabled (like GitHub Actions)
npm run scrape -- --user-id=<convex-user-id>  # explicit user
```

For local dev, set optional `SCRAPE_USER_ID` to scrape one account, or use `--all-users` to match production. Legacy `HELPERPLACE_EMAIL` / `HELPERPLACE_PASSWORD` env vars still work without the dashboard.

### 8. Deploy to Vercel

```bash
npx vercel
```

Add all env vars from step 4 in Vercel project settings, then redeploy.

### 9. Daily GitHub Actions cron

Add repository secrets: `INGEST_URL`, `INGEST_SECRET` (one-time setup).

Workflow runs daily at 8am SGT (`.github/workflows/daily-scrape.yml`). It discovers every user with saved credentials and scrape enabled, then runs the scraper for each — no per-user GitHub secrets or `SCRAPE_USER_ID` needed.

## Phase 2 (planned)

- Per-user scheduled scraping via Convex cron (replaces GitHub Actions)
- **Scrape now** button in the dashboard
- Per-user ingest API keys

## Hard filters (defaults)

- Reference letter from past employer
- Can start by October 2026
- Finished contract or present in Singapore
- Speaks English

Adjust on the **Preferences** page.

## Project structure

```
app/           Next.js dashboard + API routes
convex/        Database, ranking, auth, encrypted credentials
scraper/       Playwright daily scraper
components/    UI components
```
