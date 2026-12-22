# Glossario italiano

Il canone italiano vive in questo repository, organizzato in **4 livelli** allineati ai controlli della CI (`CorpusValidator`). Prima di registrare o cercare un termine, rispetta questa gerarchia:

## 1. Glossari viventi del corpus (`corpus/flat/`) — Fonte primaria verificata dalla CI

Questi fogli del corpus sono letti direttamente dalla CI (`lp-consistency-*` e `lp-terminology-drift-*`) come fonte canonica: **non duplicarne le voci nei file di `glossary/`**.

| Dominio | Foglio `corpus/flat/` | Regole CI / uso |
| --- | --- | --- |
| Oggetti | `Item.json` (`.9`, `.0`, `.2`, `.8`) | `lp-consistency-items`, `lp-terminology-drift-items` |
| Creature e nemici | `BNpcName.json` (`.0`, `.2`) | `lp-consistency-bnpcname`, `lp-terminology-drift-bnpcname` |
| PNG e titoli | `ENpcResident.json` (`.0`, `.2`, `.8`) | `lp-consistency-enpcname` |
| Toponimi | `PlaceName.json` (`.0`, `.2`, `.8`) | `lp-terminology-drift-placenames` (+ `placename-aliases.json`) |
| FATE | `Fate.json` (`.0`) | `lp-terminology-drift-fates` (macro `<sheet(Fate,id,0)>` tra `«...»`) |
| Titoli quest e diario | `Quest.json`, `CompleteJournal.json` | `lp-consistency-quests`, `lp-terminology-drift-questtitles` |
| Classi, job e sigle | `ClassJob.json`, `ClassJobCategory.json` | `lp-consistency-class-job-categories`, `lp-terminology-drift-classjobs` |
| Azioni e stati | `Action.json`, `CraftAction.json`, `Status.json` | `lp-consistency-actionnamecollisions`, `lp-consistency-actionstatusnames` |
| Comandi con slash | `TextCommand.json` | Riferimento unico per `/comando` nei testi rivolti al giocatore |

## 2. Glossari sincronizzati con `corpus-en` (letti dalla CI/sync)

Ogni file dichiara `source` verso i cataloghi condivisi in sola lettura (`../ffxiv-corpus-en/glossary/`), che forniscono chiavi `en` e attestazioni ufficiali `fr/de/ja`. Un campo `it` vuoto indica una decisione ancora da definire.

| File in `glossary/` | Dominio | Regola CI |
| --- | --- | --- |
| `peoples.json` | Popoli, razze, tribù e clan | `lp-structure-glossary`, `lp-terminology-drift-peoples` |
| `creature-families.json` | Famiglie e specie di creature | `lp-structure-glossary`, `lp-terminology-drift-creature-families` |
| `demonyms.json` | Demonimi e aggettivi di appartenenza (base minuscola; maiuscola da EN) | `lp-structure-glossary` |
| `placename-aliases.json` | Alias e forme brevi di `PlaceName#<row>.0` | `lp-structure-glossary`, `lp-terminology-drift-placenames` |
| `forms-of-address.json` | Eccezioni italiane per `tu`/`voi` (integra `forms-of-address-manual.json` e `-auto.json` di `corpus-en`) | `lp-structure-glossary` |

## 3. Canone editoriale e disambiguazioni (non coperti dai fogli `flat/`)

| File | Funzione |
| --- | --- |
| `Glossary.md` | Regole editoriali, accordi di genere, distinzioni semantiche, parlati speciali, Arcadion, Pixel Remaster e nomi dei Loporrit. |
| `overrides.json` | Termini, appellativi, protezioni (`protect: true`) ed eccezioni **non coperti** dai fogli `flat/` né dai glossari synced. Leggere sempre `note`. |
| `DECISIONS.md` | Registro delle decisioni puntuali confermate e dei limiti d'ambito (disambiguazioni, banner, riconciliazioni recenti). |
| `register.json` | Archivio storico allocutivo di supporto per parlanti non ancora presenti in `forms-of-address-manual.json`. |

## 4. Configurazione correttore e review (`gubal-validator/`)

- `gubal-validator/grammar-onomatopoeias.json`, `grammar-expressions.json`, `grammar-spelling.json`: dizionari del correttore ortografico/grammaticale.
- `gubal-validator/false-positive-reviews.json`: archivio dei falsi positivi confermati (`rule`, `gameKey`, `hash` = `ReviewHash`, `why`).

---

## Principi d'uso

- Le istruzioni esplicite dell'utente e le decisioni specifiche successive prevalgono sempre.
- Non usare i JSON come sostituzioni globali per sottostringa: lo stesso inglese può avere rese contestuali diverse.
- In `overrides.json`: `protect: true` conserva l'inglese; `protect: false` indica la resa italiana nel solo ambito descritto in `note`. Non aggiungere forme obsolete a `forms` per zittire un controllo.
- Per aggiornare il canone e riconciliare le occorrenze segui [Traduzione](../../dev/docs/TRANSLATION.md#2-glossari-canone-e-riconciliazioni) (o interroga tutti i livelli insieme con `python tools/glossary_lookup.py` dal workbench `dev/`).
