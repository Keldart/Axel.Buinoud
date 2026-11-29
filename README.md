# Axel Buinoud

**Développeur C++ Jeux vidéo · Orienté Lead Programmer**

Lyon · Bachelor Informatique – Gaming Campus · Stage dès le 26/04, 2 mois minimum

> Transmettre des émotions est ce qui me motive dans la création, et c'est ce qui m'a mené au développement de jeux vidéo. Je renforce aujourd'hui mes compétences techniques avec un objectif : devenir Lead Programmer, car comprendre la technique est essentiel pour accompagner une équipe et faire avancer un projet.

[Me contacter](#contact) · [GitHub](https://github.com/Keldart)

---

# Management d'équipe

## Lead Développeur – Mini Studio « Reverbs »

*Mars 2026 · Gaming Campus · Puzzle game / metroidvania 2D – C++, moteur custom – 3 semaines*

![Gameplay de Reverbs](reverbs-gameplay.gif)

### Le projet

Reverbs est un puzzle-platformer 2D développé en C++ sur un moteur maison, par un studio étudiant de 13 personnes : 6 développeurs, 3 artistes et 4 étudiants en business. Le joueur incarne un musicien qui utilise les capacités de trois animaux (renard, grenouille, singe) pour progresser dans les niveaux. *[À compléter : une phrase sur le principe de jeu]*

### Mon rôle : Lead Développeur

* Encadrement de l'équipe de développement (5 développeurs) et coordination avec le chef de projet et le lead artistique
* Construction du backlog technique : 59 tâches découpées en deux pôles, **moteur** et **gameplay**, chacune estimée, notée en difficulté et priorisée
* Répartition des tâches et suivi quotidien de l'avancement sur Trello, réunions régulières entre leads
* Recensement des disponibilités des 13 membres pour planifier les temps de travail en commun

### Ce que l'équipe a livré

* **Moteur :** game loop à pas de physique fixe, physique (gravité, vélocité, impulsions), collisions AABB, caméra avec suivi et limites, système d'animation, gestionnaire d'assets, chargement de niveaux
* **Éditeur de niveau :** format de données, grille, placement de tuiles
* **Gameplay :** contrôleur joueur (clavier et manette), système de capacités des animaux, système d'entrées musicales avec validation de séquences, interactions avec les statues

| | | |
|---|---|---|
| ![Interaction avec une statue](reverbs-statue.jpg) | ![Exploration d'un niveau](reverbs-niveau.jpg) | ![Choix de l'animal](reverbs-animaux.jpg) |

### Difficultés et apprentissages

**Arbitrer pour livrer à temps.** À l'approche du rendu, toutes les fonctionnalités prévues ne pouvaient pas être terminées. J'ai choisi de mettre de côté 8 tâches techniques sur 59 (inertie des déplacements, collisions continues, défilement parallaxe, sauvegarde et chargement des niveaux dans l'éditeur…) pour concentrer l'équipe sur le cœur du jeu et livrer une vertical slice stable et jouable.

Ce projet m'a appris qu'un bon backlog ne sert pas seulement à répartir le travail : en estimant et en priorisant chaque tâche dès le départ, on sait exactement quoi couper quand le temps manque, sans mettre le projet en danger.


## Chef d'équipe – Viticulture

*Étés 2023, 2024 et 2026*

* Organisation des équipes au quotidien : placement des saisonniers, gestion des pauses
* Maintien de la motivation et du rythme lors des vendanges

## Compétences management

| Organisation | Outils | Savoir-être |
|---|---|---|
| Découpage et priorisation des tâches | Trello | Leadership |
| Suivi de roadmap | ClickUp | Communication |
| Coordination pluridisciplinaire | Kanban / Agile | Motivation d'équipe |
| Répartition du travail | Git (workflow d'équipe) | Résolution de problèmes |

---

# Développement

## Compétences techniques

| Langage | Moteurs & librairies | Outils |
|---|---|---|
| C++ | SFML · SDL · moteurs custom | Visual Studio |
| | Unreal Engine *(en apprentissage)* | Git · GitHub |
| | Tiled | Blender *(en apprentissage)* |

**Domaines :** architecture logicielle · machines à états · IA de jeu · gestion de scènes · UI · algorithmes

## Projets

### CyberPuck – Shuffle Puck 3D

*Octobre 2026 · Jeu de palet 3D au style cyberpunk – C++, moteur cpu-engine – binôme, 2 semaines*

`C++` `3D` `IA` `State Machine`

![Gameplay de CyberPuck](cyberpuck-gameplay.gif)

* Conception d'une machine à états générique et réutilisable (C++ templates)
* IA adverse à 3 comportements : contrôle, attaque, repli
* Architecture des scènes : menu, jeu, pause, crédits, victoire/défaite
* Interface utilisateur et score

| | |
|---|---|
| ![Menu principal](cyberpuck-menu.jpg) | ![Caméra d'introduction](cyberpuck-intro.jpg) |
| ![Menu pause](cyberpuck-pause.jpg) | ![Écran de défaite](cyberpuck-defaite.jpg) |

### Plumber Game – Jeu de puzzle

*Avril 2026 · Jeu de tuyaux à faire pivoter pour guider l'eau – C++, SFML – 1-2 jours*

`C++` `SFML` `Algorithmie`

![Gameplay de Plumber Game](plumber-gameplay.gif)

* Algorithme de parcours de grille récursif (DFS) pour calculer l'écoulement en temps réel
* Rotation des connexions par arithmétique modulo, pièces verrouillées
* 3 niveaux à difficulté croissante, déblocage progressif et système d'étoiles
* Gestion des scènes, animations sprite-sheet, musique et curseur personnalisés

| | |
|---|---|
| ![Niveau 3 en cours de résolution](plumber-niveau3.jpg) | ![Écran de fin avec 3 étoiles](plumber-victoire.jpg) |

### Dodge The Squares – Jeu d'arcade

*Avril 2026 · Jeu de survie où l'on esquive des projectiles – C++, SFML – 1-2 jours*

`C++` `SFML` `Gameplay`

![Gameplay de Dodge The Squares](dodge-gameplay.gif)

* Projectiles qui ciblent le joueur à leur apparition, puis rebondissent sur les murs et entre eux
* Difficulté progressive : vitesse croissante, apparitions de plus en plus rapprochées
* Hitbox qui s'adapte à l'orientation du sprite
* Boucle de jeu complète : vies, score, game over, restart

| | |
|---|---|
| ![Partie en cours](dodge-jeu.jpg) | ![Écran de game over](dodge-gameover.jpg) |

### En cours : moteur de jeu personnel

`C++` `SFML` `ECS`

Moteur 2D modulaire pour approfondir l'architecture logicielle : Entity Component System, rendu, inputs, collisions.

---

# Formation

**Bachelor Informatique, option jeux vidéo** – Gaming Campus, Lyon · *2025 – 2027*

Formation par projets en studio : C++, moteurs custom, 2D/3D, équipes pluridisciplinaires.

**Prépa Cinéma d'animation & Arts visuels** – Bellecour École, Lyon · *2024 – 2025*

---

# En dehors du code

**Escalade** – chercher la bonne prise, recommencer jusqu'à passer la voie. Un peu comme débugger.

**Montagne** – mon endroit pour décrocher des écrans et prendre de la hauteur.

**Art** – peinture, 2D, 3D, cinéma d'animation : ce qui m'a donné envie de créer des jeux.

---

# Contact

**E-mail :** [buinoud.axel@gmail.com](mailto:buinoud.axel@gmail.com)

**LinkedIn :** [mon profil](#) <!-- remplacer # par le lien de ton profil -->

**GitHub :** [personnel](https://github.com/Keldart) · [GitHub Gaming Campus](https://github.com/abuinoud-beep)

**Permis B**
