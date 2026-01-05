8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Animation réalisée à Centrale lundi 8 décembre 2025 pour des enfants de collège qui viennent en bus de toute l'Essonne. Nous avons 2 tables et le repair café nous apporte des oscillos et des vélos à réparer. Le Repair Café est partenaire

<img width="553" height="210" alt="image" src="https://github.com/user-attachments/assets/f43e67e3-5489-43aa-9d6f-e4f84ee58603" />

# Vélo

<img width="481" height="529" alt="image" src="https://github.com/user-attachments/assets/df6247f4-0bfb-45ff-a7e5-f66ce1453f99" />


# Imagerie thermique

Nous avions lundi 8 décembre 2025 des groupes de 8 enfants très hétérogènes. En demandant à chacun leurs sujets d'intéret nous avons réussi à capter leur attention. Les faire maniper avec des appareils de mesures ensuite.  Gros succès de la [caméra thermique](https://github.com/arnaudrco/exemples/wiki/Camera-thermique) de Maxime. Merci a Christine Laurent José Christophe Gilles et Michel de leur partticipation, à l'organisation de l'Ecole pour les appareils fournis sur place et à Ines pour son aide avec l'association Espé. 


<img width="359" height="471" alt="image" src="https://github.com/user-attachments/assets/1153bf45-c6c8-44c6-bd14-e18e44b3c646" />

Démontration avec Christophe et Michel, lequel a eu beaucoup de succès auprès des élèves avec son appareil pour prendre la température des bouts des doigts !

<img width="287" height="382" alt="image" src="https://github.com/user-attachments/assets/a6d55611-9db8-4b64-a985-54ca2847f0d2" />

# Interactions avec les élèves

<img width="302" height="463" alt="image" src="https://github.com/user-attachments/assets/51c63066-0be3-48e4-b7b7-6f25a7c60de4" />


## Impératifs: 
- objet facile à réaliser.  
    (dominos, bois, vis, matériel courant selon les personnes)
    (bois/plastique  dominos/cosses potentiomètre/montage électronique etc...) 
- costaud... 
    Doit être manipulable par des jeunes. 
- sans danger.
    pour les utilisateurs, pour le matériel. 
    prévoir des tournevis pas trop 'agressifs'. 
    alimentation à piles/batteries. Je pensais 5v avec une entrée usb. A voir. 
    Sinon: une prise qui ne peut pas être utilisée sur autre chose que du faible voltage. 
    
- facile à comprendre. 
    Y compris avec les mains. On suit le passage du courant facilement.
    Peu ou pas de chose difficiles à expliquer. 
- facile à schématiser.
    Interrupteur / Fusible / Resistance chauffante (Ici avec des leds pour illustrer le chauffage)
    Potentiomètre (Rhéostat pour les puristes) pour simuler une puissance de Chauffage. 
    Des fils qui relient les composants via des dominos. 
- facile à utiliser pour rechercher une panne.
    Les dominos aux bornes des composants donnent de bonnes bornes pour les pointes
    de touches d'un testeur. 
    On peut dévisser, retirer un fil et isoler une partie de circuit. 
    Peut être même 
- facile à utiliser pour simuler une panne. 
    Les dominos. On met un fil isolé, ou un bout de chatterton pour simuler une coupure. 

Je joins un schéma qui me semble convenir à ces objectifs: 
Je fais un proto demain. 
Pour moi, le facile c'est bois, plastique et dominos. 

Si possible dans un boitier qui demande de dévisser quelques vis avant de 
voir ce qui est à l'intérieur...

## Exemple d'interaction: 

- Comment on dépanne un objet:
    - L'objet: Son nom.  Une crêpière, plaque chauffante, autre. Au choix. 
    - On va jouer à dépanner.  Jouer = Faire semblant.
      On utilise une "maquette" d'objet réel. (Moins dangereux, plus facile à démonter, 
        mais pas plus simple.)
    - Comprendre comment ça marche: 
        Courant dans la prise / interrupteur On,Off / résistance qui produit la chaleur. 
    - Panne ? Que se passe t'il. 
        Vu de l'utilisateur: Ça ne chauffe plus / ça grésille / cela fait sauter les plombs etc...
        Vu du réparateur ou de celui qui sait comment cela marche. 
            - selon description: quel élément peut être en panne / est probablement en panne. 
    - Peut être un schéma pour synthétiser les connaissances...
            - un truc qui chauffe, un interrupteur, un bouton pour régler la puissance etc... 
    - Diagnostique: 
        Tester ce qui peut l’être sans démonter. (Par exemple: aux bornes de la prise) 
        Ouvrir/Démonter.             
            Identifier les composants: 
            Vérifier que ce que l'on voit correspond à l'idée qu'on s'en faisait. 
            Adopter une stratégie: 
                prendre les composants dans l'ordre (haut/bas/sens du courant autre ? ) 
                ou tester ce que l'on sait tester, demander ou ignorer pour le reste
                ou tester des grands blocs, pour identifier rapidement le bloc défectueux... 
    
