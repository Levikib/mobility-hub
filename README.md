# Mobility Hub

Fleet, chauffeur and booking operations for **Executive Mobility Hub**: a demo system for executive and government transport in Kenya.

Live demo: https://mobility-hub-nu.vercel.app

> **Pitch demo.** Data is indicative (KES rates, NTSA/PSV/TSV compliance, LPO/eTIMS flow). Records you add stay in the browser session and reset on reload; there is no database.

## Modules

Dashboard, Bookings & Jobs, Availability calendar, Fleet, Chauffeurs, Compliance, Driver Portal

## Tech stack

Next.js 14 (App Router), React 18, TypeScript

## Getting started

```bash
npm install
npm run dev
```

Seed data lives in `lib/data.ts` and the in-session store in `lib/store.tsx`.
