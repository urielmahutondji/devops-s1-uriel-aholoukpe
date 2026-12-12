# Retour d'expérience / Activité S1 (Git)

Lors de la réalisation de ce dépôt `devops-s1-uriel-aholoukpe`, ma principale difficulté a été de structurer un historique Git réellement lisible et vérifiable par un tiers sans perdre la trace de la branche de fonctionnalité lors de la fusion. Par défaut, une fusion rapide (*fast-forward*) peut aplatir l’historique et masquer le fait qu’une branche dédiée a existé.

Pour résoudre ce point, j’ai appliqué une méthode disciplinée : création systématique d’une branche `feature/charte-collaboration` depuis `main`, découpage du travail en commits atomiques suivant la convention Conventional Commits, publication de la branche distante, relecture via une Pull Request, puis fusion contrôlée (non-fast-forward) afin que la bifurcation et le merge apparaissent clairement dans le graphe Git. J’ai ensuite validé l’ensemble en clonant le dépôt dans un répertoire vierge pour confirmer la présence des fichiers et de l’historique complet.

La pratique DevOps essentielle que je retiens est que la traçabilité du code commence dès l’hygiène Git : des commits ciblés, une charte partagée et une vérification systématique sur un environnement propre réduisent fortement les risques de régressions, facilitent les revues en équipe et préparent naturellement le terrain pour l’intégration continue (CI).
