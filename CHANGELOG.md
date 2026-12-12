# Journal des versions

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions selon [SemVer](https://semver.org/lang/fr/) :
correctif = PATCH (0.6.1), ajout ou changement de fonction = MINOR (0.7.0), changement qui casse les données existantes = MAJOR.

## [0.7.1] - 2026-12-12
### Corrigé
- « Nouvel essai » n'ouvre plus le calendrier tout seul sur iPhone : la date du jour est déjà remplie et le calendrier ne s'ouvre que si on touche la date. Même chose pour le clavier à l'ouverture de « Chrono et ratio » et de l'analyse Claude.

## [0.7.0] - 2026-12-12
### Ajouté
- Barre d'actions en bas d'écran sur téléphone (« Chrono et ratio », « + Recette »), à portée de pouce.
- Chronomètre en plein écran sur téléphone, avec un grand bouton Démarrer.
- Liens directs : ajouter `#chrono` ou `#ratio` à l'adresse de l'appli ouvre directement l'outil.
- L'écran reste allumé pendant le chrono, quand le navigateur le permet.

## [0.6.0] - 2026-12-12
### Ajouté
- Numéro de version affiché en bas de l'appli.
- Code de l'appli versionné sur GitHub.

### Changé
- L'appli s'appelle désormais Cran.

## [0.5.0] - 2026-12-12
### Ajouté
- Bouton « Analyser avec Claude » sur chaque recette qui a des essais : bilan, tendance, un seul changement conseillé et valeurs du prochain essai, avec « Appliquer ce réglage à la recette ».

## [0.4.0] - 2026-12-12
### Ajouté
- Conseil automatique après chaque essai : temps comparé à la plage acceptable, ratio, dose, goût (acide, amer, astringent…), régularité au même réglage.
- Boutons de goût en un clic dans « Nouvel essai ».
- Choix à l'enregistrement : garder la recette, appliquer le réglage conseillé, reporter l'essai ou valider la recette.

## [0.3.0] - 2026-12-12
### Ajouté
- Chronomètre d'extraction avec plage cible, étapes et « Noter comme essai ».
- Calculateur de ratio avec préréglages (ristretto à V60).

## [0.2.0] - 2026-12-12
### Ajouté
- Statut des recettes, torréfacteur, torréfaction, origine, machine, moulin, lien vers la fiche.
- Carnet d'essais par recette.
- Import des fiches espresso existantes.

## [0.1.0] - 2026-12-12
### Ajouté
- Premier prototype : ajout, modification, recherche et filtres de recettes, sauvegarde entre les visites.
