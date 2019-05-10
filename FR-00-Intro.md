# Les étapes du projet

Pour les rallyes moto du Championnat de France de Rallye Routier, ou pour mes propres balades, j'utilisais jusqu'à présent un dérouleur "papier". La version électrique permettait avec une télécommande, de faire avance ou reculer les cases du roadbook pour suivre sa navigation.

Un produit existe pour passer au dérouleur numérique, à base de liseuse, mais le prix et le fait que pour ce que j'en sais il est destiné uniquement aux rallyes du CFRR ne permettent pas de l'utiliser pour ses propres balades ou de réutiliser la liseuse pour lire ses romans.

Pour mes besoins de création de roadbooks de balade, j'ai donc commencé à coder un site pour générer les cases qui vont bien.

Est donc venu ensuite le moment de développer la partie "terrain" du roadbook : le dérouleur. Et tant qu'à faire, pour se démarquer des autres produits, je vais intégrer l'odomètre recalable, le compteur de vitesse et de vitesse moyenne. Du tout-en-un en somme !

# Le cahier des charges
L'idée de départ est donc de monter un Raspberry Pi sur la moto, pour disposer d'un dérouleur de roadbook numérique. Au moyen d'une télécommande à boutons, on avance ou recule d'une case sur le roadbook, et on peut recaler l'odomètre intégré sur l'écran. Mais comment construire cet objet ?

# Les contraintes
Commençons par l'écran. Mon dérouleur papier fait l'équivalent d'un écran 7 pouce. Les liseuses font également environ 7 pouces. Le prix est correct pour cette taille et ceux qui ont besoin de quelques choses de plus grand peuvent mettre un 8 ou 10 pouces. Donc 7 pouces ce sera. Concernant la connectique, le plus simple est le mieux, donc prise HDMI : pas de GPIO bloqué sur le Rpi, pas de driver trop particulier à mettre. Concernant la luminosité, mon coeur va vers un écran très lumineux, pour pouvoir être lisible même en plein soleil. Soit 800cd/m2 minimum. For heureusement, j'ai trouvé une référence qui offre cela (cf plus bas, pour le 1er prototype je ferai avec un écran d'occasion moins lumineux que j'ai remplacé rapidement)



Maintenant le Raspberry Pi. Il existe plusieurs déclinaisons du Raspberry Pi. Je ne vais pas rentrer dans le détail mais voici pourquoi j'ai pris le Rpi Zero W :

- Le format : à peine la taille d'un ticket de métro

- Le wifi/bluetooth pour le développement : je peux me connecter à distance pour corriger les erreurs. En soit, une version Rpi Zero v1.3 sans wifi aurait été suffisant, mais on ne peut en acheter qu'un seul à la fois. Et le wifi est utilisé pour se connecter, paramétrer la bête et pour transférer les fichiers (depuis la version 2).

- Il est vendu headerless, c'est-à-dire sans broche de connexion soudée. Pour une réalisation finale, c'est bien pratique de ne souder que le nécessaire.

- Il est équipé de l'USB OTG : alors que les autres séries de RPi ne peuvent qu'être maître , le RPi peut être esclave et émuler un clavier, une souris, un périphérique réseau ou... une clé USB. L'idée est de pouvoir brancher le RpiRoadbook sur l'ordinateur pour faire le transfert des fichiers, mais de cacher le programme du dérouleur pour éviter les fausses manipulations.

- Je vais lui adjoindre un module horloge Temps Réel (RTC). En rallye, c'est bien utile de connaître l'heure, pour éviter les pénalités aux contrôles horaires.

- Je programmerai le tout en Python3. C'est ce qui me paraît le plus simple pour le développement : pas de phase de compilation, pleins de modules disponibles, accessibilité pour ceux qui voudraient modifier mon programme.



Les accessoires (télécommande et capteur de roue) sont classiques : pouvoir se déplacer dans les menus du RpiRoadbook et mesurer distance parcourue et vitesse.



Un dernier point essentiel et un peu technique : le système embarqué. Les épreuves de rallye durent souvent bien plus de 12h : départ à 8h, fin à 1h du matin le lendemain. Un fonctionnement sur batterie n'est donc pas envisageable compte-tenu de l'écran. Le RpiRoadbook est donc branché sur la batterie de la moto. Quand je vais couper le moteur, l'alimentation va également se couper et ça, le Raspberry Pi n'aime pas trop. En effet, avec le système d'exploitation par défaut (Raspbian), une procédure d'extinction est nécessaire pour éviter la corruption de fichiers sur la carte mémoire (sauvegarde de certains fichiers utilisés par le système pour le prochain démarrage, etc). Ce ne serait pas bien pratique si le système se mettait en défaut en plein milieu d'une journée de course.

