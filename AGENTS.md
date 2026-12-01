# AGENTS.md — openDataAgent

Règles de travail pour tout agent IA intervenant sur ce dépôt.

## Vue d'ensemble

openDataAgent est un agent personnel de recherche de jeux de données en source ouverte :
- Rechercher des jeux de données par mots-clés,
- Lister les ressources (fichiers) associées à un jeu,
- Interroger les ressources indexées par l'API tabulaire,
- Télécharger les fichiers bruts pour les ressources non indexées,
- Consigner les sources inaccessibles dans un registre.


## Documentation de contexte

Au début de chaque séance de travail, recharger dans le contexte (sans que cela dispense de relire la section ciblée au moment d'une modification) :
1. `docs/design/conception.md` : schéma de conception du projet.
2. `docs/specs/architecture/` : architecture technique du projet.
3. `docs/design/decisions_conception.md` : choix de conception du projet.
4. `docs/architecture/*.md` : contrats et invariants du projet.
5. `tests/plan_tests.md` : plan de tests du projets.
6. `docs/test/acceptation.md` : critères d'acceptation des réalisations du projet.
7. `SESSIONS.md` : actions, décisions et blocages des séances précédentes.
8. `docs/projet/kanban.md` : tableau des tâches du projet.


## Suivi de projet

- L'avancement est suivi dans `docs/projet/kanban.md` (tâches Tn.n, dépendances `→ #Tn.n` déclarées uniquement sur la tâche dépendante).
- `docs/projet/kanban.md` est la source unique de vérité.
- Format du kanban et règles de mise à jour (colonnes en id uniquement, résumés en « Description des tâches », historique et date de passage en Terminé consignés uniquement dans la fiche) : section « Structure du kanban » de `docs/projet/kanban.md`.
- Le détail d'une tâche Tn.n (analyse, décisions, journal) est consigné dans `docs/projet/tasks/Tn.n_*.md`, créé au passage à En Cours.
- Une tâche ne passe à En Cours que si ses dépendances sont à En Revue ou à Terminé.


## Commandes

- Mettre en place l'environnement (une fois, depuis la racine du dépôt) : `uv venv` puis `uv sync --no-install-project` — installe tout ce qui est verrouillé dans `uv.lock` (voir README §Installation pour la procédure complète, y compris pour un tiers).
- Lancer l'application : `.venv/bin/python src/main.py` (depuis la racine du dépôt ; `python src/main.py` si le venv est activé).
- Lancer les tests : `QT_QPA_PLATFORM=offscreen .venv/bin/python -m pytest tests/ -q`
  - `tests/test_application/` (pywinauto, FNxxx) est automatiquement skipped sans session GUI.
- Vérifier la syntaxe : `.venv/bin/python -m py_compile <fichiers modifiés>`.


## Environnement reproductible (uv)

- Environnement de référence : venv uv `.venv/` (git-ignoré), créé par `uv venv` avec l'interpréteur épinglé dans `.python-version` (3.14) et les dépendances verrouillées dans `uv.lock` (commité) — identique pour tout le monde.
- Nouvelle dépendance : l'ajouter dans `pyproject.toml` (`[project.dependencies]` pour le runtime, `[dependency-groups] dev` pour les outils de test/lint), puis `uv lock`, et **commiter `uv.lock` dans le même commit** (la CI échoue sinon, `--locked`). Ne jamais recréer de `requirements*.txt` ni éditer `uv.lock` à la main.
- `.pytest_cache/` est git-ignoré.


## Méthode de travail (types de séances)

Règle générale : toute action qui met à jour la base de code (séance d'implémentation ou non) peut être **commitée localement**, mais seuls les **push** (directement sur `dev`, sans PR) et les **PR** (passage `dev` → `main`, avec CI) sont effectués sur **instruction explicite** de l'utilisateur. Le merge de la PR reste à la charge de l'utilisateur.

### Conception / re-conception
- Échange conversationnel : analyse, propositions, décisions actées.
- Livrables : notes de conception dans `docs/design/` ou `docs/architecture/` et mises à jour des specs `docs/specs/` si décision actée ; tâche créée dans `docs/projet/kanban.md` si besoin.

### Implémentation
- 1/ Établir le plan d'implémentation avec l'utilisateur ; 2/ implémenter les tests de la tâche sélectionnée ; 3/ implémenter la tâche sélectionnée ; 4/ exécuter les tests de validation.
- Tout se fait sur la branche `dev`. Si la boucle implémentation/test dépasse 3 itérations sans satisfaire 100 % des tests : arrêter et établir l'état des lieux pour décision utilisateur. En cas d'ambiguïté, demander les compléments nécessaires.
- Livrables : code + tests + docstrings, fiche `docs/projet/tasks/Tn.n_*.md`, kanban (En cours → En Revue après implémentation + tests, → Terminé après validation utilisateur).

### Validation
- Exécution des tests et revue des tâches en Review ; retours de l'utilisateur.
- Livrables : résultats des tests consignés, kanban (En Revue → Terminé), correctifs éventuels.

### Explication / appropriation de la base de code
- Réponses et explications pour le concepteur (celui qui veut s'approprier la base de code) : architecture, flux, patterns.
- Livrable : aucun fichier modifié.

### Re-documentation
- Mise à jour de la documentation existante (`README.md`, `AGENTS.md`, `docs/`, `SESSIONS.md`) et création de nouveaux documents si nécessaire (ex. rétro-spécification technique).
- Livrables : documents mis à jour ou créés.

### Fin de séance (tous types)
- `SESSIONS.md` renseigné : contenu des travaux, problèmes rencontrés, choix actés.
- Tout blocage non résolu en séance est consigné dans `BLOCKERS.md` (créé à la racine si absent).


## Vérifications attendues après chaque modification

1. `.venv/bin/python -m py_compile` sur chaque fichier modifié.
2. `.venv/bin/python -m pyflakes src` (doit rester clean ; vérifié aussi en CI).
3. Suite de tests complète (commande ci-dessus).
4. Pour l'UI Qt : test ciblé offscreen (script jetable, non commité), instancier le composant réel, simuler les événements Qt, vérifier par rendu `QImage` si le point à valider est visuel.
5. Ne pas lancer l'application en tâche de fond pour tester : préférer les tests offscreen (voir single-instance).


## CI (GitHub Actions)

- Workflow : `.github/workflows/ci.yml`, déclenché uniquement sur `pull_request` de `dev` vers `main` (branche de base `main`, tête `dev` ; types `opened`/`synchronize`/`reopened`) — ni sur `push`, ni de lancement manuel (`workflow_dispatch`).
- Étapes : `uv venv` + `uv sync --no-install-project --locked` (échoue si `uv.lock` est périmé : régénérer le lock avec `uv lock` à chaque changement de `pyproject.toml`), libs système Qt (apt), `compileall -q src`, `pyflakes src`, `QT_QPA_PLATFORM=offscreen .venv/bin/python -m pytest tests/ -q`.
- Le lint porte sur `src/` uniquement (`tests/` a des warnings pyflakes pré-existants, hors scope). Les tests Qt offscreen se skippent proprement si les libs Qt sont absentes.
