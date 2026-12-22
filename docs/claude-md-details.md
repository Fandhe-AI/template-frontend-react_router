# CLAUDE.md から移した詳細

`CLAUDE.md` から原文のまま移した節。

## Backend (Supabase — optional)

- Default backend is Supabase (Vercel × Supabase environment)
- `supabase/` directory contains local dev config and migrations
- `apps/web/src/lib/supabase/` provides server/client utilities
- Supabase can be removed — see README.md "Supabase を使わない場合" section

## Environment Variables

- `.env.example` files define required env vars with local defaults
- `make setup-env` auto-detects all `.env.example` and generates `.env` (skips if `.env` is newer, backs up if older)
- Hardcoded values (URLs, timeouts) are centralized in `src/consts/env.ts` per app