Une solution est d'avoir une alimentation (ou un onduleur/UPS) qui va garder un peu de courant le temps d'éteindre le Rpi. Il faut détecter la coupure, envoyer un signal au Rpi pour lui dire de s'éteindre, chronométrer l'extinction, etc. Une vraie machine à gaz... Une autre est de faire en sorte que le système soit en lecture seule, c'est-à-dire qu'il n'y ait pas de fichier à sauvegarder. La carte mémoire n'est pas modifiée. Le démarrage peut toujours avoir lieu. Cela aura cependant des contraintes notamment sur l'interface graphique, mais je reviendrai sur ce point dans le post sur le framebuffer.

Enfin, en se positionnant dans la perspective d'un système embarqué, je peux espérer un démarrage rapide de mon application, en ne chargeant en mémoire que les fonctionnalités dont j'aurai besoin : je vise une optimisation à 10 secondes entre l'allumage et l'écran de sélection du roadbook, au lieu de 30 à 40 secondes pour l'interface graphique de Raspbian. Autre avantage, le système chauffe moins, vu qu'il ne fait que ce qu'on lui demande. On verra comment je fais ça avec Buildroot.

# Le choix des composants
Voici donc la liste des composants nécessaires à la réalisation du RpiRoadbook :



- écran 7 pouces, HDMI : plusieurs choix possibles. Le moins cher, un moniteur de caméra de recul non tactile à 40€. Le plus lumineux : New Haven Sunlight readable tactile à 107€ . Pour ma part, j'ai trouvé un Adafruit d'occasion. Si vous avez besoin d'un plus grand affichage, vous pouvez toujours le brancher sur votre téléviseur, mais c'est moins pratique à moto !

- Rpi Zero W : 20€ chez Kubii en kit Essential sans carte mémoire, ou 27€ avec une carte de 4Go. (+5€ de port). J'avais une 2Go qui traînait dans un tiroir.

- Un cable HDMI-MiniHDMI court (0.50m) : 1€ sur Ebay ou Aliexpress. Il existe des versions coudées utilisées pour les caméras de drone, à 11€ sur Amazon

- télécommande 5 boutons : une chinoiserie à 5€ sur ebay. J'avais regardé pour un commodo de KTM avec chapeau chinois, mais à 150€ la pièce détachée, un peu too much. En complément, des boutons simples poussoirs pour remplacer les boutons interrupteurs (2€ les 5). Une autre possibilité est d'utiliser la télécommande Trailtech (à 3 boutons, 32€ +5€ de port) avec un interrupteur inverseur à 2 positions+repos type Touratech (37€ + les frais de port).

- module horloge RTC DS3231 : 6€ les 3

- régulateur abaisseur de tension 12V vers 5V : 4€ sur Amazon

- capteur de roue : j'en avais déjà un avec mon Striker. Sinon, c'est environ 20€ sur Louis.de (+5€ de port)

- des connecteurs étanches, pour le démontage. J'ai choisi des JST JWPF chez pour pouvoir réutiliser les capteurs et alimentation de mon Striker. Mais tout connecteur étanche va bien : 6 pôles pour la télécommande, 2 pour l'alimentation, 2 pour le capteur de roue.

- du fil, de la gaine thermo pour les raccordements, quelques résistances de 10KOhm, une plaquette d'essai à bande (de 10 à 20€ selon ce que vous avez)

- [A compléter pour le boitier lorsqu'il sera fait : plaque PVC+plexi+boule RAM (10€)]





Soit un total estimé de... 120-130€ environ pour la version basique, et 200€ pour la version Deluxe ! Et une bonne dose d'huile de coude et de réflexion.



Edit du 13/11/2018 : Concernant la carte mémoire, cela ne fait pas de mal d'avoir une carte de plus grande capacité. En effet, une carte flash est donnée pour 100 000 cycles d'écriture par bloc. Au-delà, des risques d'erreur apparaissent. Or je vais sauvegarder la distance parcourue assez souvent, tous les 100 mètres. Les cartes flash dispose d'un processus pour éviter cela : le "wear levelling". Le principe, c'est de ne pas écrire au même endroit le fichier que l'on souhaite modifié/sauvegardé. Cela fonctionne bien si il y a de l'espace disponible, cela donne plus de temps avant de devoir revenir écrire sur bloc initial. J'avais donc une 2Go qui traînait, mais si vous avez une carte de plus grande capacité, n'hésitez pas à l'utiliser.
