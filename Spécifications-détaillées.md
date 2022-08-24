# Introduction
T.A.N.K est un jeu multijoueur créé sur Unity faisant affronter des tanks entre eux. Il se déroule en deux phases cruciales. La phase de préparation, ou chaque joueur choisit l'action qu'il souhaite entreprendre et la phase de combat qui se déclenche lorsque tous les joueurs ont choisi leur action. La phase de combat n'est rien d'autre que l'exécution simultanée de toutes les actions choisies auparavant par les joueurs. Le but du jeu est d'éliminer tous les adversaires. La structure de la carte et des actions possibles s'inspire des jeux [Worms](https://en.wikipedia.org/wiki/Worms_(series)) présentant un système similaire mais par du tour-par-tour au lieu des phases.

![image](uploads/7d43a3525e33c342a8c96ffac41986d1/image.png)
[Source Reddit](https://www.reddit.com/r/gaming/comments/bhysgr/has_everyone_forgot_this_amazing_game_worms_is/)

Cependant ce qui peut paraître long dans <i>Worms</i> est le fait de devoir attendre que chaque joueur joue son tour. Dans T.A.N.K tous les joueurs doivent valider leur action lors d'une phase de préparation puis ensuite quand tous les joueurs ont validé leur choix ou que le chronomètre de la phase est fini toutes les actions sont effectuées en même temps. Pour maitriser le jeu il faut donc faire preuve de lecture de son adversaire et d'anticipation.

![brawlbot](uploads/9c10c430220b8c2a4bd7036ad0db6d1c/brawlbot.png)
Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

# Objectifs principaux
## Partie en LAN
Le jeu se déroule dans un réseau local hébergé par l'un des joueurs. Comme chaque action est basée sur l'anticipation des autres joueurs, faire la partie sur une seule machine en local n'est pas une solution adéquate. Nous avons décidé d'utiliser l'asset Photon Pun 2 (gratuit) afin de gérer les interactions sur le réseau. 


## Physique
Plusieurs projectiles dans le jeu auront une physique, par exemple les missiles lancés depuis les tanks ont une courbure dûe à la gravité. D'autres objets peuvent rebondir contre les murs ou tomber dans un trou. Les tanks pourront aussi se déplacer selon la trajectoire choisie.

![brawlsbotPhy](uploads/eb532680736c3715abfce0f4680145c7/brawlsbotPhy.gif)

Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

## Map
Une [carte](https://gitlab-etu.ing.he-arc.ch/isc/2022-23/niveau-3/3281-projet-p3-hes-ete/gr-2-tank/-/wikis/Maquette) de base est proposée pour essayer les divers atouts des tanks et spécialités du jeu.

## Tank et kit
Chaque tank aura le kit de base contenant un bond pour se déplacer et un missile causant des dégâts modérés, puis 2 spécialités selon le modèle de tanks choisis.

Le modèle de base pourra lancer une grenade qui rebomdira une fois avant l'explosion et aura un bouclier directionel.

![brawBotKit](uploads/830edd7a5a72cf0c5b72d55fc5e0d86a/brawBotKit.png)

Capture d'écran du jeu [Brawlbot de Plato](https://play.google.com/store/apps/details?id=com.plato.android&gl=th)

### Types de tanks
- support : lance un medikit et pose une une qui colle aux surfaces.
- assassin : détient un grappin et des lame pour une attaque au corps à corps.
- technicien : peut se rendre intengible, ce qui le rends incouchable et lance un pack de munition

## Phases du jeu
Mise en place des différentes phases du jeu.
- Préparation: en premier lieu un chronomètre est lancé et c'est pendant cette phase que tous les joueurs peuvent choisir ce qu'ils désirent effectuer pendant ce tour. Une fois toutes les actions validées ou le chrono arrivant à sa fin la deuxième phase peut commencer.
- Combats : Durant cette phase toutes les actions enregistrées pendant le tour précédent sont lancées en même temps.
- Analyse : après toutes les actions effectuées, une analyse de la partie est lancée pour savoir s'il y a des morts par exemple, ce qui lancerait potentiellement l'écran de fin de jeu.

## Assets
Pour un meilleur rendu du jeu et une identité des [assets](https://kenney.nl/assets/tanks) sont utilisés.

# Objectifs secondaires
## Happenings
Pour rendre le jeu plus imprévisible et donc plus palpitant, différentes actions seront activées dans le jeu durant certains tours.

### Types
- Frappe de napalm
- Pluie de mine
- Changement de météo comme un vent qui modifie les trajectoire des projectiles et de la pluie qui rends les surface glissante.
- Pluie de météorites qui cause des trous dans la map.

## Plus de tanks
Une plus grande variété de tanks et de kits permet un plus large panel de stratégie et de diversité lors des combats. Des nouvelles capacités secondaires pour les tanks pourraient être un bouclier ou un tir fragmenté.

## Plus de maps 
Comme pour les différents tanks, un plus grand choix de map peut amener a jouer différemment, selon le nombre de joueurs la map peut être plus ou moins grande.

## Plusieurs modes de jeu
Le mode 1 contre 1 est le mode de base, cependant un plus large choix de mode comme le tous contre tous ou des équipes plus ou moins nombreuses est prévu.

## Bruitage et musique
Pour une expérience complète il est nécessaire de mettre a contribution le plus de sens possible, donc l'ouï. Une musique contribue grandement à l'identité d'un jeu vidéo.

## Éléments destructibles
Toujours dans l'optique d'approfondir les possibilités du jeu et de stratégie utilisées par les joueurs, des éléments avec lesquelles les joueurs peuvent interagir sont nécessaire. De ce fait, le joueur pourra modeler la map à son avantage pour surprendre ses adversaires.