# BLOCKERS.md — openDataAgent

Blocages non résolus consignés en séance (préexistants à la séance du 01/12/2026, non causés par la mise à jour de l'environnement).

## 1. `pyflakes src` non clean (10 warnings) — bloque la CI
La CI (`.github/workflows/ci.yml`, étape `pyflakes src`) échoue tant que ces warnings persistent :
- `src/main.py:39` : `PLAFOND_DEFAUT` importé mais inutilisé
- `src/core/licence.py:33` : `typing.Set` importé mais inutilisé
- `src/core/resources.py:21-22` : `RegistreAcceptationsConditionnelles`, `reinitialiser_politique` importés mais inutilisés
- `src/core/extraction.py:23` : `pathlib.Path` importé mais inutilisé
- `src/agent/agent.py:32,38` : `dataclasses.field`, `configure_logging` importés mais inutilisés
- `src/agent/journal.py:29` : `os` importé mais inutilisé
- `src/utils/journalisation.py:84` : variable locale `file_processors` inutilisée ; `:164` : `global _log_file` inutile

## 2. Test en échec préexistant
`tests/unit/test_cli.py::test_ti22_cli_nettoyer_simulation_puis_reel` échoue (506 passed, 1 failed) — reproduit sur HEAD du 01/12/2026 sans aucune modification de la séance.
