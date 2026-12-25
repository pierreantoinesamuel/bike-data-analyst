---
description: Enregistre les modifications du rapport Power BI dans Git et les pousse sur GitHub
argument-hint: [message de commit facultatif]
---

Publie les modifications du projet Power BI `bike data analyst.pbip` sur GitHub (dépôt pierreantoinesamuel/bike-data-analyst, branche main).

Étapes :
1. Lance `git status --short`. S'il n'y a aucune modification, dis-le en français et arrête-toi.
2. Vérifie que ni `cache.abf`, ni `localSettings.json`, ni un `.pbix` ou un `.csv` ne sont dans la liste (ils doivent rester ignorés par `.gitignore`).
3. Résume en français, en quelques puces, ce qui a changé : pages ou visuels du rapport (`report.json`), mesures, colonnes ou tables du modèle (fichiers `.tmdl`). Base-toi sur `git diff --stat` et sur le diff des fichiers `.tmdl`.
4. Fais `git add -A` puis un commit. Message : « $ARGUMENTS » s'il est fourni, sinon un message court en français qui décrit les changements.
5. Fais `git push`.
6. Confirme en français avec le hash du commit et le lien https://github.com/pierreantoinesamuel/bike-data-analyst

Rappel à donner si des fichiers du rapport semblent ne pas avoir changé alors que l'utilisateur dit avoir modifié le rapport : il faut faire Ctrl+S dans Power BI Desktop, sur le .pbip de ce dossier.
