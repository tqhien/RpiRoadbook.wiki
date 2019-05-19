# Installation

Une fois le RpiRoadbook monté, il faut préparer la carte SD qui recevra le système d'exploitation (un linux customisé avec Buildroot) et le programme en python pour visualiser les roadbooks.

## Téléchargement

Au 18/05/2019, la dernière version est la v2.2, disponible uniquement sous forme de mise à jour. Il faut d'abord installer la v2.1 téléchargeable [ici](https://drive.google.com/open?id=1C6rgcENG_fyvvge0lEemdV8kE-bFuddF). Téléchargez ce fichier sur votre ordinateur. Il n'est pas nécessaire de l'extraire. Puis appliquez la mise à jour v2.2 disponible [ici](https://drive.google.com/open?id=1pO9nEpPpXB8Ienszl7PzYkk8M6iFclka) (instructions dans la partie Manuel d'utilisateur.

## Copie

Installez le programme Etcher que vous trouverez sur le site de balena.io : [https://www.balena.io/etcher/](https://www.balena.io/etcher/). C'est un programme gratuit, open source, pour flasher des images disques sur des cartes mémoire de type SD. Il est disponible pour Windows, Mac et Linux.

Une fois installé, lancez Etcher. Une fenêtre comme ci-dessous apparaît

![etcher](images/etcher.jpg)

Cliquez sur le bouton "Select image" et chercher le fichier zip précédemment téléchargé.

Sélectionnez l'emplacement de votre carte mémoire par le bouton "select drive"

Puis "Flash" pour commencer la copie !

Au bout de quelques minutes, votre carte SD est prête. Retirez-là de votre ordinateur et insérez-la dans le RaspberryPi Zero du RpiRoadbook.

## Démarrage

Lorsque vous connecterez le RpiRoadbook, vous devriez obtenir un écran de bienvenue semblable à celui-ci :
![splashscreen](images/splashscreen_l.png)
 pendant quelques secondes, puis le menu des roadbooks disponibles sur le RpiRoadbook.