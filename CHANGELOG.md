# Journal des versions

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions selon [SemVer](https://semver.org/lang/fr/) :
correctif = PATCH (0.6.1), ajout ou changement de fonction = MINOR (0.7.0), changement qui casse les données existantes = MAJOR.

## [0.10.0] - 2026-12-28
### Ajouté
- Procédures d'entretien pas à pas dans « Entretien », vérifiées dans les notices Sage et Baratza : rinçage, détartrage, filtre à eau, brossage et nettoyage complet du moulin, avec les précautions à prendre. Les conseils qui ne viennent pas des notices sont signalés.
- « Signaler à faire dès maintenant » : fait apparaître un entretien sans attendre son échéance, par exemple quand la machine clignote ou que la dernière date est inconnue.

## [0.9.0] - 2026-12-28
### Ajouté
- Archivage : « Plus… » puis « Archiver » masque un café de la liste, du chrono et du calculateur, sans rien supprimer. Le filtre « Archivés » permet de le retrouver et de le remettre dans le carnet.
- Entretien : compteur de cafés pour la machine et de café moulu pour le moulin, alimenté par les essais notés, avec un bouton « + Café non noté » en appoint.
- Rappels d'entretien dans l'appli (bandeau et pastille) d'après les préconisations de Sage et de Baratza, avec mode d'emploi, dates passées et intervalle modifiable. Lien direct : `#entretien`.
- Modifier un essai en le touchant dans le carnet, et annuler la suppression d'un essai.
- Bouton « Chrono » sur chaque carte, qui ouvre le chronomètre avec la bonne recette.
- Tri « Derniers préparés », utilisé par défaut.

### Changé
- Cartes plus courtes : actions secondaires sous « Plus… », matériel affiché seulement s'il diffère d'une recette à l'autre, barre de ratio retirée.
- Essais affichés du plus récent au plus ancien.
- Filtres plus compacts sur téléphone, boutons plus contrastés, tutoiement partout.
- Après « Noter comme essai », le chrono se ferme et se remet à zéro.
- Une saisie en cours est gardée quand une nouvelle version recharge la page.

### Corrigé
- Les messages d'erreur et de confirmation ne passent plus derrière la fenêtre ouverte.

## [0.8.0] - 2026-12-13
### Ajouté
- Le conseil de Claude appliqué est gardé sur la carte de la recette (« Conseil de Claude », avec le prochain essai), jusqu'au prochain essai noté.
- Après « Appliquer ce réglage à la recette », l'analyse affiche ce qui a changé (par exemple « sortie 33 g → 34 g »), ou indique que la recette avait déjà ces valeurs.

### Corrigé
- « Nouvel essai » part des valeurs de la recette, et non plus de celles du dernier essai : un réglage appliqué depuis l'analyse se retrouve bien au prochain essai.
- Modifier une recette n'ouvre plus le clavier tout seul sur iPhone.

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
