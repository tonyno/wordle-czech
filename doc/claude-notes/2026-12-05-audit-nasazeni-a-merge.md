# Audit 2026-12-05: je `refactor/saving_to_server` v produkci a dá se mergnout do `main`?

## 1. Hosting = HEAD větve – OVĚŘENO
- Produkce (hadejslova.cz i wordle-cz.web.app) servíruje `static/js/main.e0283502.js`.
- Čistý build z commitu `8e17d26` (po `npm ci`, s lokálním `settingsFirebase.ts`) dal **bajtově identický** soubor
  (sha256 `86d042b4…73c3`, `cmp` bez rozdílu).
- Release ve Firebase konzoli `57e5c9` "remove survey" 25. 3. 2026 7:37 odpovídá commitu `8e17d26 removing survey` z 25. 3.
- Jak to kdykoli zopakovat:
  ```bash
  curl -s https://hadejslova.cz/ | grep -o 'static/js/main[^"]*'          # jméno nasazeného bundle
  BUILD_PATH=/tmp/b npx react-scripts build && ls /tmp/b/static/js/main.*   # stejné jméno = stejný obsah (CRA hash)
  curl -s https://hadejslova.cz/static/js/main.XXXX.js | cmp - /tmp/b/static/js/main.XXXX.js
  ```

## 2. Ostatní části Firebase
- **Functions**: nasazené `statistics`, `statisticsNew`, `statisticsTest`, `unlockNewWord`. `statisticsNew` existuje jen ve větvi
  (commit `fcc0484`), na `main` ne → funkce byly nasazeny z této větve. Shoda.
- **Firestore indexy**: nasazené = `firestore.indexes.json.step2` (wildcard výjimky), **ne** commitnutý `firestore.indexes.json`. Nesoulad → 2026-12-06 opraveno, repo = export produkce.
- **Firestore rules** (`storage.rules`, ano – firebase.json ukazuje rules Firestore na soubor jménem storage.rules):
  **OVĚŘENO** (text z konzole 2026-12-05): stejná sada pravidel jako `storage.rules` ve větvi, liší se jen pořadí bloků
  (`migration`, `logs`/`dailyStats`) – na pořadí ve Firestore rules nezáleží. Na `main` pravidla pro `players/` chybí.
- Indexové výjimky jsou v konzoli v záložce Indexes → **Automatic** (záložka Manual = složené indexy, žádné nemáme).

## 3. Větve
- `main` (= `origin/main`) má 2 commity mimo větev: `5a99ce9 migrate_to and migrate_from`, `1740fb3 fix in migrate from component` (4. 3. 2026).
  Jde o **starší verzi téže funkce**, která je ve větvi v novější podobě (`4ed7e73`, `a039484`, `bed1bf7`). `1740fb3` je patch-identický s commitem ve větvi.
- Zkušební merge (`git merge-tree`) → konflikty v `src/App.tsx`, `src/components/migrate/MigrateTo.tsx`, `storage.rules`.
  Ve všech případech je správná verze z větve (tj. ta v produkci).
- `feature/login` je celá obsažena. Všechny ostatní větve jsou z let 2022–2023 (`dev` "friends WIP", `penize-pro-ukrajinu…`, …) – opuštěné.
- Žádné otevřené PR.

## 4. CI/CD
- Žádný `.github/workflows` lokálně ani na GitHubu (`actions/workflows: 0`), žádné webhooky. Merge do `main` nic nenasadí.
- `deploy_*.bat` jsou gitignorované ruční skripty.

## 5. Doporučený postup merge (výsledný `main` = přesně produkce)
```bash
git checkout refactor/saving_to_server
git merge -s ours main -m "Merge main (superseded migrate commits) – keep production tree"
git diff 8e17d26 --stat        # musí být prázdné
git push
# PR refactor/saving_to_server -> main (fast-forward / merge bez konfliktů), nebo:
git checkout main && git merge --ff-only refactor/saving_to_server && git push
```

## 6. Drobnosti objevené cestou
- `npm run build` používá Windows syntaxi `set "GENERATE_SOURCEMAP=false"` → na Macu se ignoruje, do produkce jdou `.map` soubory.
- `playerService.test.ts` padá při načtení (`INTERNAL ASSERTION FAILED: Expected a class definition` – Firebase v jsdom). Ostatních 59 testů prochází.
- Repozitář na GitHubu je **veřejný**. `settingsFirebase.ts` byl v letech 2022 commitnut (jde o veřejný web config – OK). Admin SDK klíče v `data_calculate/` jsou gitignorované a nikdy nebyly commitnuty.
- `firestore.indexes.json.step2` → 2026-12-06 smazán, obsah je nyní přímo ve `firestore.indexes.json`.
