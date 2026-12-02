# Project memory

## Product intent & audience

- Personal wellness/self-growth app ("Novie") with features: daily check-ins, goals, journal entries, reflections, habit tracking, cycle tracking, memory garden, AI companion, photo albums.
- Single-user oriented (small data footprint: 1 profile, personal records).

## Brand personality & voice

- Warm, reflective, growth-oriented tone implied by feature naming (garden metaphors: garden_events, garden_preferences, growth).

## Visual design & UX direction

- React SPA structure: 14 components, 7 screens, 2 context providers, 6 library/service files.
- App has custom branding assets (logos) and a legacy prototype origin (Build Novie V7.html / app.js).
- Feature-rich screens including AI chat (edge function + AI settings/conversations tables) and interactive garden visual (artwork table).

## Decisions, constraints & rationale

- Stack: Vite + React, Supabase backend (6 migrations, 18 tables, RLS enabled on all tables), AI edge function.
- Database connection is provided by the hosted integration, not by files in the repo: no `.env` exists, no hardcoded Supabase URL/key, credentials resolved at runtime from environment settings.
- Migration history is fully applied; treat database state as live production data — read-only caution applies by default.
- Legacy prototype files (HTML build, zips, logos) are intentionally retained alongside the Vite app.

## Open questions & assumptions

- Cannot verify from project files which Supabase project the connection points to; user asked whether it references `yzhifiompogntfeuyzhl` — unresolved.
- No visible shell-level Supabase env variables; environment config likely managed at hosting/integration layer.
- Assumed single-tenant usage based on row counts; multi-user behavior unconfirmed.