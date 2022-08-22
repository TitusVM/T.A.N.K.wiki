# Introduction
T.A.N.K est un jeu multijoueur créé sur Unity faisant affronter des tanks entre eux. C'est un jeu se déroulant en tour par tour, une seule action est possible par tour. Le système de combat se repose sur le même schéma que le célèbre jeu <i>Worms</i>.

![image](uploads/7d43a3525e33c342a8c96ffac41986d1/image.png)
[Source Reddit](https://www.reddit.com/r/gaming/comments/bhysgr/has_everyone_forgot_this_amazing_game_worms_is/)

Cependant ce qui peut paraitre long dans <i>Worms</i> est le fait de devoir attendre que chaque joueur joue son tour. Dans T.A.N.K tout les joueurs doivent valider leur action lors d'une phase de préparation puis ensuite quand tout les joueurs ont validé leur choix ou que le chronomètre de la phase est fini toutes les actions sont effectuées en même temps. Pour maitriser le jeu il faut donc faire preuve de lecture de son adversaire et d'anticipation.

![brawlbot](uploads/9c10c430220b8c2a4bd7036ad0db6d1c/brawlbot.png)
Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

# Objectifs principaux
## Partie en LAN
Le jeu se déroule dans un réseau local hébergé par l'un des joueurs. Comme chaque actions est basée sur l'anticipation des autres joueurs, faire la partie sur une seul machine en local n'est pas une solution adéquate. Nous avons décidé d'utiliser l'asset Photon Pun 2 (gratuit) afin de gérer les intéractions sur le réseau. 

## Physique
Plusieurs projectiles dans le jeu auront une physique, par exemple les missiles lancés depuis les tanks ont une courbure dûe à la gravité. D'autre objets peuvent rebondir contre les murs ou tomber dans un trou.

![brawlsbotPhy](uploads/eb532680736c3715abfce0f4680145c7/brawlsbotPhy.gif)

Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

## Map
Une carte de base est proposée pour essayer les divers atouts des tanks et spécialités du jeu.

![MapTest](uploads/ac8162e5338d8a9000d0d4bcc19bb56f/MapTest.png)

## Tank et kit
Chaque tank aura le kit de base contenant un bond pour se déplacer et un missile causant des dégâts modérés, puis 2 spécialités selon le modèle de tanks choisis.

Le modèle de base pourra poser une mine explosant au contact et une grenade sur retardateur.

![brawBotKit](uploads/830edd7a5a72cf0c5b72d55fc5e0d86a/brawBotKit.png)

Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

## Phases du jeu
Mise en place des différente phases du jeu.
- Préparation: En premier lieu un chronomètre est lancé et c'est pendant cette phase que tout les joueurs peuvent choisir ce qu'ils désirent effectuer pendant ce tour. Un fois toute les actions validées ou le chrono arrivant à sa fin la deuxième phase peut commencer.
- Combats : Durant cette phase toute les actions enregistrées pendant le tour précédant sont lancées en même temps.
- Analyse : Après toutes les actions effectuées, une analyse de la partie est lancée pour savoir si il y a des morts par exemple, ce qui lancerait potentiellement l'écran de fin de jeu.


## Assets
Pour un meilleur rendu du jeu et une identité des [assets](https://kenney.nl/assets/tanks) sont utilisés.

# Objectifs secondaires
## Happenings
Pour rendre le jeu plus imprévisible et donc plus palpitant, différentes actions seront activés dans le jeu durant certains tours. Une frappe de napalm venant des air ou un changement de météo (bourrasques changeant la physique des missiles) est à attendre et anticiper pour pouvoir gagner dans la bataille.

## plus de tanks
Une plus grande variété de tanks et de kits permet un plus large panel de stratégie et de diversité lors des combats. Des nouvelles capacités secondaires pour les tanks pourraient être un bouclier ou un tir fragmenté.

## plus de maps 
Comme pour les différents tanks, un plus grand choix de map peut amener à jouer différemment, selon le nombre de joueur la map peut être plus ou moins grande.

![map1](uploads/6a918dc87a32da44d7aa94dfb89eff75/map1.png)

![Map2](uploads/e1d3bf184de8a0a639fa7f58bc74f1bd/Map2.png)

## Plusieurs modes de jeu
Le mode 1 contre 1 est le mode de base, cependant un plus large choix de mode comme le tous contre tous ou des équipes plus ou moins nombreuses est prévu.

## Bruitage et musique
Pour une expérience complète il est nécessaire de mettre a contribution le plus de sens possible, donc l'ouï. Une musique contribue grandement à l'identité d'un jeu vidéo.

## Eléments destructibles
Toujours dans l'optique d'approfondir les possibilité du jeu et de stratégie utilisées par les joueurs, des éléments avec lesquelles les joueurs peuvent interagir est nécessaire. De ce fait, le joueur pourra modeler la map à son avantage pour surprendre ses adversaires.