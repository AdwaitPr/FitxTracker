# FitxTracker

A web app for logging workouts, body weight and daily recovery, with a responsive dashboard that uses a dark theme by default. Built with Next.js, React, TypeScript, Tailwind CSS and Prisma on PostgreSQL. An Android shell is built with Capacitor.

## Features

- **Workouts**: create sessions with exercises and sets. Each set records reps, weight (kg), rest time, a completed flag, variation, tempo, added weight and RPE (1–10). Includes workout history and a detail page per workout.
- **Exercise library**: exercises with a muscle group and equipment. Seeded by muscle group from `prisma/seed.ts`.
- **Body weight log**: weight entries by date. Changing the weight on the profile also writes a body weight entry.
- **Daily recovery**: one entry per user per day with sleep hours, sleep quality (Poor, Fair, Good, Excellent), gut status (Good, Bloated, Uncomfortable), stress level (1–10) and notes.
- **Progress**: a progress page and API built from the logged data.
- **Accounts**: register and sign in with email and password. Passwords are hashed with bcrypt (cost 12). Sessions use NextAuth v4 with a credentials provider and JWT.
- **Dashboard UI**: responsive layout using Tailwind breakpoints. Dark theme by default, with a light option in the top bar.
- **CogniType (typing module)**: an in-app typing test that records keystroke timing, corrections and attention events (window blur, tab hidden, idle over 2.5 s). Pasting is blocked. Each session gets computed metrics, and analytics compare them with per-user baselines. Capture happens only inside the typing canvas on the CogniType pages.

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- Prisma 6 with PostgreSQL
- NextAuth 4 (credentials, JWT) and bcryptjs
- Capacitor 8: the Android project is in `android/`. `capacitor.config.ts` sets `server.url` to the hosted web app, so the Android app loads that deployment.

## Data model

| Model | Holds |
| --- | --- |
| `User` | Name, unique email, hashed password, profile (height, weight, age, gender, fitness goal) |
| `Workout` | Name, date, duration (minutes), notes. Has many `WorkoutExercise`. |
| `Exercise` | Unique name, muscle group, equipment |
| `WorkoutExercise` | An exercise inside a workout, with order and notes. Has many `Set`. |
| `Set` | Order, reps, weight (kg), rest time (s), completed, variation, tempo, added weight, RPE |
| `BodyWeightLog` | Date, weight, notes |
| `DailyRecovery` | Sleep hours and quality, gut status, stress level, notes. Unique per user and date. |
| `TextPassage`, `TypingSession`, `KeystrokeEvent`, `AttentionEvent`, `SessionMetrics`, `UserBaseline` | CogniType typing data |

## Setup

```bash
npm ci
```

Create a `.env` file (the repo has no `.env.example`):

```bash
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/fitxtracker"
NEXTAUTH_SECRET="a-long-random-string"
NEXTAUTH_URL="http://localhost:3000"
```

Then:

```bash
npx prisma migrate deploy   # applies prisma/migrations
npm run seed                # seeds the exercise library
npm run dev                 # http://localhost:3000
```

`prisma/seed-passages.ts` holds a separate passage seed. It is not in the npm scripts.

| Script | What it does |
| --- | --- |
| `npm run dev` | Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serves the production build |
| `npm run lint` | ESLint |
| `npm run seed` | Runs `prisma/seed.ts` |

Pages: `/login`, `/register`, `/dashboard`, `/exercises`, `/workouts/new`, `/workouts/history`, `/workouts/[id]`, `/progress`, `/recovery`, `/profile`, `/cognitype` (with `/sessions`, `/sessions/[id]` and `/analytics`).

API: `/api/register`, `/api/auth/[...nextauth]`, `/api/exercises`, `/api/workouts`, `/api/workouts/[id]`, `/api/recovery`, `/api/profile`, `/api/progress`, `/api/cognitype/...`.

## Checks

- `npm ci` and `npm run build` pass on Node 22 with placeholder environment values. `prisma validate` passes.
- The repo has no automated test suite (there is no `test` script).
- `capacitor.config.ts` sets `cleartext: true`. Review that before a release.
