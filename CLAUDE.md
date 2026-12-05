# CLAUDE.md

## Project Overview

Czech Wordle ("Hádej slova") — daily 5-letter Czech word game, live since 2022-01-14 at hadejslova.cz
(Firebase project `wordle-cz`), ~4,000 daily players. React SPA + Firebase (Firestore, Auth, Hosting, Functions).
Goal now: modernize, add tests, fix top user-reported issues, then add more games under the same player (`gameType`).

Claude's working notes live in `doc/claude-notes/` (audit results, backlog). Full data model: `doc/firestore-data-model.md`.
Communicate with the user in Czech.

## Tech Stack

- React 17, TypeScript 4.5, MUI v5, Tailwind CSS, ApexCharts
- Firebase JS SDK v9 (modular), react-firebase-hooks
- Create React App (react-scripts 5); Functions: firebase-functions v1, Node 20, us-central1

## Commands

```bash
npm ci             # node_modules are not committed
npm start          # Dev server (non-production: legacy writes to gameResult/allResults are skipped)
npm run build      # NOTE: uses Windows `set` syntax; on macOS sourcemaps are still generated
npm run test:ci    # Jest single run; playerService.test.ts currently fails to load in jsdom
cd functions && npm run build | lint | serve
```

## Deployment (manual only)

- No CI/CD: no GitHub Actions, no webhooks. Merging to `main` deploys nothing.
- Hosting: `npm run build && firebase deploy --only hosting -m "<msg>"`.
- Prefer targeted deploys (`--only hosting`, `--only functions`, `--only firestore:rules`).
  `firestore.indexes.json` = exact export of production (`firebase firestore:indexes`): wildcard `*` exemptions
  for collection groups `games` and `gameStats`. Never drop them — see doc/firestore-data-model.md (index entry limit).
- Firestore rules live in `storage.rules` (firebase.json points Firestore rules at that file).
- Verify what is live: compare `curl -s https://hadejslova.cz/ | grep -o 'static/js/main[^"]*'` with a local build.

## Project Structure

- `src/components/` — UI (grid, keyboard, statistics, modals, settings, migrate, survey remnants)
- `src/lib/` — logic: `syncService.ts` (init/migration/save orchestration), `playerService.ts` (Firestore CRUD),
  `dataAdapter.ts` (word of day, global stats, legacy writes), `localStorage.ts`, `logService.ts`, `hooks/useWordleGame.ts`
- `src/constants/` — `validGuesses.ts` (allowed guesses), `otherConstants.ts` (epoch, CET/CEST)
- `functions/src/` — Cloud Functions; `data_prepare/`, `data_calculate/` — offline scripts (admin SDK keys gitignored)
- Solutions are NOT in the bundle: they come from Firestore `word/{YYYY-MM-DD}`, unlocked daily at 15:00 by a function.

## Key Conventions

- Czech UI, English code; TypeScript strict; ESLint `react-app` (root), Google style (functions)
- Unit tests next to modules (`*.test.ts`)
- State: React state + localStorage (cache) + Firestore (source of truth)
- Sensitive config: `settingsFirebase.example.ts` → `settingsFirebase.ts` (gitignored). The GitHub repo is PUBLIC.

## Data Model (summary — details in doc/firestore-data-model.md)

Player = 10-char token (A-Z0-9) in localStorage `playerToken`; knowing the token = access (rules allow get/create/update, no list).

```
players/{token}                      PlayerDoc (settings, googleUid, migratedFromUserId)
players/{token}/games/wordle5        ONE doc, map games.day{N} -> GameDoc (all games of the player)
players/{token}/stats/wordle5        {guessesDistribution[7], gamesPlayed}
googleUidToToken/{uid}               {token}
logs/{token}/entries/{timestamp}     client logs (written on every app start)
word/{YYYY-MM-DD}                    word of the day
gameResult/day{N}/result/{auto}      one doc per finished game (legacy, but BOTH stats functions read it)
gameStats/wordle | wordle2           one doc each: map day{N} -> StatsDay (split at day 1500); read by the client
dailyStats/wordle5_day{N}            written by statisticsNew, not yet read by the client
allResults/{userId}                  legacy full-history backup, rewritten on every finished game
```

- Only FINISHED games are saved to Firestore; in-progress rows stay in localStorage.
- Game end writes: games (merge one map entry), stats (read-modify-write), gameResult (addDoc), allResults (full rewrite).
- Watch document limits: 1 MiB and 40,000 index entries per doc. `games/wordle5` ≈ 190 B/game; index exemptions are essential.
- `LEGACY_WRITES_ENABLED` must stay `true` until stats functions stop reading `gameResult`.

## Cloud Functions

`unlockNewWord` (15:00 Prague), `statistics` (18:05 → gameStats), `statisticsNew` (18:10 → dailyStats), `statisticsTest` (unused HTTPS).
Stats functions process day N-1 and N-8.
