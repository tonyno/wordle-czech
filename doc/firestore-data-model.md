# Firestore – datový model a toky dat

> Stav k 2026-12-05, větev `refactor/saving_to_server` (= produkce, ověřeno bajtovým porovnáním buildu).
> Firebase projekt `wordle-cz`, domény hadejslova.cz / wordle-cz.web.app.

## TL;DR

- **Zdroj pravdy pro hráče** je `players/{token}`. Všechny hry jednoho hráče jsou v **jednom dokumentu**
  `players/{token}/games/wordle5` jako mapa `games.day{N}` (ne kolekce dokument-na-hru).
- **localStorage** je cache + offline fallback (`actualGameState`, `stats`, `settings`, `playerToken`).
- Do serveru se ukládá **až dokončená hra** (výhra/prohra), ne každý řádek (commit `288f87f`).
- Každé dokončení hry = 4–6 zápisů: `players/.../games/wordle5` (merge), `players/.../stats/wordle5`
  (read-modify-write), `gameResult/day{N}/result/{auto}` (pro statistiky), `allResults/{userId}` (celá historie znovu).
- Globální statistiky počítají **dvě** cron funkce, obě čtou `gameResult`. Klient čte jen `gameStats/wordle` + `gameStats/wordle2`.
  Nová kolekce `dailyStats` se zapisuje, ale **klient ji zatím nečte**.

## Přehled kolekcí

| Kolekce / dokument | Klíč | Tvar | Kdo píše | Kdo čte | Rules |
|---|---|---|---|---|---|
| `word/{YYYY-MM-DD}` | datum (Praha) | `{solution, solutionIndex, locked, alertMessage?}` | ručně/skripty (`data_prepare`), CF `unlockNewWord` nastaví `locked=false` v 15:00 | klient při startu (`useGetWordOfDay`, `getDocFromServer`) | read jen když `!locked` |
| `players/{token}` | 10 znaků A-Z0-9 | `PlayerDoc {token, googleUid, nickname, darkMode, colorBlindMode, bigFont, createdAt, migratedFromUserId}` | `initializePlayer` (create), Settings (merge), link Google | `initializePlayer` při každém startu | get/create/update kdokoli se znalostí tokenu, **list zakázán** |
| `players/{token}/games/wordle5` | gameType | `AllGamesDoc {gameType, lastUpdated, games: {day{N}: GameDoc}}` | konec hry (`saveGame`, merge jedné položky), migrace a sync (`saveAllGames`, **přepis celého dokumentu**), merge tokenů | start aplikace, načtení dnešní hry, Historie, Osobní statistiky | jako výše |
| `players/{token}/stats/wordle5` | gameType | `{guessesDistribution[7], gamesPlayed, lastUpdated}` | konec hry (read → +1 → write, bez transakce), migrace, merge tokenů | start (sync do LS), Osobní statistiky, zadání cizího tokenu | jako výše |
| `googleUidToToken/{uid}` | Firebase Auth UID | `{token}` | `linkGoogleUid` | `initializePlayer` (přihlášený bez tokenu) | get/create/update kdokoli |
| `logs/{token}/entries/{"YYYY-MM-DD HH:MM:SS.mmmm"}` | čas | `{level, message, data, timestamp, url, userAgent}` | `logService` – **při každém startu** (`localStorage report`) + chyby/migrace | nikdo (jen konzole) | jen create |
| `gameResult/day{N}/result/{autoId}` | den + auto ID | `{playContext{solution, solutionIndex}, userUid:"TBD", result:"win"/"loose", guesses[], numberOfGuesses, duration}` | konec hry (legacy, jen v produkci, `LEGACY_WRITES_ENABLED`) | CF `statistics` a `statisticsNew` (každý den celý den) | jen write |
| `gameStats/wordle` | – | jeden dokument: mapa `day0 … day1499 → StatsDay` | CF `statistics` (18:05, dnešek-1 a -8) | Statistiky, Historie, Osobní statistiky (celý dokument!) | get |
| `gameStats/wordle2` | – | mapa `day1500+ → StatsDay` | dtto | dtto | get |
| `dailyStats/wordle5_day{N}` | den | `StatsDay` | CF `statisticsNew` (18:10) | **nikdo zatím** | read |
| `allResults/{userId}` | staré UUID | `{history (celá LS historie), settings, stats, size}` | konec hry (legacy, **přepis celé historie** při každé hře, fire-and-forget) | nikdo v klientu (jen ruční obnova) | get/create/update |
| `migration/{guid}` | GUID | `{data: celý localStorage, createdAt}` | `/migrate_from` | `/migrate_to` | get/create |
| `content/faq` | – | FAQ | ručně | stránka FAQ | read |
| `sharedResult/{userId}`, `savedGames/{uid}` | – | – | **mrtvý kód** (funkce existují, nikdo je nevolá) | – | stále povoleno |

