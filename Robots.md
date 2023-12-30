8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Pouquoi jeter des jouets que l'on peut restaurer ? Nous avons construits des robots pour réparer les jouets et des robots pédagogiques pour apprendre à se repérer dans l'espace 

réparation | prototype 
-- | -- 
[réparation](https://github.com/arnaudrco/exemples/tree/main/board-IR-digger-count/READ-ME.md)| [prototype](https://github.com/anumby-source/developpement-voiture/blob/main/odometre/odometre-15-decompte/READ-ME.md)

# Robot pour réparer les jouets

![image](https://github.com/ProjetLUDOMAT/Retrofits/raw/main/Gilles/Retrofit_1/Nikko.png)

Jouet démonté pour ajouter une nouvelle électronique

![image](https://github.com/arnaudrco/visio/assets/90700891/8568f38c-0607-409c-8e64-0d92f274aa66)

voiture servant de modèle 

![image](https://github.com/arnaudrco/visio/assets/90700891/e2df4c8b-5bf3-4740-9e04-9894c55c2781)

La voiture avec un capot : nous voyons les lumières des deux éléments ( ampli en rouge  et calculateur bleu )

![image](https://github.com/arnaudrco/visio/assets/90700891/cb167633-5398-48c5-8fa2-2ae7417b53fe)


# Tri des robots suivant la génération d'ampli

Les nouveaux bénévoles ont du mal à se retrouver dans l'arborescence github ; nous allons le structurer suivant voiture-robot prototype pour la mise au point et voiture retrofit pour réparer les jouets ; j'ai fait un premier tri suivant les électroniques qui ont évolué au cours du temps. Nous avons commencé à rédiger des documentations et plein de nouveaux modèles et de réparations apparaissent 

## avec une plaquette ampli L293 (voiture-robot prototype)

Ce sont les premières maquettes réalisées pour Festisol 

![image](https://github.com/arnaudrco/visio/assets/90700891/35b2f29f-77d6-4e6a-8c2f-75d4e61bf93b)

[SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)

[Jerome](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)

## avec une plaquette ampli L298 (voiture-robot prototype)

L'ampli est le plus puissant mais de taille plus importante 

![image](https://github.com/arnaudrco/visio/assets/90700891/9788de04-a3ab-419f-a166-4334b54b208b)

Ce sont les dernières maquettes réalisées pour jouer à Qwirkle

![image](https://github.com/arnaudrco/visio/assets/90700891/616f373f-daa4-49a0-8583-99537535181f)

[LUDOMAT](https://github.com/ProjetLUDOMAT/Prototypes/blob/main/README.md)

## avec une plaquette ampli L9110 pour réparation

### réparation

https://github.com/arnaudrco/exemples/blob/main/board-IR-digger-count/READ-ME.md

L'avantage de cet ampli est qu'il est tout petit pour réparer des voitures avec peu de place ! 

![image](https://github.com/anumby-source/developpement-voiture/blob/main/D1_l9110.jpg)

### prototype pour déplacement de 15 cm pour LUDOMAT

Écriture en cours du schéma

https://github.com/anumby-source/developpement-voiture/blob/main/odometre/odometre-15-decompte/READ-ME.md


# Fonctions

Ampli moteur | Fonctions | Lien
-- | -- | --
L293 | Wifi 			solaire 			ultrason+neopixel 			 IR  | Festisol
L298 | caméra esp-cam+IR |  Anumby
L9110 | IR ou Solaire+IR+ultrason |  Jouets réparés

# Références Retrofit

Retrofit de Gilles [ICI](https://github.com/ProjetLUDOMAT/Retrofits/blob/main/Gilles/Retrofit_1/README.md)

# Références voiture-robot prototype pour la mise au point LUDOMAT

A Lire dans [LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT#r%C3%A9f%C3%A9rences)

* [Robot-avec-bras-manipulateur](https://github.com/anumby-source/jouets/wiki/Robot-avec-bras-manipulateur)
* [électronique-de-voiture prototype wifi](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
* [Jouets](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
* [références robots](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences#robots)
* [Code robot SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)
* [Code robot SJ2022 avec télécommande IR](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)
1. [socle en bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)


https://github.com/arnaudrco/exemples/wiki/Proto-204
