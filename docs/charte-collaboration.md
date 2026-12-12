# Charte de collaboration Git

## 1. Convention de nommage des branches
- `main` : branche principale stable, toujours déployable. Aucun push direct.
- `feature/<sujet-court>` : nouvelle fonctionnalité ou documentation (ex. `feature/charte-collaboration`).
- `fix/<sujet-court>` : correction de bugs non critique.
- `hotfix/<sujet-court>` : correction urgente en production.

Format imposé : minuscules, mots séparés par des tirets (`-`), sans accents ni espaces.

## 2. Règles de commits (Conventional Commits)
Chaque commit doit être **atomique** (une seule intention claire) et rédigé au format `<type>(<portée>): <résumé impératif>` :
- `feat` : nouvelle fonctionnalité
- `fix` : correction de bugs
- `docs` : documentation
- `refactor` : refactorisation sans changement fonctionnel
- `test` : ajout ou mise à jour de tests
- `chore` : maintenance, configuration, outillage

Interdictions : messages vagues (`update`, `fix`, `wip`), commits massifs mélangeant plusieurs sujets, ajout de secrets (`.env`, clés, tokens).

## 3. Critères de revue de code (Pull Request)
Avant toute fusion dans `main`, la Pull Request doit respecter les critères suivants :
- Objectif clair, description concise et liée à une tâche/issue.
- Changements limités au périmètre annoncé (pas de code mort ni de fichiers temporaires).
- Lisibilité, respect des conventions et absence totale de données sensibles ou secrets.
- Validation par au moins un pair (commentaires constructifs et résolus).

## 4. Traitement des conflits Git
1. Mettre à jour `main` localement : `git checkout main && git pull origin main`.
2. Revenir sur sa branche et intégrer `main` : `git checkout <branche> && git rebase main` (ou `git merge main`).
3. Résoudre chaque bloc de conflit (`<<<<<<<`, `=======`, `>>>>>>>`) avec soin sans écraser le travail des autres.
4. Tester le résultat, ajouter les fichiers résolus (`git add`), finaliser le rebase/merge, puis pousser.

## 5. Definition of Done (DoD)
Une tâche est considérée comme terminée lorsque :
- Le code ou la documentation est commité de façon atomique sur une branche dédiée.
- La branche est publiée sur le dépôt distant.
- Une revue (Pull Request ou relecture documentée par `git diff`) a été effectuée.
- La fusion dans `main` est propre et publiée sur le distant.
- Aucun secret, mot de passe ou fichier inutile n'est présent dans le dépôt.
- Un clone de vérification restitue fidèlement les fichiers et l'historique.
