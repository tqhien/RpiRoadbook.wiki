# Installation

Une fois le RpiRoadbook monté, il faut préparer la carte SD qui recevra le système d'exploitation (un linux customisé avec Buildroot) et le programme en python pour visualiser les roadbooks.

## Téléchargement

La dernière version est estampillée v2.3.
Elle est disponible :
 - en image complète, pour RaspberryPi Zero W : [ici](https://drive.google.com/open?id=1kp8RQuI7W54NqEW2WhTRBnHrPQIbnPi4)
 - en image complète, pour RaspberryPi 3 : [ici](https://drive.google.com/open?id=1BkZGaS1x6catV6KsKTZKNcKvFESiOXnm)
 - en mise à jour depuis une version au moins égale à 2.1: [ici](https://drive.google.com/open?id=1_0fk7gedCXfNTyqxzy8IOQnhsvBv6kKz). Les mises à jours  sont valables aussi bien pour RaspberryPiZeroW que RaspberryPi3. Consultez le Manuel Utilisateur pour les instructions concernant la mise à jour du RpiRoadbook.

 Téléchargez le fichier zip qui vous convient. Il n'est pas nécessaire de l'extraire.

## Copie

Installez le programme Etcher que vous trouverez sur le site de balena.io : [https://www.balena.io/etcher/](https://www.balena.io/etcher/). C'est un programme gratuit, open source, pour flasher des images disques sur des cartes mémoire de type SD. Il est disponible pour Windows, Mac et Linux.

Une fois installé, lancez Etcher. Une fenêtre comme ci-dessous apparaît

![etcher](images/etcher.jpg)

Cliquez sur le bouton "Select image" et chercher le fichier zip précédemment téléchargé.

Sélectionnez l'emplacement de votre carte mémoire par le bouton "select drive"

Puis "Flash" pour commencer la copie !

Au bout de quelques minutes, votre carte SD est prête. Retirez-là de votre ordinateur et insérez-la dans le RaspberryPi du RpiRoadbook.

## Démarrage

Lorsque vous connecterez le RpiRoadbook, vous devriez obtenir un écran de bienvenue semblable à celui-ci :
![splashscreen](images/splashscreen_l.png)
 pendant quelques secondes, puis le menu des roadbooks disponibles sur le RpiRoadbook.
