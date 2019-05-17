# Mode d'emploi du RpiRoadbook

## Ajout de Roadbook

Pour ajouter un roadbook, connectez-vous en wifi au RpiRoadbook et aller à sa page d'accueil [http://192.168.200.1](http://192.168.200.1)

![Accueil](images/FR-index.jpg)

Sous la liste des roadbooks présents, cliquez sur "Ajouter".

Cliquez sur le bouton "Choisir un fichier" et sélectionnez le roadbook à télécharger depuis votre ordinateur, tablette ou smartphone.
Cliquez ensuite sur "Prévisualiser..." pour passer à l'étape suivante, le découpage des cases.

La fenêtre suivante apparaît.

![Prévisualisation](images/FR-preview.jpg)

Vous trouverez sur la droite un aperçu de la 1ère page et sur la gauche les paramètres d'extractions : nombre de colonnes, nombre de lignes par colonne, marge supérieur à enlever, en millimètre, marge inférieure et le sens de lecture du roadbook : de bas en haut ou de haut en bas.

Au bas de la page apparaît un aperçu du découpage de la 1ère case, vous permettant d'ajuster les paramètres d'extractions

Validez pour lancer la conversion. Une nouvelle page apparaît.

![Conversion](images/FR-conversions.jpg)

Il faut patienter pendant que le RpiRoadbook convertit le fichier. Une fois cela fait, la liste des cases converties apparaît. ATTENTION : Il faut attendre l'affichage de ces lignes avant de revenir au menu principal.

## Annotations

Depuis la page d'accueil de la connexion wifi, en cliquant sur le nom d'un roadbook, on passe en mode Annotation.

Cette page vous permet de naviguer à une case souhaitée, grâce aux boutons situés sur la partie haute.

![Annotations](images/FR-notes.jpg)

Puis en dessous, figurent les outils d'annotation. De gauche à droite, sélection, trait, rectangle, texte. Puis en dessous la couleur. Et selon l'outil, les autres paramètres : largeur de trait, transparence, taille de la police et couleur de fond.

Après avoir tracé, surligné ou inséré un texte, l'outil revient à l'outil de sélection. Il est nécessaire de cliquer à nouveau sur l'outil pour rajouter une autre annotation.
Vous pouvez sélectionner un élément, le déplacer, modifier sa couleur/transparence/taille.

Pour le texte, double cliquez pour modifier le message. Le cadre est ajustable pour passer automatiquement à la ligne.

Par contre, pour l'instant, il n'est pas possible d'effacer une annotation : il est nécessaire de tout effacer par le bouton "RAZ Annot." et de recommencer.

Il est possible de rajouter une case blanche (après la case en cours) s'il est nécessaire de rajouter une instruction au dernier moment (bouton "Insérer") ou de supprimer la case en cours, lorsqu'il y a par exemple une succession de TD/RSRP (Tout Droit/Rester Sur Route Principale) (bouton "Supprimer")

## Suppression de Roadbook

Depuis la page d'accueil de la connexion wifi, cochez les cases situées face aux roadbooks que vous souhaitez enlever. Cliquez sur "Supprimer". Les roadbooks ET les annotations sont supprimés.


## Démarrage du RpiRoadbook

Par défaut, sans action sur la télécommande, le RpiRoadbook démarre vers le dernier mode sélectionné : Rallye, Zoom ou Route.

## Mode Rallye
  - Sélection d'un roadbook
Au démarrage du mode rallye, un menu de sélection du roadbook apparaît.

![Ecran de sélection](images/FR-RB-00.jpg)

Vous avez 5 secondes pour sélectionner un roadbook avec les boutons Haut, Bas. Validez votre sélection en maintenant le bouton OK environ 0,5s (appui légèrement long). Si aucun bouton n'est manipulé pendant ces 5 secondes, c'est le dernier roadbook utilisé qui sera chargé. Il est coloré en rouge dans la liste de sélection. Vous retrouverez les cases visualisées lors de la dernière utilisation du RpiRoadbook.

![Ecran Rallye](images/FR-RB-01.jpg)

  - Navigation du Roadbook

Les boutons Haut et Bas permettent de naviguer dans le roadbook. Par défaut, le bouton bas fait "descendre" les cases. Il est possible d'inverser cela dans les paramètres.
Un appui court fait défilé d'une case. Un appui long permet d'atteindre directement le début ou la fin du roadbook.

  - Changement de champ
Lors du paramétrage, vous avez pu choisir les widgets à afficher. Pour passer d'un widget à l'autre, notamment pour réinitialiser une valeur, appuyez sur la touche ok pendant 0,5s (appui légèrement long). Le widget sélectionné apparaît en surbrillance.

![Widget sélectionné](images/FR-RB-select.jpg)

Chaque bouton a une fonction légèrement différente selon le widget. Reportez-vous à la description un peu plus loin.

  - Changement d'écran

Pour passer d'un écran à un autre, il faut se positionner sur le widget de status, celui situé en haut et qui indique la température du CPU, l'heure du système et la charge de travail du Raspberry Pi. Cette fois, faites un appui long sur le bouton OK pour basculer sur l'écran suivant.
Au prochain redémarrage, vous reviendrez sur le dernier écran affiché.

![Changement d'écran](images/FR-RB-screen-change.jpg)

Exemple d'une écran en mode nuit.

![Ecran de nuit](images/FR-RB-night.jpg)

  - Les widgets
Vous trouverez ci-dessous la fonction de chaque bouton suivant la durée de l'appui : court, long (puis maintenu)

  | Widgets | Gauche court  | OK court  | Droite court  | Gauche long  | OK long | Droite long |
  |---|---|---|---|---|---|---|
  | Totalisateur  |   | Changement Widget   |   |   |   |   |
  | Vitesse  |   | Changement Widget   |   |   |   |   |
  | Trip1/2  | -10m  | Changement Widget   | +10m   | -100m  | RAZ  | +100m  |
  | Vmoy1/2 |   | Changement Widget   |   |   | RAZ  |   |
  | VMax1/2  |   | Changement Widget   |   |   | RAZ   |   |
  | Chrono1/2  |   | Changement Widget   |   |   | RAZ  |   |
  | Décompte  | +30s  | Changement Widget  | Démarrage  |   | RAZ  |   |
  | Heure  |   | Changement Widget   |   |   |   |   |

Note : la remise à zéro se fait simultanément sur le partiel. Ainsi la remise à zéro du Trip1 s'accompagne de la remise à zéro de Vmoy1, Vmax1 et du Chronomètre 1

Note : les chronomètres démarrent automatiquement après les premiers mètres parcourus.

## Mode Zoom

Dans ce mode, seules sont affichées les cases du roadbook. Il n'y a pas d'autres informations affichées.
![Mode Zoom](images/FR-zoom.jpg)

## Mode Route

Dans ce mode, le RpiRoadbook sert de tableau de bord. Quatre écran sont définis et ne sont pas modifiables (pour l'instant) : Trip1 de jour, Trip2 de jour, Trip1 de nuit, Trip2 de nuit. Le changement d'écran se fait sur appui court (0,5s) sur OK, la réinitialisation du trip avec un appui long sur OK.
![Mode Route](images/FR-route.jpg)

## Accès maintenance

Description à venir
