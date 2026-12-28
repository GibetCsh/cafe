# Cran

Carnet de recettes de café, pensé pour régler ses espressos essai après essai.

## Fonctionnalités

- Recettes : méthode, statut (à tester, en réglage, validée), café, dose, sortie, ratio, réglage du moulin, temps, matériel, notes.
- Recherche, filtres par méthode, statut et favoris, tri.
- Carnet d'essais par recette, avec un conseil de réglage automatique après chaque essai.
- Analyse des essais par Claude, à la demande, avec le réglage du prochain essai.
- Archivage des cafés terminés, sans perdre leurs essais.
- Suivi d'entretien de la machine et du moulin : compteurs d'utilisation et rappels.
- Chronomètre d'extraction avec plage cible, et calculateur de ratio.

## Comment ça tourne

L'appli est un seul fichier, [`index.html`](index.html), publié comme page Claude (Artifact).
Elle s'appuie sur deux fonctions fournies par cette page :

- `db` : la base qui garde les recettes, les essais et le suivi d'entretien d'une visite à l'autre et d'un appareil à l'autre ;
- `sample` : l'analyse des essais par Claude.

Ouvert en dehors de Claude (en local ou sur un autre hébergement), le fichier s'affiche
mais ne peut ni charger ni enregistrer de recettes.

## Sur iPhone

Ouvrir le lien de l'appli dans Safari, se connecter à Claude, puis Partager › « Sur l'écran d'accueil ».
Pour arriver directement sur le chronomètre, ajouter `#chrono` à la fin du lien avant de l'ajouter à l'écran d'accueil (`#ratio` pour le calculateur, `#entretien` pour l'entretien).
L'icône et le mode plein écran de l'écran d'accueil sont ceux de claude.ai : la page de l'appli ne peut pas les changer.

## Versions

Le numéro de version suit [SemVer](https://semver.org/lang/fr/) et s'affiche en bas de l'appli.
Chaque changement met à jour `VERSION` dans `index.html` et ajoute une entrée dans [CHANGELOG.md](CHANGELOG.md).
