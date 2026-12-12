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
