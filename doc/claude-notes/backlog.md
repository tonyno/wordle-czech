# Backlog – nalezené problémy a nápady

Priorita: P1 = může rozbít produkci / ztratit data, P2 = náklady/údržba, P3 = úklid.
Feedback uživatelů zatím nezpracován (viz README).

## P1
- [ ] **Ověřit indexové výjimky** pro `players/*/games/wordle5`. Nasazený je wildcard `games/*`; bez funkční výjimky by
      hráči hrající od začátku (~1 786 her) narazili na limit 40 000 index entries → ukládání her by selhávalo.
      Zkontrolovat konzoli + `logs/` na "Error saving game to Firestore".
- [ ] **Zrušit zápis `allResults/{userId}`** – ověřeno 2026-12-06: nikdo ho nečte (TS ani Python `data_calculate/*`).
      Čtení existovalo 2023-12 → 2026-02 (obnova podle userId v Nastavení), odstraněno v `4f96e21` při přechodu na tokeny.
      Pozor: `LEGACY_WRITES_ENABLED` vypíná i `gameResult` (ze kterého čtou obě CF i Python skripty) → rozdělit na dva flagy.
      Data v kolekci ponechat jako archiv.
- [x] Sjednotit `firestore.indexes.json` s produkcí (2026-12-06).
- [ ] `stats/wordle5` se aktualizuje read-modify-write bez transakce → použít `increment()` nebo transakci, příp. počítat z `games`.

## P2
- [ ] Při startu se celý `games` dokument stahuje 2–3× (sync, dnešní hra, historie) → načíst jednou a sdílet přes context.
- [ ] `gameStats/wordle` (1 500 dní) se stahuje celý při každé návštěvě statistik → přejít na `dailyStats` (už se plní).
- [ ] `logs/` – zápis při každém startu každého hráče, roste navždy → TTL policy nebo logovat jen chyby.
- [ ] Opravit komentář u `LEGACY_WRITES_ENABLED` (`statisticsNew` čte `gameResult`, ne `players`).
- [ ] `googleUidToToken/{uid}` lze přepsat kýmkoli → vázat zápis na `request.auth.uid == uid`.
- [ ] CI: GitHub Action s `npm run test:ci` na PR (zatím bez auto-deploye).

## P3
- [ ] `build` skript – Windows `set` nefunguje na Macu (sourcemapy jdou do produkce) → `cross-env` nebo `GENERATE_SOURCEMAP=false react-scripts build`.
- [ ] `playerService.test.ts` nejde načíst v jsdom → mockovat `settingsFirebase`.
- [ ] Mrtvý kód: `saveSharedResult`, `saveGamesForLoggedUser`, `getAllResultsFromFirebase`, `useGetStatsDocument`, `statisticsTest`.
- [ ] `userUid: "TBD"` v `gameResult`.
- [ ] Smazat staré větve (2022–2023) po potvrzení.
