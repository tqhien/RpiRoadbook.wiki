# Paramétrage du RpiRoadbook

## Connexion

Le RpiRoadbook crée un réseau wifi. Par défaut, le nom du réseau est RpiRoadbook et le mot de passe pour y accéder est rpiroadbook. Connectez-vous au réseau et ouvrez votre navigateur internet préféré (Liste des browsers à ajouter ici). Dirigez-vous vers l'adresse suivante : [http://192.168.200.1](http://192.168.200.1). La page suivante devrait apparaître.

![Accueil](images/FR-index.jpg)

Vous trouverez de haut en bas :
1. Bascule rapide entre modes : Rallye, Zoom et Route
2. La liste des roadbooks présents sur le RpiRoadbook
3. Le menu de gestion des roadbooks : ajout, suppression
4. une barre de navigation avec un lien vers la personnalisation des écrans
5. et l'accès au menu de configuration

## Paramètres généraux

En cliquant sur Configuration depuis l'écran d'accueil, vous obtenez la page suivante:
![Configuration](images/FR-setup.jpg)

Vous pouvez y configurer le développé de la roue (en millimètre), le nombre d'aimants disposés sur la roue, l'orientation de l'affichage (paysage ou portrait), le sens de lecture (de bas en haut ou sens naturel), la langue utilisée et la disposition des boutons (fonctionnalité à venir).

Par défaut, j'ai numéroté les boutons dans l'ordre de la télécommande. Ce qui fait que le premier prototype était (gauche,droite,ok,haut,bas) et le suivant, avec 2 parties séparées trip/roadbook (gauche,ok,droite,haut,bas). Il est à présent possible de sélectionner la configuration, d'une part pour la partie trip et d'autre part, pour la partie roadbook.

Cliquez sur "Valider" pour sauvegarder. Le RpiRoadbook prendra ces paramètres au prochain redémarrage.

D'autres réglages sont disponibles à partir de la barre de navigation, en bas de page : personnalisation des écrans, réglage de l'heure, réglage du réseau wifi, mise à jour de firmware et réglages d'usine.

## Personnalisation des écrans

Cette page est accessible depuis l'écran d'accueil ou depuis la page de configuration. Il permet de personnaliser 4 écrans en mode Rallye, en choisissant la disposition et les champs à afficher (que j'appelle widget). En mode paysage, vous avez la possibilité de choisir d'afficher de 3 à 6 widgets. En mode portrait, vous avez de 1 à 4 widgets, selon le nombre de cases affichées (3 ou 4).

![Personnalisation des écrans](images/FR-screens.jpg)

Les widgets sont à choisir dans la liste suivante :
* Heure
* Totalisateur
* Vitesse instantanée
* Partiel 1
* Partiel 2
* Vitesse moyenne 1
* Vitesse moyenne 2
* Vitesse Max 1
* Vitesse Max 2
* Chrono 1
* Chrono 2
* Compte à rebours
* Pas de widget (ligne vide)

Sélectionnez l'écran à personnaliser.
Vous pouvez choisir si l'affichage sera en mode jour (fond blanc) ou en mode nuit (fond noir)
Puis sélectionnez la disposition. Un aperçu apparaît sur le côté.
Puis choisissez les widgets à afficher.

Vous pouvez personnaliser les 4 écrans avant de valider pour sauvegarder. Ils seront disponibles une fois le RpiRoadbook redémarré.

## Réglage de l'heure

La date et l'heure courante du RpiRoadbook sont ajustables à partir de la page de réglage. Sélectionnez la date dans le calendrier qui apparaît une fois entré dans le champs Date.

![Date et Heure](images/FR-date.jpg)

Réglez l'heure à votre convenance. Puis validez pour la prise en compte.

Attention, compte tenu du délai de traitement de la commande par le RpiZero, il faut environ 5 secondes pour que l'heure soit effectivement mise à jour. Anticipez alors ce décalage lors de la validation pour ne pas avoir d'écart entre l'heure officielle et celle de votre RpiRoadbook.

## Réglage du réseau Wifi

En cliquant sur "Réglage WIFI" depuis la page de configuration, vous avez la possibilité de personnaliser le nom du réseau wifi de votre RpiRoadbook, ainsi que son mot de passe :

![Réglage Wifi](images/FR-wifi.jpg)

Remplissez les champs à votre convenance puis validez.
Redémarrez le RpiRoadbook pour que les modifications soient effectives.

## Mise à jour de firmware

Le RpiRoadbook possède une fonction de mise à jour du firmware. Attention, la fourniture d'un fichier non adapté peut rendre votre RpiRoadbook inutilisable. Il faudra dans ce cas flasher de nouveau la carte mémoire avec l'image disque originale. Vous perdrez alors toutes les données.

Cliquez sur MAJ Firmware. Une fois le message d'avertissement accepté, une page vous demande de choisir le fichier à fournir :
![MAJ Firmware](images/FR-firmware-upload.jpg)

Une fois le fichier téléchargé, redémarrez le RpiRoadbook.
Au redémarrage, le RpiRoadbook détecte la présence du fichier de mise à jour et affiche un écran de bienvenue spécifique :

![MAJ Firmware détectée](images/FR-firmware-update.jpg)

Ne coupez pas l'alimentation pendant l'opération ! Vous risqueriez de ne plus pouvoir démarrer le lecteur. Un démontage serait alors nécessaire pour accéder à la carte mémoire et reflasher l'image originale.

Une fois la mise à jour terminée, l'écran affiche ce message :

![MAJ Firmware terminée](images/FR-firmware-done.jpg)

Redémarrez une dernière fois le RpiRoadbook, voilà, vous avez la dernière version.

## Réglages d'usine

En cliquant sur ce bouton, le RpiRoadbook reprendra les réglages par défaut, à savoir roue de 1864mm, 1 seul aimant par roue, affichage en paysage, langue française, boutons (gauche,ok,droit,haut,bas) et réseau wifi RpiRoadbook. Les roadbooks et leurs annotations sont conservés. Confirmez cette action dans la fenêtre d'avertissement qui apparaît.
