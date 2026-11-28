# Etsy Analyzer (EtsyLens)

Keyword research, listing audits and AI rewrites for Etsy sellers — analyse a listing, get a score, compare competitors, find keywords and rewrite titles/descriptions with AI.

**Live demo:** https://etsy-analyzer-ruddy.vercel.app

## Features

- **Keyword research** (`/keywords`) — find and evaluate keywords for your niche
- **Listing audit** (`/audit`) — score an Etsy listing and see what to improve
- **Listing comparison** (`/compare`) — compare listings side by side
- **AI rewrite** (`/rewrite`) — rewrite listing titles and descriptions with Gemini AI
- **Snapshots** — save analysis snapshots and track changes over time
- **Accounts** — sign up / log in with Supabase Auth, protected by Cloudflare Turnstile

## Tech Stack

- **Framework:** Next.js 16 (App Router) + React 19
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Backend:** Supabase (Auth + database, via `@supabase/ssr`)
- **AI:** Google Gemini
- **Bot protection:** Cloudflare Turnstile

## Getting Started

```bash
git clone https://github.com/saim-builds/Etsy-Analyzer.git
cd Etsy-Analyzer
npm install
```

Create a `.env.local` file with your Supabase project credentials, Gemini API key and Turnstile keys, then run:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run start` | Run the production build |
| `npm run lint` | Lint with ESLint |

## Project Structure

```
app/         Routes: keywords, audit, compare, rewrite, login, signup, account, api
components/  UI components (AuthForm, RewriteTool, PromptBox, Navbar, Footer, ...)
lib/         Etsy API helpers, audit & scoring logic, Gemini integration, Supabase client
```

## Status

Personal project — actively developed. Also presented as **TagLoom** in my portfolio.