- Suggestion : 
    si il reste du temps ou pour discuter: demander des idées d'amélioration sur l'objet simulé:
        - ex: ajout d'un voyant de marche.
        - ex: extinction automatique après un certain temps etc...
    Discuter à chaque fois de la façon de faire, des risques, des "couts".


Gilles et d'autres sans doute ont l'habitude de contacts avec des néophytes, par des expériences
type académie du Repair café. 
On a toujours tendance à vouloir trop en faire, ou à présumer des compétences et savoirs techniques. 
Je considère l'exemple au dessus comme une "session de 20 minutes pour un groupe de 8" assez 
réaliste et ambitieuse. 
 
Chacun aura envie de faire plus sciences, plus association, plus expérience, plus écolo etc... 
C'est tant mieux
L'essentiel est de passer un bon moment. 

# un cœur qui bat 

Voir un "signal" n'est pas facile ; nous avons monté des animations et un [stand mesure](https://github.com/arnaudrco/festisol/wiki/Ecod%C3%A9l%C3%A9gu%C3%A9s#stand-mesures) ; ici une petite LED est connectée sur un des générateurs de forme d'onde à manipuler : sinusoïdale, triangle ou carré ; un haut parleur permet d'écouter et nous pouvons faire battre deux signaux ensemble pour faire apparaitre un petit poisson sur des oscilloscopes prêtés par le Repair Café de Centrale ! 

https://github.com/user-attachments/assets/43169c41-01e5-4974-8658-698509cccffb




    Bouge La Science est un évènement de médiation scientifique organisé par l'association étudiante Espé.

    Il a lieu ce 8 décembre, de 9h à 16h30, à CentraleSupélec (3, rue Joliot Curie, Gif-sur-Yvette), bâtiment Gustave Eiffel

    Des collégiens de 5ème et 4ème seront invités pour découvrir différentes facettes des sciences de façon ludique et intéractive. Ils circuleront par petits groupes entre 6 et 8 élèves à travers un circuit réparti en blocs par thème.

    Le Repair'Café sera dans le bloc sur le thème du développement durable. Il y présentera les activités suivantes :

                    - détection et réparation d'un appareil dont le fusible a sauté. Matériel (multimètre, appareil, fusible de remplacement) à apporter par le Repair'Café -> 20 minutes (en comptant la présentation de votre association)

                    - démontage d'une roue de vélo. Matériel (clé, gants, vélo) fourni par Espé    +    modulation et visualisation d'un signal sonore. Matériel : générateur fourni par le Repair'Café, oscilloscope fourni par Espé -> 20 minutes en tout

- l'accueil se fera à l'entrée OUEST du bâtiment Gustave Eiffel. (3 rue Joliot Curie, Gif).
On nous conduira aux stands qui se situent dans l'ancienne bibliothèque.

- Les deux stands pour nous, sur le thème développement durable: réparation et mécanique transport (vélo et mesures).
On apporte les OUTILS  pour la mécanique. Vélo fourni.
On apporte les montages électronique pour la mesure . Oscillo fourni.

