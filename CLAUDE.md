# Cran

- L'appli tient dans `index.html` et est publiée comme Artifact Claude (capacités `db` et `sample`). Après une modification, republier la page.
- À chaque ajout ou modification : incrémenter `VERSION` dans `index.html` (SemVer : PATCH pour un correctif, MINOR pour un ajout ou un changement de fonction, MAJOR si les données existantes ne sont plus compatibles) et ajouter une entrée datée dans `CHANGELOG.md`.
- Interface en français. Garder les clés des documents `recettes` compatibles avec les données déjà enregistrées.
