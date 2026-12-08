# Zeus

**A workout tracker for lifters who train with double progression and RIR.**
*Application mobile de suivi de musculation (iOS / Android), React Native + Expo.*

## What it does
- **Session flow built for the gym floor**: big touch targets, haptics, a rest timer that lives in a Dynamic Island-style pill, swipe to edit a set.
- **Automatic progression coaching**: after each session the app tells you whether to add weight, add reps, or deload, based on reps hit and RIR (reps in reserve), and flags stagnation over consecutive sessions.
- **Offline-first**: sessions are saved locally (MMKV) and synced to Supabase when signed in.
- **History** of past sessions and personal records.
- **Custom design system** ("Athletic Stealth" dark theme, typography and colour tokens): see [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md).

## Stack
React Native 0.81 (New Architecture) · Expo 54 · Expo Router · TypeScript · NativeWind (Tailwind) · Reanimated 4 · Gesture Handler · @gorhom/bottom-sheet · TanStack Query · Zod · MMKV · Supabase (Auth, Postgres) · EAS Build

## Structure
```
app/(tabs)/        session, history, settings screens (Expo Router)
src/components/    ExerciseCard, ChargeStepper, RIRSelector, DynamicIslandPill, SessionSummary…
src/lib/           progression rules, local + cloud storage, Supabase client
src/context/       rest timer
src/theme/         colour and typography tokens
supabase/          database schema
```

## Run locally
```bash
yarn install
cp .env.example .env   # Supabase URL + anon key
yarn start             # Expo dev server (iOS, Android or web)
```

The first version was a React + Vite PWA; the app has since been migrated to React Native with Expo ([`MIGRATION-LOG.md`](MIGRATION-LOG.md)).

Built by [Baptiste Lacoste](https://www.linkedin.com/in/lacostebaptiste).
