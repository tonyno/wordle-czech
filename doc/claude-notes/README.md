# Claude – pracovní poznámky

Místo, kam si Claude ukládá poznámky k projektu (audity, rozhodnutí, backlog). Vše česky.

| Soubor | Obsah |
|---|---|
| [2026-12-05-audit-nasazeni-a-merge.md](2026-12-05-audit-nasazeni-a-merge.md) | Ověření, že větev = produkce; bezpečnost merge do `main`; CI |
| [backlog.md](backlog.md) | Nalezené problémy a nápady seřazené podle priority |
| [../firestore-data-model.md](../firestore-data-model.md) | Datový model Firestore, kdy se co čte/zapisuje, limity velikostí |

## Kontext
- Hra běží od 14. 1. 2022, ~4 000 hráčů denně, nasazuje se **ručně** (`firebase deploy --only hosting`), žádné CI/CD.
- Plán: oprášit kód → víc testů → opravit nejčastější problémy z feedbacku → přidávat další hry (`gameType`).
- Feedback od uživatelů: Google Sheet (soukromý, ~1 000 záznamů) – zatím nezpracováno, čeká na přístup.