`StatsDay = {dateStr, games, win, loose, guessesDistribution[7], firstGuesses[{word,count}×3], score, solution, solutionIndex}`

`GameDoc = {gameType, solutionIndex, guesses[], isGameWon, isGameLoose, solutionMd5, startTime, endTime}`

## Kdy se co děje

### Start aplikace (`PlayerProvider` → `initializePlayer`, `src/lib/syncService.ts`)
1. Počká na Firebase Auth.
2. **Má `playerToken` v LS** → `getPlayer` (1 read) → přepíše nastavení v LS z Firestore → případně dolinkuje Google UID
   → pokud `tokenMigrationStatus != completed`, zkusí znovu migraci → `syncFirestoreToLocalStorage`:
   načte **celý** games dokument + stats, sloučí s LS (Firestore vyhrává), a pokud měl LS dny navíc,
   **přepíše celý games dokument** sloučenou verzí.
3. **Nemá token, ale je přihlášen Googlem** → `googleUidToToken/{uid}` → převezme existující token.
4. **Nic** → záloha LS do `backup_*`, nový token, `createPlayer`, migrace celé LS historie (`saveAllGames`) a statistik.
5. Paralelně `logLocalStorageReport` → 1 zápis do `logs/` (každý start každého hráče).

### Načtení hry dne (`useWordleGame`)
- `word/{dnešek}` (`getDocFromServer`, bez cache).
- Nejdřív se aplikuje stav z LS, pak `loadTodaysGame` → **znovu načte celý games dokument** a vezme jen `day{N}`.
  Rozehraná (nedokončená) hra na serveru není → zůstává lokální stav.

### Každý potvrzený řádek
- Jen localStorage (`actualGameState`).

### Konec hry (`saveGuess`)
1. LS.
2. `players/{token}/games/wordle5` – `setDoc(..., {games: {dayN: …}}, {merge:true})`.
3. Legacy (jen produkce): `gameResult/dayN/result` (addDoc) + `allResults/{userId}` (celá historie znovu). Neawaitováno, chyby se ztratí.
4. `stats/wordle5`: getDoc → increment → setDoc (bez transakce → dvě záložky mohou započítat hru dvakrát / přepsat se).
5. Chyba v 2. nebo 4. → `saveError` → uživatel vidí hlášku.

### Statistiky / Historie / Osobní statistiky
- `gameStats/wordle` + `gameStats/wordle2` – **celé dokumenty** (všechny dny od 2022).
- `useGameHistory` → znovu celý games dokument; `usePersonalStats` → stats dokument.

### Nastavení
- Změna přepínače → LS + `players/{token}` (merge).
- Google / e-mail přihlášení → `linkGoogleUid`; zadání cizího kódu → `mergeTokens` (aktuální hry se zkopírují do cílového tokenu, konflikt: výhra > prohra, méně pokusů > více), přepnutí tokenu.