- accueil des groupes pendant une 1h30.  A priori 4 groupes de 8 (20' par groupe), avec accompagnateur. 

# [Sondage](https://framadate.org/bbfnP51QdSzRf2Lu) 

Voici un sondage qu'on gardera toute l'année 2025-2026 (même lien toute l'année, je rajouterai des dates au fur et à mesure).
Merci de vous inscrire quand vous savez être disponible !
Marianne

<img width="493" height="446" alt="image" src="https://github.com/user-attachments/assets/852d3edb-d9b0-4c2d-b2e7-2005a043ebd0" />

https://framadate.org/bbfnP51QdSzRf2Lu

# [Tableur](https://github.com/arnaudrco/visio/blob/main/OrganisationCentraleSupelec.xlsx) 

Nous avons un [tableau partagé](https://github.com/arnaudrco/visio/blob/main/OrganisationCentraleSupelec.xlsx) pour les outils/objets

<img width="813" height="102" alt="image" src="https://github.com/user-attachments/assets/73925161-5a09-4c5f-95be-5ae7e66a1902" />


# Repair café et animation Centrale Supelec

<img width="1168" height="546" alt="image" src="https://github.com/user-attachments/assets/8bcd49cc-4cc1-4a50-b832-0e41e967c768" />


## animations 

Événements organisés CentraleSupélec

- Il s'agit de Bouge La Science, et il existe depuis maintenant 29 ans ! 

- Il est organisé par l'association étudiante de CentraleSupélec [Espérance en béton](https://espe.cs-campus.fr/). 

- Nous invitons des classes de collégiens d'Essonne et des Yvelines, provenant de zones à éducation prioritaire, à une journée d'ouverture scientifique dans les locaux de notre école. Nous leur montrons et expliquons des expériences scientifiques dans le but de susciter leur curiosité et les encourager à s'engager dans les sciences. Cette année, nous aimerions donner un peu plus l'accent sur le développement durable à nos présentations : au lieu de simplement leur présenter des expériences, nous aimerions leur montrer en quoi s'intéresser un peu aux sciences et à faire des choses pratiques de leurs mains leur permet d'avoir un impact positif. Dans ce cadre, un atelier de votre Repair Café serait le bienvenu !

- Concernant le format : des petits groupes d'élèves de niveaux 5ème/4ème (entre 5 et 10 élèves) circulent entre les stands qui leur font découvrir des domaines scientifiques de façon ludique. Vous pourriez y présenter un atelier d'une quinzaine de minutes, intéractif de préférence.

<img width="501" height="338" alt="image" src="https://github.com/user-attachments/assets/ba41bbf4-1087-42bf-a70d-1404ce078820" />

## Vélo


L’objet qui me semble le plus approprié, qui parle aux collégiens et supporte de multiples manipulations, est un vélo : on peut démonter et remonter à peu près tout.

## Appareil électronique

Objet a "de-reparer" avec une panne simulée sans démontage pile a l'envers et une panne à l'intérieur câble coupé a rebrancher 

<img width="959" height="546" alt="image" src="https://github.com/user-attachments/assets/7bc99939-2f6c-42fd-9d22-6e5a8a13c2fd" />

## Stands 

<img width="702" height="419" alt="image" src="https://github.com/user-attachments/assets/0ae83b69-ebed-4576-b42b-bcadcbc57dcb" />


Nous pouvons nous inspirer des 6 stands préparés pour les [Eco délégues](https://github.com/arnaudrco/festisol/wiki/Ecod%C3%A9l%C3%A9gu%C3%A9s) du Lycée d'Orsay

<img width="724" height="649" alt="image" src="https://github.com/user-attachments/assets/126ec408-79af-4881-a209-83b2dad64672" />

A lire sur [Eco délégues](https://github.com/arnaudrco/festisol/wiki/Ecod%C3%A9l%C3%A9gu%C3%A9s)

# Références

[Repair café centralesupelec](https://mycs.centralesupelec.fr/fr/node/1769) 

<img width="858" height="686" alt="image" src="https://github.com/user-attachments/assets/ec3c6abc-d31a-4e01-a0c6-fb5ddf30982d" />


1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [robot-a-deux-roues-motorisé](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
1. [récréations mathématiques](https://github.com/anumby-source/jouets/wiki/Math)
1. [télécommande-IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [jouets](https://github.com/anumby-source/jouets/wiki)
1. [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
1. [Animations-2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
1. [Animations-2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
1. [Animations-2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
1. [Animations-2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
1. [Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
1. [Status de l'association](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
1. [Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
1. [Tiers Lieu 2020](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
1. [Zéro déchet 2021](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)
1. [Visio OTOMAT 2021-2022](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Low-Tech 2023](https://github.com/arnaudrco/visio/wiki/Low-Tech)
1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [Repair Café à Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
1. [Olympiade et appels à projets](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
*   [Video](https://github.com/arnaudrco/visio/wiki/Video)
*  [Mode-d'emploi-pour-ajouter-des-animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
*  [Mode-d'emploi-pour-ajouter-des-articles](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-articles)

Projets [Animations-2026](https://github.com/arnaudrco/visio/wiki/Animations-2026)