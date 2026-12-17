# RITA-BMT — Offline-First Business & Plugin Platform

**Live Web Portal:** https://rita-bmt.vercel.app

RITA-BMT is a multi-variant **Electron + React + TypeScript** desktop and web platform designed for real-world operational environments with intermittent connectivity.

## Key Engineering Highlights
- **Offline-First Local Persistence + Cloud Sync:** Local SQLite (etter-sqlite3) storage paired with automated Supabase cloud synchronization and scheduled jobs (
ode-cron).
- **Extensible Plugin Architecture:** Modular plugin loader (plugins_src/, dist_plugins/) with developer documentation in [docs/plugin-development-guide.md](./docs/plugin-development-guide.md).
- **Analytics, Reporting & Hardware I/O:** Interactive echarts analytics, Gantt task tracking, PDF/Excel/QR/barcode exports, Stripe integration, and ESC/POS thermal receipt printing.
- **Companion Web Portal:** Dedicated React 19 + Vite + Supabase cloud portal (web-portal/).

## Tech Stack
TypeScript · React 18/19 · Electron · Vite · Zustand · SQLite (etter-sqlite3) · Supabase · Express · Recharts · Vitest