### Cloud Functions (`functions/src/index.ts`, us-central1, v1)
| Funkce | Kdy | Co |
|---|---|---|
| `unlockNewWord` | denně 15:00 Praha | `word/{dnešek}.locked = false` |
| `statistics` | denně 18:05 | přečte celé `gameResult/day{N-1}` a `day{N-8}` → zapíše do mapy v `gameStats/wordle(2)` (read-modify-write celého dokumentu) |
| `statisticsNew` | denně 18:10 | totéž → `dailyStats/wordle5_day{N}` |
| `statisticsTest` | HTTPS | jen "Hello" – zbytečně nasazená veřejná funkce |

> Pozor: komentář u `LEGACY_WRITES_ENABLED` tvrdí, že `statisticsNew` čte z `players/` – **není to pravda**, čte `gameResult`.
> Vypnutí legacy zápisů by tedy zastavilo všechny globální statistiky.

## Limity a velikosti (Firestore)

Limity: dokument max **1 MiB**, max **40 000 indexových záznamů** na dokument (každé pole v mapě má automaticky asc+desc index,
pole i `array-contains`), max 1 zápis/s na dokument trvale.

Dnes je den ≈ **1786** (start 14. 1. 2022). Hráč, který hraje od začátku, má max ~1786 her.

| Dokument | Velikost na položku (odhad) | Dnes max | Limit 1 MiB | Riziko indexů |
|---|---|---|---|---|
| `players/{t}/games/wordle5` | ~190 B/hra | ~340 KB | ~5 500 her (~2037) | **bez výjimky by limit 40k padl už kolem ~1 700–2 000 her, tj. teď.** Výjimka je nasazena (viz níže) |
| `allResults/{userId}` | ~150–200 B/hra | ~300 KB | ~5 000 her | **nemá žádnou indexovou výjimku** → u nejvěrnějších hráčů pravděpodobně už/brzy selhává (tiše, fire-and-forget) |
| `gameStats/wordle` | ~350 B/den | uzavřený (1500 dní) | – | výjimka nasazena |
| `gameStats/wordle2` | ~350 B/den | ~290 dní ≈ 100 KB | ~3 000 dní | výjimka nasazena; čte se celý při každé návštěvě statistik |
| `gameResult/day{N}/result` | kolekce | ~4 000 dokumentů/den | – | OK, ale CF čte celý den (4 000 reads/den × 2 funkce × 2 dny) |
| `logs/{token}/entries` | kolekce | roste neomezeně | – | bez TTL – roste navždy |

### Indexové výjimky – nasazeno vs. repozitář
- **Nasazeno** (`firebase firestore:indexes`): `games` → `*` bez indexů, `gameStats` → `*` bez indexů.
  Ověřeno i v konzoli (Indexes → Automatic → Exemptions), collection scope: Ascending/Descending/Arrays vypnuto.
- **V repozitáři** `firestore.indexes.json` = přesný export produkce (sjednoceno 2026-12-06, dřívější verze s 1 647
  výjimkami `gameStats.dayN` a soubor `.step2` odstraněny).
- **Empiricky ověřeno 2026-12-06** (admin SDK, testovací token `ZZTESTIDX01`, poté smazáno):
  - 3 000 her (~730 KB) do `players/*/games/wordle5` → **OK** (výjimka `*` funguje).
  - Stejná data do kolekce bez výjimky → `INVALID_ARGUMENT: too many index entries`.
  - Dokument ve tvaru `allResults` (bez výjimky) se rozbije mezi **1 523 a 1 546 hrami** (test s 6 pokusy/hru;
    reálně mají hráči méně pokusů, práh je tedy o něco výš) → u hráčů hrajících od začátku zápis `allResults` už selhává.

## Doporučené monitorování
- Skript (admin SDK, read-only) – top N hráčů podle velikosti `games/wordle5` a `allResults/*`, velikost `gameStats/wordle2`.
- V `logs/` hledat `Error saving game to Firestore` / `Stats update failed`.
- Přidat do `saveGuess` warning log, když `games` dokument přesáhne např. 600 KB nebo 1 500 her.
