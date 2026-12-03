# Project memory

## Product intent & audience

- Personal wellness/self-growth app ("Novie") with features: daily check-ins, goals, journal entries, reflections, habit tracking, cycle tracking, memory garden, AI companion, photo albums.
- Single-user oriented; confirmed one real auth user (laportapascale19@gmail.com) plus legacy pre-auth data under an all-zeros UUID.

## Brand personality & voice

- Warm, reflective, growth-oriented tone implied by feature naming (garden metaphors: garden_events, garden_preferences, growth).

## Visual design & UX direction

- React SPA structure: 14 components, 7 screens, 2 context providers, 6 library/service files.
- Custom branding assets (logos); legacy prototype origin (Build Novie V7.html / app.js).
- Feature-rich screens including AI chat (edge function + AI settings/conversations tables) and interactive garden visual (artwork table).

## Decisions, constraints & rationale

- Stack: Vite + React, Supabase backend, AI edge function (`novie-ai`, deployed, JWT verification on).
- Supabase project confirmed as `yzhifiompogntfeuyzhl`; credentials resolved at runtime from hosted integration (no `.env`, no hardcoded keys).
- Database is live production data; a read-only preservation audit was completed with no changes made.
- Verified DB state: 6 migrations all applied (matching repo files, no drift); 20 public tables, all with RLS enabled; per-verb user-isolation policies (`auth.uid() = user_id`); no DB functions, triggers, or views; zero storage buckets (images stored as base64 text columns in artwork/album_photos).
- Known gaps (verified): DELETE policies missing on 9 tables; no profile auto-creation trigger on signup; no RPCs/triggers server-side.
- Data split: legacy all-zeros UUID rows (~52, unreachable via RLS) vs. real user's rows; merge decision pending on migrating vs. dropping legacy data.
- Upcoming effort: combining this project with "Nowie-Combined" (merge target); needs identified — storage buckets + policies, profile-creation trigger, DELETE policies, any shared/couple cross-user visibility policies, legacy data handling.

## Open questions & assumptions

- How to handle legacy all-zeros-UUID data during the Novie-Combined merge (migrate to real user vs. drop) — undecided.
- Whether the combined app expects Storage-based image handling or will keep base64-in-table approach.
- Whether cross-user sharing features (connections, shared albums) should be functional in the combined app; current RLS gives no cross-user visibility.