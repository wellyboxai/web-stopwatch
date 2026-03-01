# Web Stopwatch

## What This Is

A clean, minimal web-based stopwatch application. Single page, no backend — pure HTML/CSS/JS. Start, stop, reset, and track lap times. Deployed on Vercel, source on GitHub.

## Core Value

A stopwatch that works instantly in the browser with zero friction — open the page, click start.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Start/stop/reset stopwatch with millisecond precision
- [ ] Lap time recording and display
- [ ] Clean, minimal dark UI with large readable timer display
- [ ] Responsive — works on desktop and mobile
- [ ] Deployed to Vercel, source committed to GitHub

### Out of Scope

- Countdown timer — different use case, keep it focused
- Backend/database — no persistence needed
- User accounts — anonymous, stateless tool
- PWA/offline — keep it simple for v1

## Context

Simple single-page app. No framework needed — vanilla HTML/CSS/JS keeps it fast and dependency-free. Will use the user's existing Vercel and GitHub credentials from `~/.config/credentials.env`.

## Constraints

- **Tech stack**: Vanilla HTML/CSS/JS only — no frameworks, no build step
- **Hosting**: Vercel (static deployment)
- **Source control**: GitHub (user's account)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Vanilla JS, no framework | Simple app, zero dependencies, instant load | — Pending |
| Dark theme | Better for a utility/tool feel | — Pending |
| Static Vercel deploy | No server needed, free tier | — Pending |

---
*Last updated: 2026-03-01 after initialization*
